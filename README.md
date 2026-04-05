# Group Policy Skill Repo

This repository packages a publishable Group Policy skill with the published content kept self-contained inside the skill folder.

## What this skill covers

The publishable skill focuses on practical, production-safe guidance for:

- Active Directory OU and GPO design
- Group Policy processing, inheritance, loopback, security filtering, and WMI filters
- GPMC, AGPM, Central Store, and ADMX administration
- Folder Redirection, roaming profiles, and primary computers
- Group Policy Preferences risk areas such as `cpassword`
- software deployment strategy, including when **not** to rely on legacy GPO software installation
- WSUS, VDI, browser policy, AppLocker, BitLocker recovery, and security baselines

## Layout

```text
GroupPolicySkill/
├─ README.md
└─ skills/
   └─ group-policy-best-practices/
      ├─ SKILL.md
      └─ references/
         ├─ design.md
         ├─ processing.md
         ├─ user-state.md
         ├─ gpmc.md
         ├─ agpm.md
         └─ operations.md
```

## Using this repository

- The publishable skill lives in `skills/group-policy-best-practices/`.
- For manual distribution, package the contents of that folder so the archive root starts with `SKILL.md`.

## Manual install

- For Claude Code, copy the skill folder to `~/.claude/skills/group-policy-best-practices/`.
- For Codex CLI, copy the skill folder to `~/.codex/skills/group-policy-best-practices/`.
- If distributing a ZIP, use the packaged skill contents so the archive root starts with `SKILL.md`.
