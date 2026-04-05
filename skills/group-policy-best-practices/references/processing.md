# Processing

## Contents

- [Processing order and precedence](#processing-order-and-precedence)
- [Scope and targeting](#scope-and-targeting)
- [Security filtering](#security-filtering)
- [WMI filtering](#wmi-filtering)
- [Loopback processing](#loopback-processing)
- [Refresh and replication awareness](#refresh-and-replication-awareness)
- [Troubleshooting flow](#troubleshooting-flow)
- [Answer checklist](#answer-checklist)

## Processing order and precedence

- Default processing order is Local, Site, Domain, then OU.
- In nested OUs, parent OUs apply before child OUs, so the closest OU usually wins if settings conflict.
- At the same container, link order determines precedence.
- Use `Enforced` and block inheritance sparingly because they make troubleshooting harder.

## Scope and targeting

- Start by confirming whether the setting is user-side or computer-side.
- Confirm the object lives in the OU path you think it does.
- Link the GPO where the target object actually resides, not where it seems conceptually related.
- Disable the unused user or computer half of a GPO when only one side is needed, except when loopback requires User Configuration in a computer-scoped design.

## Security filtering

- Security filtering requires both `Read` and `Apply Group Policy`.
- Prefer positive inclusion groups over layered exclusions.
- Keep targeting readable so support teams can explain why a GPO applied or did not apply.

## WMI filtering

- Use WMI filters only when OU design and security filtering cannot express the target cleanly.
- Remember that each GPO can have one WMI filter, while a single WMI filter can be reused by multiple GPOs.
- WMI filters are evaluated on the destination computer during policy processing.
- Keep queries narrow and fast.
- Evaluate performance impact before making WMI filters part of the normal design.
- When troubleshooting slow logon or startup, inspect WMI filters early.

## Loopback processing

- Use loopback merge when users need their normal user policy plus computer-specific overrides.
- Use loopback replace for tightly controlled shared devices such as kiosks, labs, training rooms, and session hosts.
- Do not disable the user half of a GPO that is meant to deliver loopback-driven user settings from the computer side.
- Document the reason for loopback clearly because it changes how user policy is expected to behave.

## Refresh and replication awareness

- Computer policy applies at startup and user policy applies at logon.
- Background refresh normally occurs about every 90 minutes with a random offset of up to 30 minutes on clients, and computer policy refreshes every 5 minutes on domain controllers.
- Not every extension processes in background refresh; Folder Redirection is logon-driven and Software Installation is processed at startup or logon.
- Confirm that the GPO replicated in both Active Directory and SYSVOL before assuming the client is wrong.
- Do not shorten refresh intervals without a proven need.

## Troubleshooting flow

1. Confirm the object is in the expected OU.
2. Confirm the GPO link, link order, and whether the correct half of the GPO is enabled.
3. Check security filtering and WMI filter results.
4. Check inheritance, `Enforced`, and loopback behavior.
5. Confirm replication and then validate on the client with Group Policy Results, event logs, and gpresult.

## Answer checklist

When answering from this file, include:

- the expected link location
- whether filtering or loopback is required
- how to validate scope and precedence
- how to back out the change if targeting is wrong
