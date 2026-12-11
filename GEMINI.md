# GEMINI.md — Agent Skills Repository Guidelines

This repository (`$HOME/projects/skills`) stores Michal Minařík's reusable **Antigravity / Jetski agent skills** (hosted in the `cloud-gtm` GitHub org).

When operating inside this workspace, follow these architectural and operational rules.

---

## 1. Architecture & Encapsulation Rules

1. **One Folder per Skill**: Every skill must be encapsulated in its own top-level directory `<skill-name>/` directly under the repository root (`$HOME/projects/skills/<skill-name>/`).
2. **Standard Skill Layout**:
   ```text
   <skill-name>/
   ├── SKILL.md          # Required: YAML frontmatter (name, description) + concise workflow instructions
   ├── scripts/          # Optional: Executable helper scripts (chmod +x)
   ├── references/       # Optional: Deep-dive documentation read on-demand
   ├── resources/        # Optional: Static assets or templates
   └── examples/         # Optional: Example configurations or code snippets
   ```
3. **Frontmatter, Title & Visual Identity Invariants**:
   - `name` in `SKILL.md` frontmatter **must** match the folder name `<skill-name>` (lowercase, hyphenated).
   - **Visual Icon Metadata**: The frontmatter `metadata.icon` **must** be set to `❤️` so that personal skills are immediately identifiable with the red heart in `/skills`, CLI listings, and IDE surfaces.
   - `description` must clearly specify both **what** the skill does and **when** the agent should use it.
4. **Progressive Disclosure**:
   - Keep `SKILL.md` focused and concise.
   - Offload detailed setup guides, long tables, and reference manuals into `<skill-name>/references/*.md` and link to them from `SKILL.md`.
   - Encapsulate multi-step diagnostics or automation in `<skill-name>/scripts/*`.

---

## 2. Symlink Integration with Antigravity Configuration

Skills in this repository are loaded into Antigravity via symbolic links in `$HOME/.gemini/config/skills/` (portable across CloudTop Linux and gMac macOS).

- **Symlink Target Convention**:
  ```text
  $HOME/.gemini/config/skills/<skill-name>
    -> $HOME/projects/skills/<skill-name>
  ```
- **When Creating or Moving a Skill**:
  1. Create or move the skill folder into `$HOME/projects/skills/<skill-name>`.
  2. Create or update the symlink in `$HOME/.gemini/config/skills/<skill-name>`:
     ```bash
     ln -sfn "$HOME/projects/skills/<skill-name>" \
             "$HOME/.gemini/config/skills/<skill-name>"
     ```
  3. Verify the symlink resolves properly and `SKILL.md` is readable through `~/.gemini/config/skills/<skill-name>/SKILL.md`.
- **Path References Inside Skills**:
  - Always use `~/.gemini/config/skills/<skill-name>/...` or `$HOME/...` rather than hardcoded OS-specific home paths so skills work identically on CloudTop and gMac.

---

## 3. Security & Hygiene (GitHub Remote)

Because this repository is backed by a GitHub remote under the `cloud-gtm` org:
- **Never commit secrets**: Do not include plaintext API keys, passwords, tokens, private keys, or sensitive internal customer data in any `SKILL.md`, script, or reference file.
- **Work-only skills**: Keep personal/family skills out of this work repository.
- **Keep `git secrets` hooks passing**: Ensure all commits pass pre-commit secret scanning.

---

## 4. Current Skills Inventory

- **`my-adk-agent-builder`** (`my-adk-agent-builder/SKILL.md`): End-to-end blueprint and environment conventions for creating, testing, securing, documenting, and deploying ADK agents (`ag-adk-*`) in Michal's CloudTop, gMac, and Google Cloud environment (OpenTofu, WIF, Agent Runtime revisions, `cloud-gtm`).
  - Symlink: `~/.gemini/config/skills/my-adk-agent-builder -> $HOME/projects/skills/my-adk-agent-builder`
- **`my-formatting`** (`my-formatting/SKILL.md`): Unified formatting, layout, and channel mechanics skill for Google Docs, Markdown, Gmail drafts, and Google Chat (4-level indentation, blue headers with pure black text, zero inline backticks, short `-` hyphens, Q&A blocks in Docs, `ad 1)` in emails, and mandatory Gmail HTML draft creation with signatures).
  - Symlink: `~/.gemini/config/skills/my-formatting -> $HOME/projects/skills/my-formatting`
- **`my-voice`** (`my-voice/SKILL.md`): Personal communication, persona, and terminology skill for Michal Minařík (12 Meta-Voice rules, Czech/English x Internal/External matrix, Google Cloud terminology mapping, calm matter-of-fact tone with zero `!` or unsolicited call offers, and 5 Scenario Dials).
  - Symlink: `~/.gemini/config/skills/my-voice -> $HOME/projects/skills/my-voice`
- **`my-secrets`** (`my-secrets/SKILL.md`): Manage secrets, API keys, credentials, and passwords on CloudTop using `pass` (the standard Unix password manager) and GPG.
  - Symlink: `~/.gemini/config/skills/my-secrets -> $HOME/projects/skills/my-secrets`
- **`my-contacts-writer`** (`my-contacts-writer/SKILL.md`): Create, update, inspect (including LinkedIn/websites and notes), and delete Google Contacts using Stubby RPCs to SocialGraphPeopleApiService via the local gchat EUC proxy.
  - Symlink: `~/.gemini/config/skills/my-contacts-writer -> $HOME/projects/skills/my-contacts-writer`
- **`my-slides-creator`** (`my-slides-creator/SKILL.md`): Create self-contained, interactive 16:9 HTML5 executive and technical presentations (Cylances style) with dark/light slide alternation, presenter notes drawer (`N`), fullscreen (`F`), silent MP4 chapter-jump demos, interactive widgets, and strict grounding/formatting checks.
  - Symlink: `~/.gemini/config/skills/my-slides-creator -> $HOME/projects/skills/my-slides-creator`

> **Maintenance Rule**: Whenever you add, rename, or remove a skill in this repository, update the skill tables in both `README.md` and `GEMINI.md`.
