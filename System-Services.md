# System services

## Purpose

Systemd runs SebuntAI's persistent applications under dedicated Unix accounts and, where configured, explicit SELinux domains. Unit files and service launchers are system-managed; application accounts must not be able to change them. Service dependencies coordinate startup, while application data and logs remain in their own storage locations or the system journal.

This page records the deployed units on the development host and gives the basic operator workflow. It does not claim that every enabled unit is healthy.

## Current host state

The units were inspected on **2026-10-25**. The application and monitoring units are installed in `/etc/systemd/system/` and owned by `root:root` with mode `0644`.

| Unit | Unix identity | SELinux context | Purpose and current state |
|---|---|---|---|
| `assistant-app-server.service` | `assistant` (supplementary group `sudo`) | `assistant_u:assistant_r:assistant_t:s0` | Codex app-server, bound to `127.0.0.1:44038`; active. Uses a per-start capability token in `/run/assistant/` and the local proxy. |
| `assistant-cmd-monitoring.service` | `assistant_cmd_monitoring` | `assistant_cmd_monitoring_u:assistant_cmd_monitoring_r:assistant_cmd_monitoring_t:s0` | Command event monitor; active. |
| `assistant-web-monitoring.service` | `assistant_web_monitoring` (supplementary group `assistant_web_monitoring_ingest`) | `assistant_web_monitoring_u:assistant_web_monitoring_r:assistant_web_monitoring_t:s0` | Web event monitor and event socket; active. Creates `/run/assistant-web-monitoring/events.sock`. |
| `system-resources-monitoring.service` | `system_resources_monitoring` | `system_resources_monitoring_u:system_resources_monitoring_r:system_resources_monitoring_t:s0` | System resource monitor; enabled, but failing and repeatedly restarting. |
| `sebuntai-proxy.service` | `mitmproxy` (supplementary group `assistant_web_monitoring_ingest`) | `mitmproxy_u:mitmproxy_r:mitmproxy_t:s0` | Local mitmproxy on `127.0.0.1:3128`; active. |
| `sebuntai-egress.service` | system service (root) | system domain | Applies the nftables egress table as a `Type=oneshot` unit; enabled and completed successfully. |

SELinux is in **permissive** mode. The configured service contexts therefore identify intended domains, but SELinux denials do not block access. See [[SELinux]] for the distinction between a configured mapping and effective enforcement.

The web monitor launcher uses a `PYTHONPATH` pointing into its source package and starts successfully. Its service log reports the runtime socket and JSONL log paths. Past journal entries show Ollama analysis timeouts and at least one PostgreSQL write timeout; a running process alone does not guarantee all event analysis or persistence is succeeding.

## Service responsibilities and relationships

- `assistant-app-server.service` starts the primary Assistant app-server as `assistant`. It requires the proxy and web-monitoring service, sets HTTP proxy variables to `127.0.0.1:3128`, and trusts the configured proxy CA. It binds only to loopback and writes its transient capability token below `/run/assistant/`.
- `assistant-web-monitoring.service` runs before the app-server and provides the Unix datagram socket consumed by the proxy event addon. Its persistent event log is under `/home/human/.local/state/assistant-monitoring/web-monitoring/`; transient socket state is under `/run/assistant-web-monitoring/`.
- `sebuntai-proxy.service` runs as the non-login `mitmproxy` account and requires the web monitor so the event socket is available. Its CA state is held under `/var/lib/mitmproxy/`. The proxy and egress design is described in [[Network and proxy]].
- `assistant-cmd-monitoring.service` is the single command-monitoring service. There is no separate collector service. It is ordered after and wants `auditd` and PostgreSQL.
- `system-resources-monitoring.service` is ordered after and wants PostgreSQL. Its unit currently enables additional systemd restrictions, including `NoNewPrivileges`, `PrivateTmp`, `PrivateDevices`, `ProtectSystem=strict`, and `ProtectHome`.
- `sebuntai-egress.service` loads `/etc/nftables.d/sebuntai-egress.nft` before `network-pre.target`. It is a oneshot configuration loader, so `active (exited)` is the expected state after successful application; it is not a continuously running daemon.

The `reports` TUI is currently launched interactively by `human`; it is not a systemd service. The planned workflow is for report generation to dispatch to the corresponding existing monitoring identity, without introducing a separate reports account. The dispatch mechanism and narrowly scoped query permissions remain to be completed.

## Unit and executable locations

System unit files reside under `/etc/systemd/system/`. The current service launchers are:

| Service | Launcher |
|---|---|
| Assistant app-server | `/opt-ai/assistant/bin/codex` |
| Command monitoring | `/usr/bin/assistant-cmd-monitoring` → `/opt-ai/assistant_cmd_monitoring/bin/assistant-cmd-monitoring` |
| Web monitoring | `/opt-ai/assistant_web_monitoring/bin/assistant-web-monitoring` |
| Resource monitoring | `/usr/bin/system-resources-monitoring` → `/opt-ai/system_resources_monitoring/bin/system-resources-monitoring` |
| Proxy | `/opt/mitmproxy/venv/bin/mitmdump` |
| Egress rules | `/usr/sbin/nft` with `/etc/nftables.d/sebuntai-egress.nft` |

The source repositories are under `/usr/local/bin/ai-sources/` on this host. The assistant and monitoring runtime layouts and deployment process are still evolving. The current infrastructure repository contains the proxy and egress unit sources, but does not yet contain the Assistant or monitoring unit files. Until those are checked in, the live `/etc/systemd/system/` copies are the only inspected versions for those services; they are not a reproducible deployment source.

## Inspect and operate services

Use these read-only commands to inspect the unit definitions, identity, current status, and recent journal output:

```sh
systemctl status --no-pager assistant-app-server.service
systemctl cat assistant-app-server.service
systemctl show assistant-app-server.service \
  -p User -p Group -p SELinuxContext -p ExecStart -p ActiveState -p SubState
journalctl -u assistant-app-server.service --since today --no-pager
```

Substitute the relevant service name to inspect another unit. For monitoring services, inspect both the journal and the data sink they are expected to update. A service marked `enabled` is configured for boot; `active (running)` only means its process is alive; neither status alone proves useful events are being collected and persisted.

After an administrator edits or installs a unit:

```sh
sudo systemd-analyze verify /etc/systemd/system/example.service
sudo systemctl daemon-reload
sudo systemctl restart example.service
sudo systemctl status --no-pager example.service
journalctl -u example.service -n 100 --no-pager
```

`daemon-reload` makes systemd reread unit files; it does not restart an already running process. Restart the affected unit to apply changed execution settings or environment. To enable a reviewed unit at boot and start it now, use `systemctl enable --now`; do not use that command as a substitute for checking the unit first.

For monitor services, inspect the symlink, wrapper target, and Python error before restarting after a repair:

```sh
readlink -f /usr/bin/assistant-cmd-monitoring
readlink -f /usr/bin/system-resources-monitoring
sed -n '1,20p' /opt-ai/assistant_cmd_monitoring/bin/assistant-cmd-monitoring
sed -n '1,20p' /opt-ai/system_resources_monitoring/bin/system-resources-monitoring
journalctl -u assistant-cmd-monitoring.service \
  -u system-resources-monitoring.service -n 100 --no-pager
```

Avoid masking failures by weakening SELinux, systemd restrictions, or filesystem permissions. Diagnose the specific failure, then confirm the process identity, SELinux context, expected socket/files/database writes, and absence of repeated restart failures.

## Logging and runtime files

Service stdout and stderr are collected by the system journal unless the unit explicitly configures another destination. Inspect logs with `journalctl -u <unit>`. Application-specific persistent events belong in their designated state directories or PostgreSQL; transient sockets, PID files, and per-start credentials belong under `/run/` and are recreated after reboot.

For example, the web monitor logs to its application state directory and creates its event socket under `/run/assistant-web-monitoring/`. The Assistant app-server token is generated on service start under `/run/assistant/`. The proxy's CA material is persistent service state under `/var/lib/mitmproxy/`; protect its private key.

## Security and operational boundaries

- Keep service definitions, scripts, application code, proxy configuration, and egress policy root-managed. Runtime accounts should not be able to alter the units that define their own execution.
- Service `User=`, `Group=`, supplementary groups, and `SELinuxContext=` are separate controls. Verify each on the running process (`systemctl show`, `ps -eo label,user,group,pid,args`).
- The Assistant unit intentionally includes the `sudo` supplementary group. The host's sudo policy grants Assistant `NOPASSWD: ALL`; a command that Assistant runs through sudo can execute as root and is outside ordinary per-UID egress matching. This is an accepted operational capability, not confinement supplied by systemd. See [[Security Model]] and [[Network and proxy]].
- The Assistant unit does not set `NoNewPrivileges=yes`, because the current operational design permits sudo. The monitoring units have distinct settings; in particular, the resource-monitoring unit uses stronger systemd sandbox directives than the Assistant unit.
- SELinux remains permissive, so systemd sandboxing and Unix permissions can still restrict operations, but configured SELinux policy denials are not enforced.
- Do not create a second command collector service. Command event collection and analysis belong to the single `assistant-cmd-monitoring.service`.

## Configuration sources and remaining work

The checked-in infrastructure repository currently provides the proxy and egress unit definitions under [`network-and-proxy/systemd/`](https://github.com/SebuntAI/infrastructure/tree/main/network-and-proxy/systemd). The application and monitoring unit files have not yet been added to the infrastructure repository. Add reviewed copies there before relying on this host as a reproducible deployment reference.

Remaining service work includes:

- Validate command- and resource-monitoring event collection and persistence.
- Resolve and document web-monitoring Ollama and PostgreSQL timeouts, and verify end-to-end proxy event delivery after service restarts.
- Check in the application and monitoring unit files and their deployment procedure in the infrastructure repository.
- Implement the report TUI's dispatch to existing monitoring identities and validate its database access.
- Validate all service domains and access boundaries while SELinux remains permissive. Do not switch to enforcing mode as part of this work.

## Related Documentation

- [[Overview]] — SebuntAI's purpose and component overview.
- [[Security Model]] — security goals, trust boundaries, and limitations.
- [[Isolation Architecture]] — application identities and isolation boundaries.
- [[SELinux]] — service domains, policy, and permissive-mode limitations.
- [[Unix accounts]] — service accounts, groups, and sudo privileges.
- [[Filesystem layout]] — code, runtime data, logs, and monitoring paths.
- [[Network and proxy]] — proxy services and application egress rules.
- [[PostgreSQL]] — database roles, permissions, and service access.
- [[Monitoring and reports]] — monitor agents, event collection, and report workflow.
- [[Roadmap]] — planned infrastructure work and documentation status.
