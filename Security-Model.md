# Security Model

## Overview

SebuntAI is designed to give autonomous AI applications broad operational capabilities without granting them unrestricted authority over the environment in which they operate.

The central principle is:

**An AI application must not control the security mechanisms that govern its own behavior.**

SebuntAI enforces security boundaries through the operating system rather than relying exclusively on application-level restrictions, prompts, or voluntary compliance.

The security model is built around four principles:

- **Least privilege:** Each application receives only the permissions required for its responsibilities.
- **Separation of duties:** System administration, autonomous execution, monitoring, and reporting are assigned to distinct identities.
- **Defense in depth:** Multiple independent security mechanisms protect critical resources.
- **Independent oversight:** Applications responsible for monitoring an agent operate outside that agent's authority.

## Threat Model

### Assumptions

SebuntAI treats autonomous AI applications as potentially unpredictable, even when they are operating with legitimate objectives.

An agent may misunderstand instructions, execute an unintended command, interact with malicious external content, or make decisions that compromise the system.

The security architecture therefore does not assume that an AI application will always behave as intended.

### Threats

The security model addresses several categories of risk:

| Threat | Description |
|---|---|
| Unintended operations | An agent executes commands or modifies resources beyond the intended scope of a task. |
| Prompt injection | Untrusted content attempts to redirect an agent's behavior or override its instructions. |
| Privilege escalation | An application attempts to acquire permissions beyond its assigned authority. |
| Security tampering | An application attempts to modify access-control policies, service definitions, or other security configuration. |
| Monitoring interference | An application attempts to disable monitoring, alter collected records, or interfere with independent observers. |
| Unauthorized access | An application reads, modifies, or deletes resources belonging to another application or the operating system. |
| Network misuse | An application communicates with unauthorized endpoints or transfers protected information outside permitted boundaries. |
| Resource exhaustion | An application consumes excessive CPU, memory, disk space, or other system resources. |

The objective is not to eliminate every possible failure. It is to limit the authority available to an application and reduce the consequences of unexpected or malicious behavior.

## Trust Boundaries

SebuntAI separates responsibilities across several operating-system identities and components.

### Human operator

The human operator is responsible for administering the environment, defining security policies, managing application deployments, and approving changes to protected infrastructure.

The operator occupies a privileged position in the security model.

### Primary AI agent

The `assistant` application is the primary autonomous agent.

It is deliberately given considerable freedom to investigate problems, execute commands, and determine how to accomplish high-level objectives.

However, this operational freedom must not extend to changing its own security restrictions, modifying protected application code, or interfering with independent monitoring.

The primary agent is therefore treated as an untrusted execution component, even when performing authorized tasks.

### Monitoring applications

The primary agent is observed by two independent AI applications:

- `assistant_cmd_monitoring` — analyzes commands executed by the primary agent.
- `assistant_web_monitoring` — analyzes the primary agent's network activity.

A separate `system_resources_monitoring` application observes system resource usage and health.

These applications operate under distinct identities and security boundaries. The primary agent must not be able to modify their implementations, configuration, or protected records.

Monitoring applications are also subject to restrictions. Their responsibility for observing activity does not grant them unrestricted authority over the operating system or other applications.

### Reporting

The `reports` application consolidates monitoring findings and makes them available for review.

Reporting must not provide the primary agent with a means of altering protected monitoring evidence.

### Interactive assistant

`tux` is a separate, terminal-native AI assistant intended primarily for interactive, user-directed tasks.

Its permissions are determined independently of the primary autonomous agent. Interaction with a human operator does not automatically make its execution trustworthy or privileged.

## Protected Assets

SebuntAI distinguishes between resources that AI applications may operate on and resources that define or enforce their authority.

The latter require protection from unauthorized modification.

| Asset | Security objective |
|---|---|
| SELinux policies and configuration | Prevent applications from changing mandatory access-control rules or disabling enforcement. |
| Unix identities and permissions | Prevent unauthorized changes to accounts, groups, ownership, and privileges. |
| Systemd service definitions | Prevent applications from altering their execution context or disabling protected services. |
| Application code and runtimes | Prevent applications from modifying their own protected implementations or those of other components. |
| Monitoring infrastructure | Prevent interference with independent monitoring applications and their operation. |
| Monitoring records | Preserve the integrity of collected events, findings, and audit evidence. |
| Network configuration | Prevent unauthorized changes to proxy restrictions, routing, and permitted destinations. |
| Credentials and secrets | Prevent unauthorized disclosure or modification of authentication material. |
| Application data | Restrict access according to each application's responsibilities. |
| System resources | Limit the impact of excessive resource consumption. |

Protected resources are distributed across the operating system. SebuntAI does not depend on a single centralized security configuration or control plane.

## Security Enforcement

SebuntAI uses operating-system mechanisms to enforce boundaries independently of application behavior.

### Unix permissions

Dedicated Unix users and groups establish ownership and basic filesystem access restrictions.

Protected files are owned by identities other than the applications they constrain.

For example, the primary agent may be allowed to execute its application code without being permitted to modify that code.

### SELinux

SELinux provides mandatory access control based on process domains, resource labels, and system-managed policies.

It allows SebuntAI to restrict operations independently of conventional Unix permissions.

The intended model places AI applications in confined domains that cannot modify protected security configuration or transition into unrestricted execution contexts.

SELinux restrictions become enforceable only when the relevant policies are correctly configured and SELinux is operating in enforcing mode.

### System services

Systemd manages application execution, service identities, dependencies, and selected runtime restrictions.

Protected service definitions are maintained outside the authority of the applications they launch.

### Network restrictions

Outbound network access is constrained through system-managed network and proxy configuration.

Permitted destinations and request handling are defined externally to the applications using the network.

These restrictions must also prevent applications from bypassing the intended network path.

### Independent monitoring

Monitoring provides visibility into application behavior and supports the detection and investigation of unexpected activity.

Monitoring complements preventive security controls but does not replace them.

A monitoring application may detect a dangerous operation only after it has occurred. Therefore, critical security boundaries must be enforced independently of monitoring.

Detailed implementation is documented in [[Isolation Architecture]] and the corresponding infrastructure pages.

## Security Responsibilities

SebuntAI distinguishes between operational authority and security authority.

**Operational authority** allows an application to perform useful work within its assigned environment.

**Security authority** allows an administrator to define or change the boundaries governing that work.

The primary agent may possess broad operational authority without receiving corresponding security authority.

This distinction is essential to SebuntAI's design.

A capable autonomous agent should be able to solve unfamiliar problems without also being able to remove the restrictions intended to contain its mistakes.

## Failure Scenarios

The security model must account for failures of individual components.

### Primary agent compromise

If the primary agent is compromised or redirected through malicious instructions, its actions should remain limited by externally enforced access controls.

It must not be able to modify security policies, protected service definitions, or independent monitoring infrastructure.

### Monitoring application compromise

Compromising one monitoring application must not automatically grant access to the primary agent, other monitors, or protected system configuration.

Monitoring identities should receive only the permissions necessary to collect and analyze their assigned information.

### Misconfigured security policy

Incorrect permissions or SELinux policies may either block legitimate operations or unintentionally expose protected resources.

Security changes must therefore be tested and verified against the intended access boundaries.

### Resource exhaustion

A malfunctioning or compromised application may consume excessive system resources without violating filesystem permissions.

Resource controls and independent monitoring should help limit the impact and identify abnormal behavior.

### Privileged execution

An application with unrestricted root privileges or access to an unconfined SELinux domain may bypass intended protections.

Privileged operations must therefore be explicitly constrained, and the effective security context must be verified rather than inferred from Unix account names alone.

## Security Validation

Security guarantees must be established through testing, not merely through documented intentions.

Validation should confirm that:

- Applications can perform their authorized operations.
- Applications cannot modify protected security configuration.
- The primary agent cannot alter monitoring code, configuration, or protected records.
- Monitoring applications cannot exceed their assigned responsibilities.
- Network restrictions cannot be bypassed through alternative connection paths.
- SELinux domains and file labels match the intended policy.
- Privileged execution does not provide an escape from mandatory access controls.
- Security controls remain effective after service restarts and system reboots.

During development, SELinux may operate in permissive mode to collect policy violations without blocking operations.

**Permissive mode is a testing state, not an enforced security boundary.**

The intended protections must be verified in enforcing mode before they can be considered operational.

## Scope and Limitations

SebuntAI's security model reduces the authority available to autonomous applications. It does not guarantee that agents will make correct decisions or that every malicious operation will be prevented.

The model depends on the integrity of the Linux kernel, the correctness of security policies, and the protection of privileged administrative access.

A compromised kernel, unrestricted privileged execution context, or incorrectly configured security boundary may invalidate the intended isolation guarantees.

Independent monitoring improves visibility and accountability but cannot guarantee complete detection of malicious behavior.

SebuntAI therefore treats security as an ongoing process of configuration, testing, observation, and refinement.

## Related Documentation

- [[Isolation Architecture]] — application boundaries and isolation mechanisms.
- [[SELinux]] — mandatory access-control configuration and policy management.
- [[Unix accounts]] — identities, groups, ownership, and privileges.
- [[Filesystem layout]] — protected directories and application storage.
- [[System services]] — service execution and systemd configuration.
- [[Network and proxy]] — network access restrictions and traffic inspection.
- [[Monitoring and reports]] — independent monitoring and reporting infrastructure.

