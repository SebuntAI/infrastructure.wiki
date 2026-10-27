# Roadmap

This roadmap tracks the development of SebuntAI's documentation.

For now, the focus is on establishing a clear and consistent GitHub Wiki covering the project's architecture, security model, infrastructure, and operating procedures.

Implementation milestones for the operating environment and individual applications will be added separately.

## Wiki documentation

### Foundation

- [x] Create the GitHub Wiki. — 2026-10-22
- [x] Write `Overview.md` introducing SebuntAI's purpose and architecture. — 2026-10-22
- [x] Create `_Sidebar.md` for navigation. — 2026-10-22
- [x] Document the application architecture and link source repositories. — 2026-10-22
- [x] Establish the initial documentation structure. — 2026-10-22

### Architecture

- [x] **[[Security Model]]** — 2026-10-22
  - Define the threat model and trust boundaries.
  - Identify protected assets and security responsibilities.
  - Document least privilege, separation of duties, and defense in depth.
  - Describe security assumptions and failure scenarios.

- [x] **[[Isolation Architecture]]** — 2026-10-22
  - Describe application identities and isolation boundaries.
  - Explain filesystem and process isolation.
  - Document SELinux domain separation.
  - Describe permitted communication between applications.
  - Explain how monitoring applications remain independent of the primary agent.

### Infrastructure

- [x] **[[SELinux]]** — 2026-10-23
  - Document policy organization, domains, and file contexts.
  - Explain policy development and deployment.
  - Describe auditing, testing, and enforcement.
  - Document recovery procedures.

- [x] **[[Network and proxy]]** — 2026-10-23
  - Describe network architecture and outbound access restrictions.
  - Document proxy configuration and HTTPS inspection.
  - Explain endpoint allowlisting and traffic monitoring.

- [x] **[[PostgreSQL]]** — 2026-10-23
  - Document database architecture and application roles.
  - Describe authentication and access permissions.
  - Explain database provisioning and maintenance.

- [x] **[[System services]]** — 2026-10-25
  - Document systemd service organization.
  - Describe application execution identities and dependencies.
  - Explain service management and restart policies.

- [ ] **[[Monitoring and reports]]**
  - Document command monitoring.
  - Document web traffic monitoring.
  - Document system resource monitoring.
  - Explain event collection, storage, and reporting.

- [ ] **[[Filesystem layout]]**
  - Document system and application directories.
  - Describe ownership and permission conventions.
  - Explain runtime data, memory storage, and logging locations.

- [ ] **[[Unix accounts]]**
  - List application and administrative identities.
  - Document user and group responsibilities.
  - Describe privilege separation and sudo configuration.

## Documentation standards

- [ ] Establish consistent terminology across wiki pages.
- [ ] Add configuration examples and relevant shell commands.
- [ ] Cross-link related architecture and infrastructure pages.
- [ ] Distinguish implemented functionality from planned functionality.
- [ ] Review documentation against the actual system configuration.
- [ ] Add troubleshooting and recovery instructions where appropriate.

## Backlog

Once the initial documentation is established, the roadmap may be expanded to cover:

- Operating-system hardening and SELinux enforcement.
- Protect `/etc/nftables.d/**` with a dedicated SELinux file type; restrict AI-agent access and grant the rule-loading system process only the required access. Validate the effective policy while SELinux remains permissive.
- Application deployment and lifecycle management.
- Independent monitoring and reporting capabilities.
- Egress rules that prevent Assistant traffic, including commands run as root through `sudo`, from bypassing the proxy while retaining the intentional `NOPASSWD: ALL` permission.
- Reports workflow: the TUI runs as `human`; generating a report dispatches the request to the matching existing monitoring agent, which reads its data using its own PostgreSQL role and returns the result. Define a narrowly authorized dispatch mechanism and read-only database access for report queries; do not create a separate reports identity.
- Infrastructure automation and reproducible provisioning.
- Building and distributing SebuntAI as a dedicated operating environment.
- Revise wiki pages — Isolation-Architecture.md, SELinux.md, Network-And-Policy.md, PostgreSQL.md.


