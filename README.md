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

## Publishing model

Yes — you can absolutely keep the **publishable skill in a subfolder** of the Git repository.

Recommended pattern:
- Keep human-facing repo content at the repo root (`README.md`, screenshots, release notes, automation).
- Keep the actual skill in a dedicated subfolder such as `skills/group-policy-best-practices/`.
- When distributing manually, zip **that skill folder** so the archive root contains `SKILL.md`.
- When sharing from GitHub, point users to the skill subfolder or attach a zipped release artifact.

## Manual install

- For Claude Code, copy the skill folder to `~/.claude/skills/group-policy-best-practices/`.
- For Codex CLI, copy the skill folder to `~/.codex/skills/group-policy-best-practices/`.
- If distributing a ZIP, use the packaged skill contents so the archive root starts with `SKILL.md`.

## SkillsMP indexing checklist

SkillsMP states that it auto-indexes skills from GitHub rather than using a normal direct upload flow.

To maximize detection for this project:

- keep the publishable skill in `skills/group-policy-best-practices/`
- keep `skills/group-policy-best-practices/SKILL.md` valid and descriptive
- keep `references/` one level deep and directly linked from `SKILL.md`
- keep the repository public when you are ready to publish
- add the GitHub topic `claude-skills` or `claude-code-skill`
- keep the repo README clear enough for a human reviewer to understand the skill quickly
- wait for the next SkillsMP sync after publishing; their FAQ says sync runs daily
- validate discovery by searching SkillsMP for the skill name and related terms such as Group Policy, GPO, and Active Directory

## Manual publish actions still required

These parts cannot be completed from local files alone:

- initialize or connect the repository to GitHub
- make the repository public
- add GitHub topic metadata (`claude-skills` or `claude-code-skill`)
- choose and add a `LICENSE`

## Content model

- Keep the published skill self-contained.
- Store the practical guidance in `SKILL.md` plus local files under `references/`.
- Prefer one-level, domain-oriented reference files that are linked directly from `SKILL.md`.
- Prefer embedded summaries over external website references inside the published skill package.
- Use repo-root documentation for maintainer notes and packaging context, not for end-user skill behavior.

## Important note

Do **not** place a `README.md` inside the skill folder itself unless you deliberately want extra non-skill content there. The skill guidance in the local PDF recommends keeping the skill folder focused on `SKILL.md` plus supporting `references/`, `scripts/`, and `assets/` only.

## Source basis

- Published skill content lives in `skills/group-policy-best-practices/`.
- Domain guidance for the published package is distilled into the local reference files under `skills/group-policy-best-practices/references/`.
- `dist/group-policy-best-practices.zip` is the manual-distribution artifact whose archive root starts with `SKILL.md`.
