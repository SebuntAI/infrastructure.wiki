# SELinux

## Purpose

SebuntAI uses SELinux as a mandatory access-control layer between AI processes and system resources. Unix users and file permissions remain important, but they are not the only access boundary. SELinux assigns process domains and file types, then policy rules determine which operations are permitted between them.

SELinux must be considered separately from Unix identity. A Unix user such as `assistant`, an SELinux login identity such as `assistant_u`, a role such as `assistant_r`, and a process domain such as `assistant_t` are related but distinct. Check the process context itself; running a command under another Unix UID does not by itself place it in that account's SELinux domain.

## Current host state

Host state was checked on **2026-10-23**:

- The policy store is `default` (`SELINUXTYPE=default`).
- SELinux is enabled and currently **permissive**. `getenforce` reports `Permissive`; `/etc/selinux/config` also sets `SELINUX=permissive`.
- The local policy module is installed as `local` at priority `400`.
- Application SELinux login mappings and service domains are configured. The running Assistant process was observed in `assistant_u:assistant_r:assistant_t:s0`; mitmproxy was observed in `mitmproxy_u:mitmproxy_r:mitmproxy_t:s0`.
- SELinux source and build files are maintained under `/etc/selinux/local-policy/` and are root-owned. The source directory and its policy files are mode `0700` and `0600` respectively.

Permissive mode records policy denials but does not block the denied operation. File labels and domain transitions can be inspected in this mode, but it does **not** provide effective MAC enforcement. Unix DAC and ACLs continue to apply to ordinary processes. In particular, Assistant has intentional `NOPASSWD: ALL` sudo access; while SELinux remains permissive, a sudo command running as root is not confined by the Assistant domain's SELinux rules.

Do not switch SELinux to enforcing mode or alter boot configuration as part of routine policy development. A separate approved change, validated policy, and recovery plan are required before enforcement is considered.

## Setup manual for Ubuntu 24.04

Ubuntu uses AppArmor by default. SELinux packages are available, but SELinux setup and policy maintenance on Ubuntu require additional manual work. See [Ubuntu's security documentation](https://documentation.ubuntu.com/security/security-features/privilege-restriction/) for its platform support notes.

This section records the current host configuration and outlines a repeatable preparation sequence. These are documentation steps, not a request to change the current host. In particular, activation changes boot configuration and schedules relabeling; do not run it on this VPS without an approved maintenance window and recovery access.

### Install the SELinux packages

The host has the following SELinux components installed: `selinux-basics`, `selinux-policy-default`, `selinux-utils`, `policycoreutils`, `policycoreutils-python-utils`, `policycoreutils-dev`, `selinux-policy-dev`, and `auditd`. These provide the default policy, management commands, module build tools, and AVC audit records.

On a prepared Ubuntu 24.04 host, the package installation command is:

```sh
sudo apt update
sudo apt install selinux-basics selinux-policy-default selinux-utils policycoreutils policycoreutils-python-utils policycoreutils-dev selinux-policy-dev auditd
```

Confirm the Ubuntu `universe` component is enabled in the configured package sources. Review the package manager's proposed changes before confirming. Confirm the installed tool paths with `command -v` because paths can vary between distributions and package versions.

### Configure permissive mode and the default policy

Before activating SELinux, set the configuration in `/etc/selinux/config` to:

```ini
SELINUX=permissive
SELINUXTYPE=default
```

Permissive mode loads the policy and records denials without enforcing them. It is the required development mode for this project. Do not use `enforcing` or `disabled` as a troubleshooting workaround.

### Activate SELinux on a new host
(https://documentation.ubuntu.com/security/security-features/privilege-
  restriction/
The installed `selinux-activate` script edits the system bootloader configuration, runs the corresponding bootloader update, and creates `/.autorelabel`. The next boot may perform a full filesystem relabel and may take noticeably longer. Review the script and bootloader in use first, preserve a recovery path, and schedule activation as a separate authorized system change.

When activation is authorized on a new host, the package provides:

```sh
sudo selinux-activate
```

This command is **not** part of ordinary local-policy rebuilds and was not run as part of preparing this manual. After the planned reboot and relabel, verify that SELinux is active and permissive:

```sh
getenforce
sestatus
cat /sys/kernel/security/lsm
```

Expected for this setup: `getenforce` reports `Permissive`, `sestatus` reports policy `default`, and the kernel LSM list includes `selinux`. Investigate boot, policy-load, and audit errors before creating local application rules.

### Establish and validate the local policy source

Keep local policy source in a root-controlled directory, separate from build output and the installed module store. On this host the source files are `/etc/selinux/local-policy/source/local.te`, `local.if`, and `local.fc`; the build area is `/etc/selinux/local-policy/build/`. Preserve the existing files before editing because `local.te` also contains rules for system domains unrelated to SebuntAI.

After installing policy files or defining login mappings, inspect the result before changing labels or restarting services:

```sh
semanage login -l
semanage user -l
semodule -lfull | grep -E '(^|[[:space:]])local([[:space:]]|$)'
ps -eZ
ausearch -m AVC,USER_AVC -ts recent
```

The local application domains, file contexts, and current rules are described below. Use the build, audit, validation, and recovery procedures in this page for subsequent policy changes. Keep the host permissive throughout this development work.

### Map application accounts to SELinux users

After installing a policy that defines the application roles, create an SELinux user record that can use each role, then map the Unix login to that SELinux user. These records are managed with `semanage`; they are not declarations in `local.te`. For example, on a fresh setup with no existing records:

```sh
sudo semanage user -a -R assistant_r assistant_u
sudo semanage login -a -s assistant_u assistant

sudo semanage user -a -R "assistant_cmd_monitoring_r assistant_cmd_audit_reader_r" assistant_cmd_monitoring_u
sudo semanage login -a -s assistant_cmd_monitoring_u assistant_cmd_monitoring

sudo semanage user -a -R assistant_web_monitoring_r assistant_web_monitoring_u
sudo semanage login -a -s assistant_web_monitoring_u assistant_web_monitoring

sudo semanage user -a -R system_resources_monitoring_r system_resources_monitoring_u
sudo semanage login -a -s system_resources_monitoring_u system_resources_monitoring

sudo semanage user -a -R tux_r tux_u
sudo semanage login -a -s tux_u tux

sudo semanage user -a -R mitmproxy_r mitmproxy_u
sudo semanage login -a -s mitmproxy_u mitmproxy

sudo semanage user -a -R "system_r unconfined_r" human_u
sudo semanage login -a -s human_u human
```

The `-a` form is for new records. On an existing host, inspect `semanage user -l` and `semanage login -l` first; use `-m` to modify an existing record rather than adding a duplicate. Verify the resulting context of the actual service process after its next launch. The `human_u` mapping includes `unconfined_r` by design, so it is not a confined application identity.

## Policy organization

The host uses the distribution's `default` SELinux policy plus a local module. The module source is kept separately from generated build artifacts and the installed policy store:

| Location | Purpose |
|---|---|
| `/etc/selinux/config` | SELinux mode and policy-store configuration. |
| `/etc/selinux/local-policy/source/local.te` | Local type-enforcement policy: domains, roles, types, transitions, and access rules. |
| `/etc/selinux/local-policy/source/local.if` | Reusable local policy interfaces. |
| `/etc/selinux/local-policy/source/local.fc` | File-context expressions packaged with the local module. |
| `/etc/selinux/local-policy/build/` | Compiled packages, intermediate files, and retained build snapshots. |
| `/var/lib/selinux/default/active/modules/400/local/` | Installed local module representation in the active policy store. Manage this through SELinux tools, not by editing its generated files. |
| `/etc/selinux/default/contexts/` | Distribution context configuration for the `default` policy. |

The SELinux tools checked on this host are installed at:

| Tool | Path |
|---|---|
| `getenforce` | `/usr/sbin/getenforce` |
| `semodule` | `/usr/sbin/semodule` |
| `semanage` | `/usr/sbin/semanage` |
| `restorecon` | `/usr/sbin/restorecon` |
| `setfiles` | `/usr/sbin/setfiles` |
| `checkmodule` | `/usr/bin/checkmodule` |
| `checkpolicy` | `/usr/bin/checkpolicy` |
| `semodule_package` | `/usr/bin/semodule_package` |

Confirm paths with `command -v` before following build or labeling procedures on another distribution or after package changes.

The local source is protected system configuration. AI applications must not be able to edit it, change installed modules or policy configuration, or run policy-management tools in a way that changes the policy. The policy source contains both SebuntAI-specific rules and existing local compatibility grants for system domains. Review and preserve unrelated rules when editing it; do not replace `local.te` with only the AI-specific section.

## Identities and process domains

SELinux contexts generally have the form `user:role:type:level`. The type component identifies the domain used by type-enforcement rules. The local policy source defines separate application roles, domains, and executable entry-point types for:

| Unix account | SELinux login identity | Application domain |
|---|---|---|
| `assistant` | `assistant_u` | `assistant_t` |
| `assistant_cmd_monitoring` | `assistant_cmd_monitoring_u` | `assistant_cmd_monitoring_t` |
| `assistant_web_monitoring` | `assistant_web_monitoring_u` | `assistant_web_monitoring_t` |
| `system_resources_monitoring` | `system_resources_monitoring_u` | `system_resources_monitoring_t` |
| `tux` | `tux_u` | `tux_t` |
| `mitmproxy` | `mitmproxy_u` | `mitmproxy_t` |

The first five mappings are listed by `semanage login -l`, and their service entry points and role transitions are defined in the local policy. `mitmproxy` is configured separately. `human` maps to `human_u`; it is not one of the confined application service domains. A configured mapping or policy transition is not proof that a particular running process entered the expected domain. Verify the process with `ps -eZ` or `ps -p <pid> -Z`.

## Types and file contexts

The policy assigns types to executable entry points, code, memory, monitoring data, runtime sockets, and protected system paths. Examples include `assistant_t` for the Assistant process domain, `assistant_exec_t` for its domain-transition entry point, and `assistant_memory_t` for Assistant short-term memory. A process domain and a file type are different types even when their names are related.

### What `local.te` defines

`local.te` is the type-enforcement source. Its first section contains local access rules for existing system domains, including `getty_t`, `initrc_t`, `kmod_t`, `sshd_t`, `system_dbusd_t`, systemd journal/network/tmpfiles domains, `udev_t`, and `mount_t`. These are compatibility rules outside the AI application policy. They must be reviewed and preserved when changing this shared module; replacing the file with only the SebuntAI section could remove them.

The SebuntAI section then:

- Declares distinct roles, process domains, and executable entry-point types for `assistant`, the three monitoring services, and `tux`. `init_daemon_domain()` associates service entry points with their domains, and role transitions let system services enter those roles.
- Defines `assistant_cmd_audit_reader_t` as a separate domain for the narrowly allowlisted audit-query operation. The command monitor domain itself is not granted access to the audit logs.
- Declares shared path types (`ai_code_root_t`, `ai_state_path_t`, `ai_memory_root_t`, `ai_monitoring_root_t`, and `ai_human_private_t`) plus per-application code, memory, and monitoring-work types.
- Allows only directory traversal (`search`) on selected shared parent types. It does not grant directory listing or file reads by itself.
- Gives each application read access to its own code type. The memory and monitoring-work types are separately managed by their matching application domains. Tux also manages its own state type.
- Gives Assistant permission to execute the explicitly typed Python helper entry points, while its application source and other agent code remain read-only to their corresponding process domains.
- Provides the web-monitoring datagram event channel. Assistant and mitmproxy can reach the socket to submit events; the web-monitoring domain owns the runtime socket and receives them. This does not grant Assistant read access to the web-monitoring event files.
- Allows the web-monitoring, command-monitoring, and system-resource domains to execute the specifically labeled PostgreSQL client and connect through the PostgreSQL SELinux interface. The web-monitoring domain also has SELinux permission to connect to the `ollama_port_t` port. The system-resource domain can read kernel system state and filesystem metadata needed for its samples. The audit-reader domain can read audit logs and configuration for the fixed query path. SELinux socket permissions complement host firewall rules and PostgreSQL grants; they do not replace either.
- Defines the mitmproxy domain and separate code, configuration, runtime, and state types. The proxy reads its code/configuration, manages its state, and receives the network, DNS, certificate, and runtime permissions needed by its service.

The policy uses reference-policy macros such as `list_dirs_pattern`, `read_files_pattern`, and `manage_files_pattern` to express groups of class permissions. These macros expand to specific SELinux allow rules; the word `allow` introduces a rule but does not mean “list only” or “read only” on its own. Review the macro expansion and target type when evaluating access.

### What `local.fc` labels

`local.fc` maps path expressions to SELinux object types. It does not grant access; `local.te` rules determine what a process can do with the resulting type. Current entries are grouped as follows:

| Paths covered by `local.fc` | Label purpose |
|---|---|
| `/opt-ai` | `ai_code_root_t`, used for shared parent-directory traversal. |
| `/opt-ai/assistant/**` and `/usr/local/bin/ai-sources/assistant/**` | `assistant_code_t`; Assistant helper launchers have the separate `assistant_python_exec_t` type. |
| `/opt-ai/assistant_cmd_monitoring/**` and its source tree | `assistant_cmd_monitoring_code_t`. |
| `/opt-ai/assistant_web_monitoring/**` and its source tree | `assistant_web_monitoring_code_t`. |
| `/opt-ai/system_resources_monitoring/**` and its source tree | `system_resources_monitoring_code_t`. |
| `/opt-ai/tux/**` and its source tree | `tux_code_t`. |
| `/opt-ai/reports/**` and `/usr/local/bin/ai-sources/reports/**` | `assistant_reports_code_t`. |
| Service launchers under `/opt-ai/*/bin/` and `/usr/bin/` | Application-specific executable-entry types that trigger service domain transitions. |
| `/usr/lib/postgresql/16/bin/psql` | Give the PostgreSQL client a specific executable type used by monitoring-domain rules. |
| `/etc/systemd/system/assistant-cmd-monitoring.service`, `assistant-web-monitoring.service`, and `system-resources-monitoring.service` | Keep the monitoring unit files labeled as systemd units. |
| `/run/assistant-web-monitoring/` | Label the transient web-monitoring socket directory separately from persistent monitoring records. |
| `/etc/selinux/local-policy/` | Keep local SELinux policy assets under the SELinux configuration type. |
| `/opt/mitmproxy/venv/`, `/usr/local/src/mitmproxy-v12.2.3/`, `/etc/mitmproxy/`, `/var/lib/mitmproxy/`, and `/etc/systemd/system/sebuntai-proxy.service` | Separate the proxy's executable/runtime, code, configuration, writable state, and unit labels. |

The source file also retains an older `/usr/local/bin/ai-sources/assistant-python/` code-path expression. Confirm whether this legacy path is still used before removing the rule.

The per-agent short-term memory and monitoring paths under `/home/human/.local/state/` are **not** defined in `local.fc` on this host. Their persistent expressions are stored as local `semanage fcontext` rules. Keep these two configuration sources distinct when reviewing, backing up, or rolling back labels.

The current user-space `semanage fcontext` rules assign the parent and agent-specific types as follows:

| Path | Type |
|---|---|
| `/home/human/.local` and `.local/state` | `ai_state_path_t` |
| `/home/human/.local/bin`, `/home/human/.local/share`, and `/home/human/.local/state/pipx` | `ai_human_private_t` |
| `/home/human/.local/state/assistant-monitoring` | `ai_monitoring_root_t` |
| `/home/human/.local/state/assistant-monitoring/cmd-monitoring/**` | `assistant_cmd_monitoring_work_t` |
| `/home/human/.local/state/assistant-monitoring/web-monitoring/**` | `assistant_web_monitoring_work_t` |
| `/home/human/.local/state/memory` | `ai_memory_root_t` |
| `/home/human/.local/state/memory/assistant/**` | `assistant_memory_t` |
| `/home/human/.local/state/memory/assistant_cmd_monitoring/**` | `assistant_cmd_monitoring_memory_t` |
| `/home/human/.local/state/memory/assistant_web_monitoring/**` | `assistant_web_monitoring_memory_t` |
| `/home/human/.local/state/memory/system_resources_monitoring/**` | `system_resources_monitoring_memory_t` |
| `/home/human/.local/state/memory/tux/**` | `tux_memory_t` |
| `/home/human/.local/state/tux/**` | `tux_state_t` |

`local.if` currently contains only a short module description; it does not define custom interfaces. It is still kept with the source set because the SELinux development Makefile expects module source components together and future policy may add interfaces.

Local `semanage fcontext` customizations take precedence over file-context rules shipped in policy modules. They are considered newest-first, so write path expressions narrowly and check for existing entries before adding or changing one. For example, the Assistant memory rule is maintained separately from `local.fc`:

`local.fc` mappings are compiled with the module; `semanage fcontext` mappings are persistent local customizations stored separately. Rebuilding the module does not recreate or replace those custom entries. Both mechanisms define expected labels, while `restorecon` applies those labels to filesystem objects. Neither mechanism grants access by itself; `local.te` rules define domain permissions for the resulting types. Do not use `chcon` as a substitute for persistent file-context configuration because its changes can be lost when labels are restored.

```sh
sudo semanage fcontext -a -t assistant_memory_t '/home/human/.local/state/memory/assistant(/.*)?'
sudo restorecon -n -Rv /home/human/.local/state/memory/assistant
```

Review the preview, then apply the relabel only after confirming it is correct. Use `semanage fcontext -m` for an existing expression. This example documents the mechanism; the current host already has its memory mapping and does not need this rule added again.

Inspect rules and labels with:

```sh
semanage fcontext -l -C
matchpathcon /opt-ai/assistant/bin/codex
ls -Z /opt-ai/assistant/bin/codex
restorecon -n -v /opt-ai/assistant/bin/codex
```

`restorecon -n` previews changes. Review the proposed labels before running `restorecon` without `-n`. Use a path-specific operation where practical; avoid broad relabels during routine development.

## Policy development and deployment

Edit the root-managed source in `/etc/selinux/local-policy/source/`. Build in a separate, root-only candidate directory, keeping the `.te`, `.if`, and `.fc` files together so the policy development Makefile can resolve local interfaces and file contexts. The installed system provides the policy development Makefile at `/usr/share/selinux/devel/Makefile`. For example, after choosing a new candidate directory name, copy the three source files there and build the package:

```sh
install -d -o root -g root -m 0700 /etc/selinux/local-policy/build/candidate-20261023
install -o root -g root -m 0600 /etc/selinux/local-policy/source/local.te /etc/selinux/local-policy/build/candidate-20261023/local.te
install -o root -g root -m 0600 /etc/selinux/local-policy/source/local.if /etc/selinux/local-policy/build/candidate-20261023/local.if
install -o root -g root -m 0600 /etc/selinux/local-policy/source/local.fc /etc/selinux/local-policy/build/candidate-20261023/local.fc
make -C /etc/selinux/local-policy/build/candidate-20261023 -f /usr/share/selinux/devel/Makefile local.pp
```

Use a new candidate directory for each build so a previous package and its intermediates remain available for review or recovery. The output package is `local.pp` in that candidate directory.

Use this order for a policy change:

1. Inspect the relevant source and current installed module. Preserve existing unrelated rules and retain a copy of the last known-good source and package.
2. Make the smallest policy change that addresses the observed access requirement. Do not turn an AVC record into a broad `allow` rule without understanding the operation and object involved.
3. Compile a candidate module in `/etc/selinux/local-policy/build/`. Review build output and confirm that the intended source files were used.
4. Install the candidate at the existing module priority (`400`) with `semodule`. Installing or replacing a module normally updates the loaded policy without a reboot. It does not automatically relabel files or move already-running processes into a newly configured domain.
5. If file-context rules changed, inspect the expected labels with `matchpathcon` and preview relabels with `restorecon -n` before applying the narrow, reviewed relabel.
6. Restart only the affected service when needed to verify a process transition or make a running process pick up the updated execution context.
7. Check process contexts, labels, audit records, service behavior, and the resulting access boundary. Keep the system permissive unless a separate change explicitly authorizes enforcing mode.

An example module installation command, after producing and reviewing a candidate package, is:

```sh
semodule -X 400 -i /etc/selinux/local-policy/build/candidate-20261023/local.pp
```

This changes installed policy. It is not a substitute for checking the package, backing up the previous known-good module, or validating the effects. Do not install a package built from an incomplete copy of `local.te`; doing so could remove existing compatibility rules.

## Auditing and validation

Use SELinux tools to distinguish Unix permission failures from SELinux policy decisions:

```sh
getenforce
sestatus
semanage login -l
semodule -lfull | grep -E '(^|[[:space:]])local([[:space:]]|$)'
ps -eZ
ausearch -m AVC,USER_AVC -ts recent
ausearch -m AVC,USER_AVC -ts boot | audit2why | tee /tmp/audit2why.log
semanage fcontext -l -C
matchpathcon -V /path/to/check
ls -Z /path/to/check
```

In permissive mode, an AVC record means SELinux would have denied the operation under enforcement, but the operation was allowed to proceed. The absence of an AVC is not proof that a required boundary is correct: confirm the test reached the expected process domain, object label, and operation. Also inspect Unix ownership, mode bits, ACLs, service identity, and application behavior. Do not treat `sudo -u <account>` as proof that a process entered that account's SELinux domain; inspect its context.

When investigating an AVC, record the source domain, target type, object class, requested permission, executable, and the action that triggered it. Decide whether the access is required and whether a narrower existing interface or type is appropriate. Avoid blindly applying output from `audit2allow`; it can produce rules broader than the intended application behavior.

## Enforcement and recovery

The current host is permissive. This is a development state, not a claim that the intended SELinux boundaries are enforced. Before a future move to enforcing mode, the application domains, file labels, transitions, and protected-path denials must be validated with representative operations and a tested recovery path. Enforcement is not part of this documentation change.

For a failed module update, use the saved known-good package at the same priority to restore the previous module, then verify `semodule -lfull`, process contexts, labels, and audit logs. Keep `semanage fcontext` changes tracked separately from module packages: restoring a `.pp` package alone does not roll back those custom mappings. If a path mapping itself must be reverted, inspect the exact entry, remove only that entry with `semanage fcontext`, and preview the resulting labels before applying `restorecon`. Do not remove the `local` module wholesale as a routine rollback; it contains unrelated local policy rules.

No reboot is normally needed to install a local policy module. Do not change boot parameters, disable SELinux, or reboot as a workaround for a policy build or labeling problem.

## Related pages

- [[Isolation Architecture]] — application domains, protected paths, and current isolation limits.
- [[Security Model]] — security goals and trust boundaries.
- [[Unix accounts]] — Unix users, groups, and sudo privileges.
- [[Filesystem layout]] — code, state, memory, and monitoring paths.
- [[System services]] — service identities and domain transitions.
- [[Roadmap]] — documentation and future implementation work.
