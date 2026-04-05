# GPMC and Central Store

## Contents

- [GPMC operating practices](#gpmc-operating-practices)
- [Central Store lifecycle](#central-store-lifecycle)
- [ADMX and editing hygiene](#admx-and-editing-hygiene)
- [Backup and rollback](#backup-and-rollback)
- [Answer checklist](#answer-checklist)

## GPMC operating practices

- Use GPMC as the primary console for linking, ordering, backup, restore, results, and modeling.
- Use Group Policy Results and Group Policy Modeling before editing live design based on guesswork.
- Remember that Group Policy Modeling is a simulation of domain policy and does not include local GPOs, so compare it with actual Results when validating production behavior.
- Back up important GPOs before meaningful changes.
- Keep link order, disabled links, and inheritance settings readable.

## Central Store lifecycle

- Maintain a single production Central Store in SYSVOL.
- The production path is the domain `PolicyDefinitions` folder under SYSVOL.
- Build staged versioned `PolicyDefinitions` folders before replacing the live set.
- Merge required operating system and application ADMX and ADML files into the staged folder.
- Keep language folders aligned with the ADMX set you publish.
- Use a rename or swap process so rollback is easy if the new templates cause issues.
- Copy updated ADMX and ADML files into SYSVOL deliberately; the Central Store does not update itself from admin workstations.

## ADMX and editing hygiene

- Use current management workstations for policy editing.
- Prefer Windows 10 or later management workstations for Group Policy administration.
- Avoid template drift between the editing workstation and the Central Store.
- Do not treat the Central Store as something that updates itself.
- Validate template changes before broad editing sessions.

## Backup and rollback

- Know whether rollback will be by unlinking, disabling the link, restoring a GPO backup, or reverting the Central Store template set.
- Keep rollback steps documented before a wide policy or template update.

## Answer checklist

When answering from this file, include:

- which GPMC workflow to use
- whether ordinary GPMC backup is sufficient
- how to validate the resulting GPO or template state
- how to roll back safely if editing or template changes introduce problems
