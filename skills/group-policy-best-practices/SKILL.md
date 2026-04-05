---
name: group-policy-best-practices
description: "Production-safe Group Policy guidance for GPO/OU design, filtering, loopback, GPMC, AGPM, Folder Redirection, cpassword risk, software deployment, and security baselines. Use when designing, implementing, migrating, or troubleshooting Group Policy."
---

# Group Policy Best Practices Skill

Use this skill to answer Group Policy questions with practical, production-safe guidance grounded in the local reference set and Microsoft-validated behavior.

## Operating approach

1. Clarify the user's environment first: domain scope, client or server versions, target users or computers, and whether the change is design, implementation, or troubleshooting.
2. Use this file as the table of contents and load only the one or two reference files that match the task.
3. Prefer domain-level reference files over many tiny files so context stays focused and discoverable.
4. Prefer the least-risk option that preserves clarity, performance, and rollback.
5. For implementation advice, always include:
   - where the GPO should be linked
   - whether filtering or loopback is needed
   - how to validate the result
   - how to back out the change safely
6. When troubleshooting, validate scope, precedence, replication, and client-side extension behavior before recommending design changes.

## Core principles

- Design OUs and GPOs together.
- Prefer clear naming, shallow OU structures, and consistent conventions.
- Link mainly to OUs; use domain links only for genuine domain-wide standards and site links only when topology truly requires them.
- Prefer security groups, pilot OUs, or loopback-aware design over layered exceptions.
- Avoid routine `Enforced` and avoid editing the default domain policies except where genuinely necessary.
- Keep GPOs comprehensible: control high-cost extensions, disable unused user or computer halves, and separate baselines from exceptions.
- Use pilots, backups, and AGPM or equivalent change control before production rollout.

## Non-negotiable heuristics

- Assume Local → Site → Domain → OU processing order unless evidence proves otherwise.
- Treat security filtering and WMI filters as targeting tools, not substitutes for poor OU design.
- Use loopback only for shared-device or tightly controlled scenarios, and state whether merge or replace is intended.
- Prefer modern software deployment platforms such as Intune or another current deployment system over legacy Group Policy Software Installation except for narrow legacy cases.
- Never recommend Group Policy Preferences password storage; any `cpassword` usage should be treated as a security finding to remove.
- Treat AGPM as lifecycle-constrained and make the April 14, 2026 end-of-support date explicit when it affects the recommendation.
- Treat Folder Redirection, roaming profiles, software deployment, printer preferences, and Central Store changes as high-impact work that needs phased rollout or rollback planning.
- Confirm both Active Directory and SYSVOL replication when results look inconsistent.

## Reference loading

- `references/design.md` — OU structure, GPO design, delegation, baseline-versus-exception patterns, default policy guidance, and rollout order.
- `references/processing.md` — precedence, targeting, security filtering, WMI filters, loopback, refresh, replication, and troubleshooting flow.
- `references/user-state.md` — Folder Redirection, roaming profiles, primary computers, preferences, scripts, software deployment, and user-experience controls.
- `references/gpmc.md` — GPMC operations, Central Store lifecycle, ADMX hygiene, and rollback.
- `references/agpm.md` — AGPM support lifecycle, fit, roles, workflow, and transition planning.
- `references/operations.md` — WSUS, VDI/shared devices, security baselines, AppLocker, BitLocker recovery, and slow-policy investigations.

## Delivery standard

Every implementation answer should state:

- where the GPO should be linked
- whether security filtering or loopback is needed
- how to validate the result
- how to back out the change safely
