# Network and proxy

## Purpose

SebuntAI separates local service access from external web access. Application UIDs receive only the local PostgreSQL and Ollama connections defined by the host firewall. Assistant is intended to reach the Internet through a local mitmproxy instance, which restricts HTTP methods and sends activity events to the independent web-monitoring agent.

The controls are separate: nftables filters packets by Unix UID and destination; mitmproxy handles HTTP methods and request observation; SELinux defines process and socket permissions. SELinux is currently permissive, so its denials are recorded but not enforced.

## Current host state

Network state was checked on **2026-10-23**:

- The nftables table `inet sebuntai_egress` is loaded by the enabled `sebuntai-egress.service`.
- The source rules are in `/etc/nftables.d/sebuntai-egress.nft`. The unit is a `Type=oneshot` service that applies the table at boot and reload.
- `sebuntai-proxy.service` is enabled and runs mitmproxy 12.2.3 as Unix user `mitmproxy` (UID `988`). It listens only on `127.0.0.1:3128`.
- PostgreSQL listens on `127.0.0.1:5432`; Ollama listens on `127.0.0.1:11434`.
- The proxy's method and event addon is `/etc/mitmproxy/readonly_methods.py`.
- `/opt-ai/assistant_web_monitoring/bin/assistant-web-monitoring` sets `PYTHONPATH` to the source package and invokes its declared `assistant_web_monitoring.monitor` module. The service is active and `/run/assistant-web-monitoring/events.sock` exists. End-to-end event delivery was not separately traffic-tested during this rename.
- The Assistant app-server unit now requires `sebuntai-proxy.service` and uses `/etc/ssl/certs/sebuntai-proxy-ca.pem`. The renamed certificate has the same SHA-256 fingerprint as the prior certificate.
- The local SELinux module was rebuilt at priority `400` with the new proxy unit path; SELinux remains permissive.

## Network access model

The egress chain is attached to the locally generated `output` hook. It uses `meta skuid`, which matches the process's Unix UID. The current UIDs are:

| Unix account | UID | Allowed by the SebuntAI egress table |
|---|---:|---|
| `assistant` | `996` | TCP to local PostgreSQL `5432`, Ollama `11434`, and the proxy `127.0.0.1:3128`; established loopback replies for local TUI connections. |
| `assistant_cmd_monitoring` | `995` | TCP to local PostgreSQL `5432` and Ollama `11434`. |
| `assistant_web_monitoring` | `994` | TCP to local PostgreSQL `5432` and Ollama `11434`. |
| `system_resources_monitoring` | `993` | TCP to local PostgreSQL `5432` and Ollama `11434`. |
| `tux` | `990` | TCP to local PostgreSQL `5432` and Ollama `11434`. |
| `mitmproxy` | `988` | DNS to the local systemd-resolved stub at `127.0.0.53:53`; public TCP `80` and `443`, subject to address-range restrictions below. |
| `human` | — | Not matched by these AI UID rules; other host firewall policy may still apply. |

After these specific allows, other IPv4 and IPv6 traffic from the five AI application UIDs is rejected. UIDs are numeric in the nftables file. If an account's UID changes, update and validate the rules before relying on the new account.

The proxy's outbound rules reject the listed private, loopback, link-local, shared, documentation, benchmarking, multicast, and reserved destination ranges. Its remaining allows are TCP ports `80` and `443` to public IPv4 destinations and global IPv6 unicast. There is **no hostname or domain allowlist**. The rules limit address ranges and ports, not which public websites the proxy may contact.

The proxy cannot use the local loopback as a general destination. The rule set permits established replies to local proxy clients and DNS to `127.0.0.53`, then rejects other proxy traffic that does not match the public HTTP/HTTPS allows.

## Setup and deployment

The current host uses the Ubuntu `nftables` package (version `1.0.9-1ubuntu0.1`) and mitmproxy `12.2.3` in a dedicated Python virtual environment. Its source is kept under `/usr/local/src/mitmproxy-v12.2.3/`; the runtime is `/opt/mitmproxy/venv/`. Configuration and executable service assets are root-managed.

For a fresh host, establish the components in this order:

1. Install nftables and verify the selected rules do not conflict with the host's existing firewall. Keep an out-of-band console or recovery path available while changing egress rules.
2. Create and review `/etc/nftables.d/sebuntai-egress.nft` and `/etc/systemd/system/sebuntai-egress.service`. Run the syntax check before enabling or reloading the service. The unit applies the table before `network-pre.target` and starts after `ufw.service`.
3. Install the pinned mitmproxy source and its dedicated virtual environment. Keep the environment and mitmproxy CA state outside the application deployments.
4. Install `/etc/mitmproxy/readonly_methods.py` and `/etc/systemd/system/sebuntai-proxy.service` as root-managed files. Create the `mitmproxy` service account and its narrowly scoped event-ingestion group membership. The proxy unit runs as `mitmproxy`, uses the dedicated SELinux context, listens only on loopback, and requires the web-monitoring service.
5. Verify the web-monitoring service creates `/run/assistant-web-monitoring/events.sock` before relying on proxy event logging. Configure the intended Assistant client to use `http://127.0.0.1:3128`; keep the UID-based direct-egress reject rules in place as a separate control.
6. Confirm the intended clients trust the proxy CA before relying on inspection of HTTPS methods, paths, headers, or bodies. Protect the proxy's CA private key and do not distribute it to application accounts.
7. Enable and start the reviewed services, then validate the listener, loaded firewall table, proxy method behavior, and web-event delivery independently.

The current service units are enabled. This list describes the host's design; applying these steps to another machine can alter system networking and should be planned and reviewed as a system change.

The configuration source of truth is the [`network-and-proxy/` directory in the SebuntAI infrastructure repository](https://github.com/SebuntAI/infrastructure/tree/main/network-and-proxy):

- [nftables egress policy](https://github.com/SebuntAI/infrastructure/blob/main/network-and-proxy/nftables/sebuntai-egress.nft)
- [egress systemd unit](https://github.com/SebuntAI/infrastructure/blob/main/network-and-proxy/systemd/sebuntai-egress.service)
- [proxy systemd unit](https://github.com/SebuntAI/infrastructure/blob/main/network-and-proxy/systemd/sebuntai-proxy.service)
- [mitmproxy methods and event addon](https://github.com/SebuntAI/infrastructure/blob/main/network-and-proxy/mitmproxy/readonly_methods.py)

Use these repository files as the source when installing or updating the corresponding system files. The steps below install packages and deploy the checked-in configuration; they do not reproduce the configuration contents in this page.

### Installation snippets

For a fresh Ubuntu host, install the packages used by the egress rules and the source-built proxy runtime:

```sh
sudo apt update
sudo apt install --no-install-recommends \
  ca-certificates git nftables python3 python3-pip python3-venv
```

Check out the pinned mitmproxy source and install it into the dedicated runtime. Ubuntu's system `pip3 --python` option installs into the selected virtual environment; this venv does not include its own `pip` executable.

```sh
sudo install -d -o root -g root -m 0755 /usr/local/src /opt/mitmproxy
sudo git clone --branch v12.2.3 --depth 1 \
  https://github.com/mitmproxy/mitmproxy.git \
  /usr/local/src/mitmproxy-v12.2.3
sudo python3 -m venv /opt/mitmproxy/venv
sudo pip3 --python /opt/mitmproxy/venv/bin/python install \
  /usr/local/src/mitmproxy-v12.2.3
```

Install the checked-in configuration files from the SebuntAI infrastructure repository. On this host, the checkout is `/root/sebuntai-infra`. On a fresh host, clone the remote repository first and point `INFRA_DIR` at that checkout:

```sh
sudo git clone https://github.com/SebuntAI/infrastructure.git \
  /usr/local/src/sebuntai-infra
INFRA_DIR=/usr/local/src/sebuntai-infra
# Existing checkout on vps16552:
# INFRA_DIR=/root/sebuntai-infra
sudo install -d -o root -g root -m 0755 \
  /etc/nftables.d /etc/mitmproxy /etc/systemd/system
sudo install -o root -g root -m 0644 \
  "$INFRA_DIR/network-and-proxy/nftables/sebuntai-egress.nft" \
  /etc/nftables.d/sebuntai-egress.nft
sudo install -o root -g root -m 0644 \
  "$INFRA_DIR/network-and-proxy/mitmproxy/readonly_methods.py" \
  /etc/mitmproxy/readonly_methods.py
sudo install -o root -g root -m 0644 \
  "$INFRA_DIR/network-and-proxy/systemd/sebuntai-egress.service" \
  /etc/systemd/system/sebuntai-egress.service
sudo install -o root -g root -m 0644 \
  "$INFRA_DIR/network-and-proxy/systemd/sebuntai-proxy.service" \
  /etc/systemd/system/sebuntai-proxy.service
```

Create the non-login proxy account and the supplementary group required by its unit if they do not already exist:

```sh
getent group mitmproxy >/dev/null || sudo groupadd --system mitmproxy
id -u mitmproxy >/dev/null 2>&1 || sudo useradd --system --gid mitmproxy \
  --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin mitmproxy
getent group assistant_web_monitoring_ingest >/dev/null || \
  sudo groupadd --system assistant_web_monitoring_ingest
```

Before starting the proxy, install the SebuntAI SELinux policy additions described in [[SELinux]] and make sure `assistant-web-monitoring.service` is installed and creates `/run/assistant-web-monitoring/events.sock`. Keep SELinux permissive during this setup. Recalculate the numeric UIDs in the nftables source for the target system and review the rules against its existing firewall before activation.

Validate and enable the services:

```sh
sudo nft -c -f /etc/nftables.d/sebuntai-egress.nft
sudo systemd-analyze verify \
  /etc/systemd/system/sebuntai-egress.service \
  /etc/systemd/system/sebuntai-proxy.service
sudo systemctl daemon-reload
sudo systemctl enable --now assistant-web-monitoring.service
sudo systemctl enable --now sebuntai-egress.service sebuntai-proxy.service
sudo systemctl status --no-pager sebuntai-egress.service sebuntai-proxy.service
sudo nft list table inet sebuntai_egress
sudo ss -lntp
```

On first proxy startup, mitmproxy creates its CA material under `/var/lib/mitmproxy/`. Install only the public certificate for clients that need TLS inspection, and keep the private key in the protected state directory:

```sh
sudo install -o root -g root -m 0644 \
  /var/lib/mitmproxy/mitmproxy-ca-cert.pem \
  /etc/ssl/certs/sebuntai-proxy-ca.pem
```

Configure intended clients to use `http://127.0.0.1:3128` and trust `/etc/ssl/certs/sebuntai-proxy-ca.pem`. For the Assistant app-server, set `HTTP_PROXY`, `HTTPS_PROXY`, and `ALL_PROXY` to that endpoint, `NO_PROXY=localhost,127.0.0.1,::1`, and `CODEX_CA_CERTIFICATE` to the certificate path. After changing a systemd unit, run `sudo systemctl daemon-reload` and restart the affected client; daemon-reload alone does not update a running process's environment.

## Egress firewall configuration

The active unit is `/etc/systemd/system/sebuntai-egress.service`; its source is `/etc/nftables.d/sebuntai-egress.nft`. The nftables table has a filter chain at output priority `-50` and a default `accept` policy. It adds explicit `accept` rules for required flows and explicit `reject` rules for the listed UIDs. Other system firewall rules, including UFW rules, remain separate and can also affect traffic.

The rules include packet and byte counters but no `log` action. `nft list table inet sebuntai_egress` shows current counter totals; it is not a per-request or per-destination event log. Web request details come from the proxy and web monitor.

To add or change an allowed port, update the relevant UID rule in the source file, check the syntax, then reload the unit:

```sh
sudo nft -c -f /etc/nftables.d/sebuntai-egress.nft
sudo systemctl reload sebuntai-egress.service
sudo nft list table inet sebuntai_egress
```

Place the intended allow before the final reject for that UID. Keep exceptions limited to the required account, address, protocol, and port. No reboot is needed for a normal nftables reload. Do not use `nft flush ruleset`; it would remove unrelated firewall rules as well.

## Proxy service

The proxy runs from `/opt/mitmproxy/venv/` with source at `/usr/local/src/mitmproxy-v12.2.3/`. Its root-owned systemd unit is `/etc/systemd/system/sebuntai-proxy.service`; its root-owned method and logging addon is `/etc/mitmproxy/readonly_methods.py`.

The service runs as `mitmproxy:mitmproxy`, uses SELinux context `mitmproxy_u:mitmproxy_r:mitmproxy_t:s0`, listens on loopback port `3128`, and stores its mitmproxy state and CA material under `/var/lib/mitmproxy/`. The unit uses a private state directory, restrictive umask, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `PrivateDevices=yes`, and `NoNewPrivileges=yes`. It requires the web-monitoring service and is configured to restart on failure.

HTTPS method and path inspection depends on the client and mitmproxy completing TLS interception. The addon always records the `CONNECT` destination, including when the TLS session is only tunneled; an opaque tunnel does not reveal its inner URL, method, headers, or body. Verify that each intended client trusts the mitmproxy CA before treating inner HTTPS inspection as established. The service uses `/var/lib/mitmproxy/` as its `confdir`; protect the CA private key there.

## HTTP method policy

The addon permits `GET` and `HEAD` requests by default. Other methods are rejected with HTTP `405`, except for these HTTPS `POST` path prefixes on the exact listed hosts:

| Host | Permitted POST path prefixes |
|---|---|
| `chatgpt.com` and `chat.openai.com` | `/backend-api/codex/responses`, `/backend-api/codex/guardian`, `/backend-api/ps/mcp` |
| `auth.openai.com` | `/oauth/token`, `/oauth/revoke` |

The exception requires HTTPS and port `443` or the default HTTPS port. It matches the exact host and listed path prefix. Other `POST` requests and other methods are rejected. This is an HTTP method/path filter, not a domain allowlist or an analysis of whether a permitted `GET` has side effects. Query parameters are allowed with `GET`; sensitive query values are redacted in logged URLs only when their parameter names match the addon's sensitive-name pattern.

Approved `POST` requests are forwarded, but their request bodies are not stored by this addon. It records selected request and response headers. For `GET`/`HEAD`, it may store response text when the content type is text, JSON, XML, or XHTML, taking at most the first 64 KiB and retaining at most 16,000 decoded characters. It omits response bodies for OpenAI/ChatGPT, Anthropic/Claude, and Google Gemini/Generative Language hostnames. URL credentials and fragments are removed; the URL path and non-sensitive query values may remain in monitoring records.

## Web activity event flow

The addon sends JSON events over a Unix datagram socket at `/run/assistant-web-monitoring/events.sock`. The `assistant_web_monitoring` service owns the runtime socket and stores observed events in its monitoring state and PostgreSQL database. This socket is transient and is recreated at service start.

The addon records tunnel requests, request starts, method rejections, completions, and failures. If it cannot deliver a `tunnel_requested` or `request_started` event, it returns HTTP `503` and does not proceed with that request. Completion, failure, and method-rejection event sends are best effort; a missing event socket can therefore leave some events unrecorded. Check that the web-monitoring service is active and has recreated the socket after a restart.

## Current gaps and limits

- The egress firewall matches UIDs, not the process that originally requested an operation. A command Assistant runs through `sudo` as root is not matched by the Assistant UID reject rules and can make direct outbound connections.
- Assistant's `NOPASSWD: ALL` sudo access is intentional, but it also means Assistant can run as root and change system firewall configuration. The current UID rules do not contain that authority.
- The proxy has no domain allowlist. It can reach public web destinations on ports `80` and `443`, subject to the reserved/private address blocks.
- Human-run Codex sessions are not routed through this AI UID proxy policy.
- nftables counters provide aggregate matches, not flow logs. Detailed web records depend on mitmproxy and the web-monitoring service being healthy.
- SELinux network rules are permissive and do not currently enforce denied access.

These limitations must be resolved or explicitly accepted before describing the current setup as complete egress confinement or complete web-activity logging.

## Validation and troubleshooting

Inspect the active configuration and service state with:

```sh
systemctl status --no-pager sebuntai-egress.service sebuntai-proxy.service assistant-web-monitoring.service
systemctl cat sebuntai-egress.service sebuntai-proxy.service
nft list table inet sebuntai_egress
ss -lntp
journalctl -u sebuntai-egress.service -u sebuntai-proxy.service -u assistant-web-monitoring.service --since today
```

Confirm the proxy is listening only on `127.0.0.1:3128`, PostgreSQL and Ollama are bound to their intended local endpoints, and the expected UID rules appear in the loaded nftables table. Check firewall counters after controlled traffic tests. For event logging, verify the monitoring service is running, the socket exists under `/run/assistant-web-monitoring/`, and proxy logs show successful event sends rather than missing-socket errors.

For a policy change, compare the source file with the loaded table after reload. A successful `systemctl reload` alone does not prove the intended destination restrictions or method exceptions. Test permitted proxy requests, rejected methods, blocked direct application egress, and the monitoring event path separately. A test run as root does not validate the UID restrictions applied to an application account.

## Recovery

Before changing firewall rules or the proxy addon, keep a root-owned copy of the last known-good file. If a new nftables file fails validation, do not reload it. If a reload produces unexpected results, restore the last known-good file, run `nft -c -f` on it, and reload the egress unit. Then inspect the loaded table and confirm unrelated firewall rules remain present.

If the proxy addon changes, restore its known-good copy and restart only `sebuntai-proxy.service`; no system reboot is normally required. If the web-monitoring service is failing, inspect its unit and journal rather than weakening the firewall or proxy failure behavior to work around it.

## Related pages

- [[Isolation Architecture]] — application identities and current egress limitations.
- [[SELinux]] — process domains, network permissions, and permissive-mode limits.
- [[System services]] — service identities, startup dependencies, and reload operations.
- [[Monitoring and reports]] — collection and analysis of web events.
- [[Roadmap]] — future egress enforcement work, including the sudo/root bypass.
