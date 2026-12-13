# Lab 2: Skills

**20 minutes: 15 minutes to build and test, then 5 minutes to share.**

**Goal:** Teach Copilot a small workflow you can reuse.

Our example adds detailed Python comments that explain the intent of each code line, plus a purpose summary at the end of the file. **The Skill itself needs only one file: `SKILL.md`.** You will then create a small rock-paper-scissors game to try it on and reuse in Lab 3.

**You can also build your own Skill instead**, such as a meeting summary, issue brief, or handover checklist.

## 1. Understand Skills (2 minutes)

A Skill teaches Copilot **how to do a repeatable task**. Its `SKILL.md` file describes when to use it and which steps to follow.

Unlike project-wide instructions, a Skill is loaded when needed. You can select it with a slash command or let Copilot choose it for a matching request.

## 2. Create the folder structure (2 minutes)

Keep `copilot-labs` open in VS Code. Inside the existing `.github` folder, create `skills`, then `detailed-comments`, then `SKILL.md`. Keep your instruction file from Lab 1:

```text
copilot-labs
`-- .github
    |-- copilot-instructions.md
    `-- skills
        `-- detailed-comments
            `-- SKILL.md
```

Each Skill has its own folder. The main file must be named **`SKILL.md`**.

## 3. Write the Skill (4 minutes)

### File: `.github\skills\detailed-comments\SKILL.md`

Copy this content:

```markdown
---
name: detailed-comments
description: Add detailed intent comments to Python programs. Use when asked to create detailed comments, document every line, or explain a Python file through comments.
---

# Detailed Python comments

1. Identify and read the Python file the user selected or attached. If the target is unclear, ask which file to document before editing.
2. Edit that file to explain the intent of every nonblank code line with a detailed Python # comment. Explain why the line is needed, not just what its syntax means.
3. Prefer an inline # comment after the code. Where that would break Python syntax, such as inside a multiline string or after a backslash continuation, put the explanation in # comments immediately before the containing statement and identify the relevant lines. Never insert comments into string contents.
4. Preserve all executable code, indentation, strings, and behavior. Do not refactor, fix bugs, add features, or replace code with explanations.
5. Improve existing comments where necessary without duplicating them. Leave blank lines blank; comments themselves do not need additional comments.
6. Always end the file with a # Summary: comment block explaining the purpose of the whole file, its main flow, and its inputs and outputs. Use # on every summary line, not a docstring.
7. Check the diff to confirm that only comments changed and every code line is explained. If a Python interpreter is available, check syntax without running the program. Report any validation you could not perform.
8. Briefly summarize the documentation changes in chat.
```

The `name` must match the folder name: `detailed-comments`. The `description` tells Copilot **what the Skill does and when to use it**. Keep the opening and closing `---` lines.

Save the file. **Your Skill is ready to test.**

## 4. Test your Skill (5 minutes)

Start a new chat in `copilot-labs` and select the built-in **Agent**.

**First, create the game after saving your Skill.** Send this prompt:

```text
Create a small command-line rock-paper-scissors game in rock_paper_scissors.py
in the root of this folder using only the Python standard library.
Let me play against a random computer choice, show both choices and the result,
handle invalid input, and let me quit or play again.
Do not add detailed comments yet; I will apply my documentation Skill next.
```

Open the generated `rock_paper_scissors.py` file and read it. If Python 3 is installed, run `python rock_paper_scissors.py` in the terminal (or `python3 rock_paper_scissors.py` if that is your Python 3 command). Try a valid choice, an invalid choice, and quitting. Keep this same file for Lab 3.

**Then, activate the Skill on the game.** Attach `rock_paper_scissors.py` to your chat using **Add Context > Files**, then type `/`, select **detailed-comments**, and send:

```text
/detailed-comments Please create detailed comments.
```

Check the saved file, not just the chat answer:

- Every nonblank code line has an explanation of its intent using `#`, inline after the code where safe.
- The final comment block starts with `# Summary:` and explains the whole file's purpose.
- The changes add or improve comments without changing executable code or game behavior.

The instructions from Lab 1 still apply. If you kept the greeting rule, every chat answer should start with your name. The greeting belongs in chat, not in the Python file.

Where available, check the chat's tool activity to confirm that Copilot loaded `SKILL.md`.

If the Skill is missing from `/`, save the file, check its path and name, and start a new chat. See the [overview](README.md#if-something-does-not-appear) if needed. Do not paste the Skill into chat to test discovery.

You can also try this in a new chat, without a slash command:

```text
Please create detailed comments.
```

Attach the same game file first. Copilot may select your Skill automatically because the request matches its description. Check its tool activity and the saved comments. **Automatic selection is not guaranteed; the slash command is the simpler way to test it.**

## 5. Make it yours (2 minutes)

**Take your own direction:** add one useful rule, such as "Write comments in language a Python beginner can understand," then repeat a test on the game.

If you chose a different workflow, add it beneath the same `.github\skills` folder. This shows only the new Skill; keep your other files:

```text
copilot-labs
`-- .github
    `-- skills
        `-- your-skill-name
            `-- SKILL.md
```

Use your folder name in the `name` field, describe when it should run, and write a few steps. Test with `/your-skill-name` and an appropriate sample file.

## 6. Share (5 minutes)

One person or pair shows their `SKILL.md`, the prompt that triggered it, and the result.

**Done:** you have built a reusable documentation Skill and applied it to a Python game. Keep the documented game for the Security Agent in Lab 3.

## Bonus: add a template (optional, after the main lab)

A template is useful when you want to keep a consistent summary format in a separate file. **It is not required for a Skill.**

Add a `references` folder beside `SKILL.md`, then create `template.md`:

```text
copilot-labs
`-- .github
    `-- skills
        `-- detailed-comments
            |-- SKILL.md
            `-- references
                `-- template.md
```

Keep your other project files. In `.github\skills\detailed-comments\references\template.md`, paste:

```markdown
# File summary template

Use this format for the final Python comment block, replacing the placeholders:

# Summary: [Purpose of this whole file.]
# Flow: [Main steps of the program.]
# Inputs and outputs: [What the program reads and produces.]
```

Replace Step 6 in `SKILL.md` with:

```markdown
6. Read [the file summary template](references/template.md). Always end the Python file with that # Summary: comment block, filled in from the actual code. Use # on every summary line, not a docstring.
```

The link is relative to `SKILL.md`; keep its forward slash. Save both files, start a new chat, attach the same game file, and repeat `/detailed-comments Please create detailed comments.` Check that Copilot reads the template and uses its summary format at the end of the Python file.

[Next: Custom Agents](03-custom-agents.md) | [Back to overview](README.md)
