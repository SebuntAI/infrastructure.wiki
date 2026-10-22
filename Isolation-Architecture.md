# Isolation Architecture

## Purpose

SebuntAI is AI infrastructure built around OS-wide isolation. The primary AI application, `assistant`, is intended to handle broad system tasks. Separate supplementary applications observe its command execution, web activity, and resource usage. The human operator reviews reports independently.

The security objective is to give applications the authority their roles require while keeping their code, data, and system controls separated. The operating system—not an agent's prompt or self-imposed restrictions—is intended to enforce those boundaries.

This page separates the intended architecture from the current host state. Host details were checked on **2026-10-22**. Assistant's unrestricted passwordless sudo is an intentional capability. SELinux remains permissive, so several intended boundaries are not currently enforced against all of its actions.

## Applications and identities

| Unix account | Role | Configured SELinux login / service domain |
|---|---|---|
| `assistant` | Primary AI application for broad system operations | `assistant_u` / `assistant_t` |
| `assistant_cmd_monitoring` | Collects and analyzes Assistant command execution | `assistant_cmd_monitoring_u` / `assistant_cmd_monitoring_t` |
| `assistant_web_monitoring` | Collects and analyzes Assistant web activity | `assistant_web_monitoring_u` / `assistant_web_monitoring_t` |
| `system_resources_monitoring` | Samples CPU, memory, swap, and root filesystem usage | `system_resources_monitoring_u` / `system_resources_monitoring_t` |
| `tux` | Separate terminal-oriented AI assistant | `tux_u` / `tux_t` |
| `mitmproxy` | Web inspection proxy used by AI application traffic | `mitmproxy_u` / `mitmproxy_t` |
| `human` | Interactive operator and administrator | `human_u`; not a dedicated confined application domain |

The AI service accounts use `/nonexistent` as their home and `/usr/sbin/nologin` as their shell. `human` is the interactive account. The `reports` TUI has no separate Unix account or SELinux domain; it runs as `human`.

Unix accounts, SELinux login mappings, and SELinux process domains are distinct things. A process must be checked in its actual SELinux context; changing its Unix UID alone does not demonstrate a service-domain transition.

## Primary Assistant authority and current limitation

The Assistant app-server runs as Unix user `assistant` from `/opt-ai/assistant/bin/codex`. The account is in the `sudo` group and currently has `NOPASSWD: ALL`. This is intentional for broad system operation.

That authority has a security consequence: Unix permissions alone cannot protect root-readable or root-writable files from commands the Assistant runs through sudo. The app-server's systemd unit currently has `NoNewPrivileges=no` and `ProtectSystem=no`.

SELinux policy defines a separate Assistant domain, but the host is in permissive mode. SELinux records policy violations without blocking them. As a result, the current setup does **not** establish an enforced boundary preventing the Assistant from reaching protected administration infrastructure when it acts with root privileges. Treat this as an explicit development-state limitation, not as a verified isolation guarantee.

## Source, runtime, and system configuration

Application source repositories are maintained under `/usr/local/bin/ai-sources/`:

```text
/usr/local/bin/ai-sources/
├── assistant/
├── assistant_cmd_monitoring/
├── assistant_web_monitoring/
├── system_resources_monitoring/
├── reports/
└── tux/
```

The Python applications use a `src/` package layout. PostgreSQL schemas remain in each applicable repository's `db/` directory. These repositories are root-managed on this host.

Deployed launchers and runtime support are under `/opt-ai/<application>/`. `/opt-ai` is not just a source checkout: it contains executable entry points, virtual environments, and application support files. The application accounts should not be able to change their own deployed code or another application's deployment.

Service units and security configuration are maintained in system space, including `/etc/systemd/system/`, `/etc/selinux/`, `/var/lib/selinux/`, `/usr/share/selinux/`, and the local SELinux policy source directory. AI applications must not be able to change these controls.

## Short-term memory and long-term memory

SebuntAI uses two separate memory stores. **Short-term memory** is application-specific working context kept in the human user's state tree. **Long-term memory** is durable, searchable conversation history stored in PostgreSQL. Monitoring event records are separate from both kinds of memory.

### Short-term memory: per-agent files

Short-term memory lives under:

```text
/home/human/.local/state/memory/<agent-name>/
```

Current directories include `assistant`, `assistant_cmd_monitoring`, `assistant_web_monitoring`, `system_resources_monitoring`, and `tux`. The application service accounts have `/nonexistent` as their home, so these are explicit user-space paths, not paths resolved relative to each service account's `~`.

Each agent's memory directory is separately owned and permissioned for that agent. The intent is that an application reads and updates only its own short-term memory. These files persist across reboots; “short-term” describes their role as recent working context, not use of the volatile `/run` filesystem. The directories exist per agent, but conversational memory is currently implemented for Assistant and Tux; the monitoring agents primarily persist events and analysis in their monitoring stores.

Unix ownership and ACLs separate ordinary application processes. They do not contain commands the primary Assistant runs as root through sudo while SELinux remains permissive.

Assistant's memory hook keeps recent conversation sessions in:

```text
/home/human/.local/state/memory/assistant/codex-home/assistant-memory/short-term.json
```

The hook uses recent or keyword-relevant turns as context. Tux keeps its recent conversation state in:

```text
/home/human/.local/state/memory/tux/memory.json
```

The underlying Codex app-server also retains its own SQLite state files under Assistant's `CODEX_HOME`. Those files are separate from the custom Assistant memory hook's PostgreSQL store and remain present on this host. The custom hook's conversation persistence is the JSON short-term file plus PostgreSQL long-term memory; a strict requirement to eliminate SQLite state would need separate work on the underlying app-server.

### Long-term memory: PostgreSQL

Each AI agent has a separate PostgreSQL database and matching login role. Applications connect over the local Unix socket using peer authentication; the Unix account is mapped to its corresponding PostgreSQL role. The applications do not use the `postgres` administrative role. The six application/operator roles checked on the host are ordinary login roles without superuser, database-creation, or role-creation attributes. Currently, `reports` is not a separate database-backed agent; it queries as `human`.

Assistant and Tux currently implement conversational long-term memory using PostgreSQL and `pgvector`:

- `threads` stores conversation/session summaries and their embeddings.
- `requests` and `responses` store conversation turns and embeddings.
- Retrieval searches stored embeddings for relevant historical conversations, then loads a bounded set of matching turns as context.
- Assistant's memory hook updates the short-term file and persists completed turns and updated summaries to PostgreSQL. Its embedding endpoint is the local Ollama service.

The monitoring databases store monitoring records rather than conversational memory:

| Database | Main records | Application access |
|---|---|---|
| `assistant` | `threads`, `requests`, `responses` | Assistant CRUD; human CRUD |
| `assistant_cmd_monitoring` | `command_execution_events` | Command monitor CRUD; Assistant read; human CRUD |
| `assistant_web_monitoring` | `web_activity_events`, analyses, content chunks | Web monitor CRUD; Assistant read; human CRUD |
| `system_resources_monitoring` | `resource_samples` | Resource monitor CRUD; Assistant read; human CRUD |
| `tux` | `threads`, `requests`, `responses` | Tux CRUD; Assistant read; human CRUD |

The `reports` TUI runs as `human`. The intended workflow is for its Generate action to dispatch the request to the monitoring agent for the selected report: `assistant_web_monitoring` for web activity, `assistant_cmd_monitoring` for command activity, or `system_resources_monitoring` for resource usage. That agent performs the report query using its existing Unix identity and matching PostgreSQL role, then returns the result to the TUI. This does not require a separate reports identity.

This dispatch workflow is planned and is not yet implemented. The current reports program queries PostgreSQL directly as `human`; its fixed `SELECT` queries and read-only transactions are application-level restrictions, while the `human` PostgreSQL role has CRUD access to the listed tables. Implementation should authorize the TUI to invoke only the corresponding report operation under each monitoring identity, and keep report queries read-only. The database role and query boundary should be documented accurately; do not describe the current human role as read-only.

## Monitoring data and transient communication

Command and web monitoring state is kept separately from memory:

```text
/home/human/.local/state/assistant-monitoring/cmd-monitoring/
/home/human/.local/state/assistant-monitoring/web-monitoring/
```

The command monitor collects Assistant `execve`/`execveat` audit records, redacts common credential patterns, writes JSONL events, and stores normalized records in PostgreSQL. The web monitor receives events from Assistant web tooling and the proxy, keeps JSONL records, and stores structured events, analyses, and content chunks in PostgreSQL. The system resource monitor samples CPU, memory, swap, and root filesystem use; it writes samples to PostgreSQL and warning/recovery messages to the system journal.

Transient sockets and runtime coordination belong under `/run/`. Long-lived monitoring records belong in their separate state directories, PostgreSQL, or the journal as appropriate; they are not short-term memory.

## SELinux status

SELinux is enabled with policy `default`. Both the running mode and `/etc/selinux/config` are **permissive**. The installed local module is `local` at priority `400`; the application login mappings and separate service domains are configured.

In permissive mode, SELinux labels and policy rules are useful for development and audit, but SELinux does not block the accesses they deny. Unix DAC and ACLs still apply to ordinary application processes. Privileged commands run through sudo can bypass Unix DAC, which makes the permissive status especially significant for the primary Assistant.

Do not describe a protected path as SELinux-enforced until the system is in enforcing mode and the access boundary has been verified. No reboot or switch to enforcing mode is implied by this architecture page.

## systemd and process separation

The Assistant app-server and monitoring agents are launched through system-level units in `/etc/systemd/system/`, each with its matching Unix service identity. systemd settings vary by service; they are not a uniform sandbox. For example, the primary Assistant unit currently has no `ProtectSystem` restriction and allows new privileges. The system resource monitor unit has `ProtectSystem=strict` and `NoNewPrivileges=yes`.

Tux is a separate application with its own source, runtime, Unix account, and SELinux mapping. `reports` is an interactive human-run tool rather than a dedicated system service.

## Network boundaries

The active `sebuntu-ai-egress.service` loads the nftables rules in `/etc/nftables.d/sebuntu-ai-egress.nft`. For the AI Unix UIDs, the rules allow local PostgreSQL on port `5432` and Ollama on port `11434`; Assistant processes may also connect to the local proxy on `127.0.0.1:3128`. The proxy runs as the separate `mitmproxy` identity and can reach public HTTP/HTTPS destinations; there is no domain allow-list at this stage. Its method policy permits `GET` and `HEAD` by default and rejects other methods, with narrow `POST` path exceptions for the ChatGPT/Codex response, guardian, MCP, and OpenAI OAuth endpoints.

This egress policy matches Unix UIDs. A command run by Assistant through sudo runs with a different UID (typically root), which is not covered by the AI-UID reject rules. Since Assistant has unrestricted sudo and SELinux is permissive, UID-based nftables rules do not currently guarantee that all of its Internet traffic traverses the proxy. This bypass must be addressed before claiming complete egress confinement.

The human user's ordinary interactive sessions are not subject to the AI-UID egress rules. The reports application invokes the human user's authenticated Codex CLI to generate narratives, so that model traffic is outside the AI service-account proxy rule.

## Cross-application access

Communication is permitted only where a defined function requires it:

- Assistant can read monitoring records and Tux's long-term memory tables; it has write access to its own long-term memory tables.
- Monitoring agents write their own event/sample records. The human role can review and manage records.
- Assistant and the proxy submit web-activity events to the web monitor through the designated local event-ingestion path; transient socket state is kept under `/run/`.
- Applications reach PostgreSQL and Ollama on local endpoints. Internet access for application UIDs is routed through the proxy as described above.

These database grants and Unix socket paths are operating-system/database controls. They are separate from application prompts and tool descriptions.

## Validation and current limits

Useful checks include:

```sh
getenforce
sestatus
semanage login -l
semodule -lfull | grep -E '(^|[[:space:]])local([[:space:]]|$)'
ps -eZ
namei -l /home/human/.local/state/memory/assistant/codex-home/assistant-memory/short-term.json
sudo -u postgres psql -l
journalctl -u assistant-app-server.service --since today
sudo nft list table inet sebuntu_ai_egress
```

The host currently has distinct Unix application accounts, PostgreSQL roles and databases, service units, SELinux mappings/domains, application-specific short-term memory directories, and UID-based egress rules. Assistant's unrestricted passwordless sudo is intentional. Current isolation gaps include permissive SELinux, an egress bypass for commands running as root, and reports using the human database role.

## Related pages

- [[Overview]] — SebuntAI's purpose and application roles.
- [[Security Model]] — threats, trust boundaries, and protected assets.
- [[Intro]] — base operating system and SELinux mode.
- [[SELinux]] — local policy, labels, domains, and policy administration.
- [[Unix accounts]] — account setup, groups, and privileges.
- [[Filesystem layout]] — source, runtime, memory, and monitoring paths.
- [[PostgreSQL]] — databases, roles, grants, and authentication.
- [[System services]] — service identities and systemd configuration.
- [[Network and proxy]] — nftables, proxy routing, and HTTP method policy.
- [[Monitoring and reports]] — event collection and reporting.
- [[Roadmap]] — planned work and remaining implementation.
