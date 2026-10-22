# SebuntAI

**SebuntAI is an Ubuntu-based operating environment designed to give AI applications broad operational capabilities while enforcing security boundaries at the operating-system level.**

AI agents are becoming increasingly capable of operating computers autonomously. They can execute commands, modify files, install software, access networks, administer services, and coordinate complex workflows.

These capabilities open up possibilities that conventional software architectures cannot easily accommodate. However, they also introduce a fundamental security challenge:

**How do we give AI applications the freedom to operate without giving them unrestricted authority over the environment itself?**

SebuntAI addresses this challenge through OS-level isolation, separation of duties, least-privilege access control, and independent monitoring.

The underlying philosophy is straightforward: **give AI applications the freedom to do useful work, but keep the mechanisms that govern their authority outside their control.**

## Why OS-level security?

An application subject to security restrictions should not be responsible for defining and enforcing those restrictions.

When an AI application controls its own permission checks, sandbox configuration, or tool restrictions, the security boundary depends on the behavior of the very application it is intended to constrain. Bugs, unexpected behavior, or compromised components may undermine those protections.

SebuntAI separates these responsibilities by placing security controls outside the applications they govern.

Security configuration is distributed across multiple operating-system layers, including kernel-level access controls, system-managed policies and services, Unix permissions, and network restrictions.

These mechanisms collectively define and enforce what AI applications are permitted to do. The applications themselves must not have the authority to modify or disable the mechanisms restricting them.

### How are these boundaries enforced?

SebuntAI combines two complementary Linux access-control mechanisms:

- **Unix permissions (Discretionary Access Control):** Filesystem ownership, groups, and permission bits determine which users and processes can read, write, or execute files.
- **SELinux (Mandatory Access Control):** Security policies impose additional restrictions based on process domains and resource labels, independently of conventional Unix permissions.

Consider `/opt-ai/`, the directory containing AI application code and runtimes.

Application files are owned by a privileged system account rather than the Unix accounts running those applications. An AI application may be permitted to read and execute its own code but cannot modify it through ordinary filesystem permissions.

SELinux adds another boundary. Application processes run in dedicated security domains, while protected application files receive appropriate SELinux labels. Policies can permit execution and necessary reads while denying modification, regardless of whether conventional Unix permissions would otherwise allow the operation.

For example, an AI agent running as `assistant` may execute code from `/opt-ai/assistant/`, but attempts to modify that code—or access protected files belonging to another application—can be denied by SELinux.

The same approach protects security policies, systemd service definitions, monitoring infrastructure, and other system-managed resources.

**Unix permissions establish ownership and basic access rules. SELinux independently constrains what processes can do, even when their Unix credentials would otherwise permit an operation.**

Together, these mechanisms help ensure that an AI application cannot redefine its own security boundaries. For agents granted elevated privileges, SELinux confinement must also prevent unauthorized policy changes, disabling enforcement, or transitions into unrestricted domains.

The goal is not to make AI applications inherently trustworthy. It is to create an environment in which their behavior can be constrained, observed, and audited independently of their own implementation.

## Architecture

SebuntAI is built around three principles.

### 1. Security built into the environment

Security is not treated as an optional application feature. It is designed into the operating environment across multiple layers:

- **Kernel level:** Mandatory access control through SELinux, process isolation, and other Linux security mechanisms.
- **System space:** System-managed application code, service definitions, security policies, network restrictions, and monitoring infrastructure.
- **User space:** Dedicated application identities, isolated runtime environments, restricted data access, and application-specific storage.

These layers complement one another. Unix permissions establish conventional ownership and access rules, while SELinux provides an additional mandatory access-control layer that can restrict operations even when ordinary Unix permissions would allow them.

Application code and runtimes are managed separately from application identities. AI applications must not be able to modify their own security policies, protected runtime code, or the monitoring infrastructure responsible for observing them.

Security changes are introduced incrementally, validated against intended access boundaries, and accompanied by recovery procedures.

### 2. Broad capabilities, bounded authority

Much of the potential of autonomous AI emerges when agents are given room to explore, reason, and act.

Traditional enterprise systems, such as ServiceNow workflows, commonly operate through predefined processes, integrations, and permitted actions. They are effective when the problem and its possible solutions can be anticipated and modeled in advance.

Autonomous AI agents offer a different model.

Instead of specifying every step of a workflow, a user can provide a high-level objective and allow the agent to determine how to achieve it. The agent can investigate unfamiliar problems, select tools, adapt its approach, and combine operations in ways that were not explicitly programmed beforehand.

**The less we prescribe the path to a solution, the more opportunities an agent has to discover solutions we did not anticipate.**

SebuntAI aims to preserve this flexibility. The primary AI application is intended to operate broadly across the system, rather than being limited to a narrow collection of predefined workflows.

However, broad operational capability does not require unlimited authority.

An agent may be allowed to administer services, manipulate application data, or execute complex commands while remaining unable to alter the security infrastructure governing those operations.

The objective is to maximize useful autonomy within independently enforced boundaries.

### 3. Independent monitoring

SebuntAI separates the execution of AI tasks from the observation of those tasks.

Supplementary AI applications independently monitor the primary application's activities, including command execution, network requests, and system resource usage.

These monitoring applications operate under separate security identities and access-control policies. The primary application must not be able to modify their code, configuration, or protected monitoring records.

This separation reduces the risk of an application interfering with the mechanisms intended to supervise it.

Monitoring serves several purposes: providing visibility into agent behavior, supporting incident investigation, identifying unexpected activity, and generating operational reports.

Together, isolation and independent monitoring establish an environment in which AI applications can operate with substantial freedom while remaining subject to external oversight.

## Applications

SebuntAI uses a multi-application architecture built around a primary autonomous AI agent, independent monitoring applications, and a centralized reporting system.

The primary agent is deliberately given considerable operational freedom. Rather than restricting it to predefined workflows, SebuntAI allows it to investigate problems, execute commands, interact with services, and determine how to accomplish high-level objectives.

This freedom is balanced by security boundaries enforced externally by the operating system and by monitoring applications operating independently of the primary agent.

### Primary agent

**[assistant](https://github.com/SebuntAI/assistant)** is the central AI application responsible for autonomous system operations.

It is intentionally loosely constrained in its decision-making and choice of actions. It can explore alternative solutions, use available tools, and adapt its approach without requiring every operation to be specified in advance.

However, this flexibility does not extend to controlling its own security boundaries. Access to protected system resources, security policies, and monitoring infrastructure remains governed by Unix permissions, SELinux, and other system-managed controls.

### Independent monitoring

Two dedicated AI applications observe the primary agent's activities:

- **[assistant_cmd_monitoring](https://github.com/SebuntAI/assistant_cmd_monitoring)** — monitors commands executed by the primary agent, analyzes their behavior, identifies suspicious operations, and records findings for auditing and reporting.
- **[assistant_web_monitoring](https://github.com/SebuntAI/assistant_web_monitoring)** — monitors the primary agent's web traffic, analyzes network requests, identifies unusual or potentially dangerous activity, and records relevant events.

These applications operate under separate Unix identities and SELinux domains. Their code, configuration, and monitoring records are intended to remain inaccessible for modification by the primary agent.

Monitoring is therefore independent of the application being monitored.

### System monitoring and reporting

Two additional applications provide visibility into the broader operating environment:

- **[system_resources_monitoring](https://github.com/SebuntAI/system_resources_monitoring)** — tracks CPU, memory, disk, and network resource usage, detects anomalies, and monitors overall system health.
- **[reports](https://github.com/SebuntAI/reports)** — consolidates findings from the monitoring applications and presents information about agent activity, security events, resource consumption, and system health.

Together, these components provide an independent view of both the primary agent's behavior and the condition of the environment in which it operates.

### Terminal assistant

**[tux](https://github.com/SebuntAI/tux)** is a separate terminal-native AI assistant for Linux and Android (Termux).

It provides interactive conversations, shell integration, persistent conversation history, and support for multiple LLM providers.

Unlike the primary agent, Tux is designed primarily for interactive, user-directed assistance rather than autonomous system administration.

### Source code

Each application is maintained in a separate repository under the [SebuntAI GitHub organization](https://github.com/SebuntAI).

Application code and runtimes are managed separately from the identities executing them. This separation helps prevent applications from modifying their own implementations or interfering with other components.

The shared operating environment, access-control policies, and infrastructure are documented in this wiki.


## Documentation

This wiki documents SebuntAI's architecture, security model, infrastructure, and operating procedures.

### Architecture

- [[Security Model]] — security principles, threat model, trust boundaries, and protected assets.
- [[Isolation Architecture]] — application separation, access boundaries, and communication between components.

### Infrastructure

- [[Intro]] — linux distribution used for sebuntai.
- [[SELinux]] — security policies, application domains, file labels, and validation procedures.
- [[Network and proxy]] — network access restrictions, HTTPS inspection, and web activity monitoring.
- [[PostgreSQL]] — application databases, role ownership, and access permissions.
- [[System services]] — systemd services, execution contexts, and service management.
- [[Monitoring and reports]] — command activity, web traffic, system resource monitoring, and reporting.
- [[Filesystem layout]] — application runtimes, memory storage, logs, and monitoring data.
- [[Unix accounts]] — dedicated application identities, groups, and account configuration.

### Development

- [[Roadmap]] — planned improvements, implementation milestones, and current progress.

Application source code is maintained in separate repositories. This wiki focuses on the shared environment supporting those applications.
