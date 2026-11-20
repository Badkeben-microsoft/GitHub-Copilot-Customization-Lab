# Lab 2: Skills

**20 minutes: 15 minutes to build and test, then 5 minutes to share.**

**Goal:** Teach Copilot a small workflow you can reuse.

Our example turns fictional change notes into release notes. **You only need one file: `SKILL.md`.** No templates, scripts, or extra tools are required.

**You can also build your own Skill instead**, such as a meeting summary, issue brief, or handover checklist.

## 1. Understand Skills (2 minutes)

A Skill teaches Copilot **how to do a repeatable task**. Its `SKILL.md` file describes when to use it and which steps to follow.

Unlike project-wide instructions, a Skill is loaded when needed. You can select it with a slash command or let Copilot choose it for a matching request.

## 2. Create the folder structure (2 minutes)

Keep `copilot-labs` open in VS Code. Inside the existing `.github` folder, create `skills`, then `release-notes`, then `SKILL.md`. Keep your instruction file from Lab 1:

```text
copilot-labs
`-- .github
    |-- copilot-instructions.md
    `-- skills
        `-- release-notes
            `-- SKILL.md
```

Each Skill has its own folder. The main file must be named **`SKILL.md`**.

## 3. Write the Skill (4 minutes)

### File: `.github\skills\release-notes\SKILL.md`

Copy this content:

```markdown
---
name: release-notes
description: Turn supplied change notes into a short release summary. Use when asked to write release notes, a changelog, or a version summary.
---

# Release notes

1. Read the change notes supplied by the user. If none are supplied, ask for them and stop.
2. Use these three headings in order: Added, Fixed, Breaking changes.
3. Put each change under the matching heading as one short bullet.
4. Write "None reported" under any heading with no matching changes.
5. Use only the supplied facts. Do not invent dates, version numbers, or changes.
6. Return the release notes in chat. Do not edit files, run commands, or contact external services.
```

The `name` must match the folder name: `release-notes`. The `description` tells Copilot **what the Skill does and when to use it**. Keep the opening and closing `---` lines.

Save the file. **Your Skill is ready to test.**

## 4. Test your Skill (3 minutes)

Start a new chat in `copilot-labs` and select the built-in **Agent**.

Type `/`, select **release-notes** from the menu, and add this mock input:

```text
/release-notes

- Added a search box to the team directory.
- Fixed duplicate names in the exported contact list.
- Removed CSV export. Users must use Excel export instead.
```

Check the result:

- It uses `Added`, `Fixed`, and `Breaking changes` as headings.
- Search is under `Added`; duplicate names are under `Fixed`.
- The removed CSV export and required switch to Excel appear under `Breaking changes`.

The instructions from Lab 1 still apply. If you kept the greeting rule, your name may appear before the release notes. That is normal.

Where available, check the chat's tool activity to confirm that Copilot loaded `SKILL.md`.

If the Skill is missing from `/`, save the file, check its path and name, and start a new chat. See the [overview](README.md#if-something-does-not-appear) if needed. Do not paste the Skill into chat to test discovery.

You can also try this in a new chat, without a slash command:

```text
Write release notes from these changes:
- Added a search box to the team directory.
- Fixed duplicate names in the exported contact list.
```

Copilot may select your Skill automatically because the request matches its description. Check for `None reported` under `Breaking changes`. **Automatic selection is not guaranteed; the slash command is the simpler way to test it.**

## 5. Make it yours (4 minutes)

**Take your own direction:** add one useful rule, such as "Start each change bullet with a verb," then repeat a test.

If you chose a different workflow, add it beneath the same `.github\skills` folder. This shows only the new Skill; keep your other files:

```text
copilot-labs
`-- .github
    `-- skills
        `-- your-skill-name
            `-- SKILL.md
```

Use your folder name in the `name` field, describe when it should run, and write a few steps. Test with `/your-skill-name` and some fictional input.

## 6. Share (5 minutes)

One person or pair shows their `SKILL.md`, the prompt that triggered it, and the result.

**Done:** you have built and tested a reusable Skill using just one file.

## Bonus: add a template (optional, after the main lab)

A template is useful when you want to keep a longer output format in a separate file. **It is not required for a Skill.**

Add a `references` folder beside `SKILL.md`, then create `template.md`:

```text
copilot-labs
`-- .github
    `-- skills
        `-- release-notes
            |-- SKILL.md
            `-- references
                `-- template.md
```

Keep your other project files. In `.github\skills\release-notes\references\template.md`, paste:

```markdown
# Release summary

## Added
- [New capabilities, or "None reported"]

## Fixed
- [Bug fixes, or "None reported"]

## Breaking changes
- [Changes requiring user action, or "None reported"]
```

Replace Step 2 in `SKILL.md` with:

```markdown
2. Read [the release template](references/template.md) and use its title and headings.
```

The link is relative to `SKILL.md`; keep its forward slash. Save both files, start a new chat, and repeat `/release-notes` with the same mock input. Check that Copilot reads the template and includes its `Release summary` title.

[Next: Custom Agents](03-custom-agents.md) | [Back to overview](README.md)
