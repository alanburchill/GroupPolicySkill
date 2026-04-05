# AGPM

## Contents

- [Support lifecycle note](#support-lifecycle-note)
- [When AGPM fits](#when-agpm-fits)
- [Roles and responsibilities](#roles-and-responsibilities)
- [Recommended workflow](#recommended-workflow)
- [Rollback and transition planning](#rollback-and-transition-planning)
- [Answer checklist](#answer-checklist)

## Support lifecycle note

- AGPM v4 SP3 extended support ends on **April 14, 2026**.
- Treat AGPM as a lifecycle-constrained tool and check Microsoft support status before recommending new long-term dependency on it.
- Treat new AGPM adoption as hard to justify for long-term design because the product is at the end of its support lifecycle.
- If the organization already uses AGPM, include support-date awareness in planning, documentation, and any migration discussion.

## When AGPM fits

- Use AGPM when approval workflows, offline editing, versioning, comparison, and archive-based rollback matter.
- Use AGPM most confidently in environments that already depend on it and have an established operational model around it.
- For new long-term change-control investments, weigh ordinary GPMC backup plus process discipline or another supported governance platform against AGPM's lifecycle position.
- If you recommend AGPM at all, make the April 14, 2026 end-of-support date explicit in the recommendation rather than treating it as a minor footnote.

## Roles and responsibilities

- Use AGPM roles deliberately: Administrator, Approver, Editor, and Reviewer exist for a reason.
- Separate editing authority from deployment authority when change control matters.
- Restrict deployment to Approvers or equivalent approved roles.
- Treat check-in and check-out discipline as part of the control model, not optional process overhead.

## Recommended workflow

1. Create a new controlled GPO or bring an existing GPO under AGPM control.
2. Check out the GPO so editing is exclusive.
3. Edit the GPO offline.
4. Check in the GPO so others can review or deploy it.
5. Review the changes and approval path.
6. Deploy deliberately to production.

## Rollback and transition planning

- Use AGPM archive rollback when the GPO is AGPM-controlled and the archive is healthy.
- Keep a documented fallback path in case you need to fall back to ordinary GPMC backup and restore.
- Before any future AGPM retirement or migration effort, document GPO ownership, approval boundaries, and rollback expectations.

## Answer checklist

When answering from this file, include:

- whether AGPM is appropriate for the environment
- whether the AGPM support date changes the recommendation
- how to validate the approval, deployment, and rollback workflow
- how to back out safely or prepare for migration if AGPM is no longer desired
