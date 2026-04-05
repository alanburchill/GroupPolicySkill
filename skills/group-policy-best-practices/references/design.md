# Design

## Contents

- [Design goals](#design-goals)
- [OU design best practices](#ou-design-best-practices)
- [GPO design best practices](#gpo-design-best-practices)
- [Baseline, exception, and pilot pattern](#baseline-exception-and-pilot-pattern)
- [Delegation and scope hygiene](#delegation-and-scope-hygiene)
- [Default policy guidance](#default-policy-guidance)
- [What to configure first](#what-to-configure-first)
- [Answer checklist](#answer-checklist)

## Design goals

- Design Active Directory structure and Group Policy together.
- Design OUs first for delegation and administration, then refine them for Group Policy scope and visibility control.
- Reflect administrative boundaries, delegation, and support ownership before convenience.
- Keep designs understandable for operations teams, not just elegant on paper.

## OU design best practices

- Keep OU names short, consistent, and purpose-driven.
- Prefer wider OU structures over deep nesting unless deeper structure is required for delegation or exception handling.
- Keep OU depth manageable; Microsoft recommends staying within about 10 levels for manageability.
- Separate privileged administrator objects from standard user and workstation policy scope.
- Place users and computers into managed OUs instead of relying on the default `Users` and `Computers` containers, because GPOs cannot be applied there.
- Prefer homogeneous OUs that mostly contain either user objects or computer objects so the unused half of a GPO can often be disabled cleanly.
- Do not mirror the org chart unless it also reflects how systems are managed.
- Keep domain controllers in the built-in `Domain Controllers` OU unless you have a deliberate, tested reason to do otherwise.

## GPO design best practices

- Name GPOs so both target and purpose are obvious.
- Split GPOs when scope, lifecycle, or ownership differs.
- Do not create many tiny near-duplicate GPOs just to look modular.
- Keep baseline policy separate from exceptions, pilots, or temporary changes.
- Prefer OU links over site links unless network topology is the real requirement.
- Avoid routine use of `Enforced`; if it becomes common, the design probably needs cleanup.

## Baseline, exception, and pilot pattern

- Create broad baseline GPOs for common requirements.
- Layer smaller exception GPOs only where necessary.
- Use dedicated pilot OUs or security-filtered pilot groups before production rollout.
- Keep emergency rollback simple: unlink, disable the link, or restore the previous GPO state.

## Delegation and scope hygiene

- Delegate OU administration intentionally and minimally.
- Do not delegate the domain container, default containers, or the `Domain Controllers` OU to non-service administrators.
- Prefer group-based targeting over direct per-user exceptions.
- Heavy exclusion logic is usually a smell that the OU or GPO structure is fighting the requirement.
- If a single user or device needs special treatment, consider a test OU or targeted group before bending the link hierarchy.

## Default policy guidance

- Reserve the Default Domain Policy for settings that genuinely belong there, such as domain-wide account policy.
- Do not turn the Default Domain Policy into a catch-all baseline.
- Keep workstation, server, and user-experience settings in dedicated GPOs.
- Treat the domain root carefully because domain-linked settings can have domain-wide impact.

## What to configure first

- Start with domain-wide essentials and security boundaries.
- Then establish workstation and server baselines.
- Then add user-state and user-experience controls.
- Add exceptions only after the default design is stable.

## Answer checklist

When answering from this file, include:

- where the GPO should be linked
- whether the design needs a pilot OU or security filtering
- how to validate the result with GPMC, gpresult, or client testing
- how to roll back if the design introduces conflicts
