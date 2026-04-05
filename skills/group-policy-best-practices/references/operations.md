# Operations

## Contents

- [WSUS policy patterns](#wsus-policy-patterns)
- [VDI and shared-device patterns](#vdi-and-shared-device-patterns)
- [Security baselines and hardening](#security-baselines-and-hardening)
- [Slow policy and common issue investigation](#slow-policy-and-common-issue-investigation)
- [Problem patterns](#problem-patterns)
- [Answer checklist](#answer-checklist)

## WSUS policy patterns

- Windows Update client policies live under the computer-side Windows Update administrative template path.
- Build device rings with security groups and at least a pilot-to-broad progression before broad rollout.
- Separate update source settings from targeting and restart behavior.
- Use pilot rings before production rollout.
- For WSUS client-side targeting, make sure the WSUS target group already exists and that the intranet update service location policy is enabled.
- Keep workstation and server restart policy distinct.
- Remember that Windows Server uses quality-update policy behavior; feature-update targeting guidance applies to Windows client devices, not normal Windows Server servicing.
- Align targeting with maintenance windows, support coverage, and user impact.
- Review deadlines and time-zone behavior before forcing restart outcomes.

## VDI and shared-device patterns

- Separate pooled and personal VDI baselines.
- In non-persistent or pooled VDI, prefer FSLogix profile containers for profile roaming instead of relying on classic roaming profiles alone.
- Use loopback only where the shared-device scenario clearly requires it.
- Minimize profile bloat, background I/O, and recurring preference actions in non-persistent environments.
- Be cautious with Folder Redirection, roaming profiles, and heavy preferences in pooled or ephemeral sessions; some modern app data, such as Teams VDI cache content, does not roam correctly with those classic methods alone.

## Security baselines and hardening

- Start from Microsoft Security Baselines and the Security Compliance Toolkit instead of inventing a custom baseline from scratch.
- Use dedicated hardening GPOs instead of mixing security settings into every general-purpose policy.
- Prefer supported policy controls such as firewall settings, AppLocker or SRP, removable storage controls, wireless policy, browser security settings, and BitLocker recovery policy.
- Audit Group Policy Preferences for any stored `cpassword` values and remove them; encrypted preference passwords are a well-known security exposure, not a safe secret-management feature.
- Roll out AppLocker in audit mode first, make sure the Application Identity service is started automatically, and review events before enforcing rules.
- Avoid obsolete password-management patterns in Group Policy Preferences.
- Treat privileged local-group control and recovery-key escrow as explicit design decisions.
- For AD-joined devices, prefer backing BitLocker recovery information to AD DS and consider requiring the backup to succeed before BitLocker is enabled.

## Slow policy and common issue investigation

- Start with scope and precedence, then inspect performance-heavy extensions.
- Common slow logon or startup suspects include WMI filters, long scripts, printer preferences, software installation, synchronous processing, folder moves, and large WMI repositories.
- Consolidate fragmented GPOs when overlap is hurting performance or troubleshooting clarity.
- If only one side of a GPO is needed, disable the unused half.

## Problem patterns

- Policy not applying: check link location, security filtering, WMI filters, loopback, and replication.
- Policy applies but user experience is poor: inspect scripts, printers, folder moves, and profile size.
- Hardening causes app breakage: separate baseline from exceptions and pilot before broad rollout.
- VDI instability: strip out recurring heavy actions and re-check user-state assumptions.

## Answer checklist

When answering from this file, include:

- where the GPO should be linked
- whether filtering, loopback, or pilot rings are needed
- how to validate the effect on performance or security
- how to back out the change safely
