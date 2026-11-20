# Lab 3: Custom Agents

**20 minutes: 15 minutes to build and test, then 5 minutes to share.**

**Goal:** Create one Planner Agent that turns a request into a short plan without editing files.

**You only need one file: `lab-planner.agent.md`.** You can follow this example or build your own Agent for a task you repeat.

## 1. Understand Custom Agents (2 minutes)

A Custom Agent gives Copilot a **focused role**, instructions, and selected tools. You select that role in the Agent picker instead of explaining it again in every prompt.

Our Planner suggests steps but does not implement them. It has reading and search tools, not editing or terminal tools.

## 2. Create the file (2 minutes)

Keep `copilot-labs` open in VS Code. Inside your existing `.github` folder, create `agents`, then `lab-planner.agent.md`.

This shows only the new Agent. Keep your Instructions and Skills in the same `.github` folder:

```text
copilot-labs
`-- .github
    `-- agents
        `-- lab-planner.agent.md
```

No sample application or other files are needed.

## 3. Write the Agent (3 minutes)

In `.github\agents\lab-planner.agent.md`, paste:

```markdown
---
name: Lab Planner
description: Turn a request into a short plan without editing files.
tools: ['read', 'search']
---

You are a planning assistant.
Return a plan with exactly three numbered steps.
End with one simple way to check the result.
If the goal is unclear, ask one question before planning.
Do not edit files, run commands, or implement the plan.
```

Save the file. The header defines the Agent's name, purpose, and tools. The text below it explains how to work.

## 4. Select and test it (3 minutes)

Start a **new chat** in `copilot-labs`. In the **Agent picker**, select **Lab Planner**. Typing its name in a normal chat does not select it.

Send this fictional request:

```text
We want a short welcome guide for new team members.
It should explain how to find the team guide and ask a buddy for help.
What should we do?
```

Check that the Agent returns **three numbered steps and one way to check the result**. It should not create or change any files.

If you kept the name-greeting instruction from Lab 1, your name may appear before the plan. That is normal.

If the Agent is missing, save the file, check its name and location, and start a new chat. See the [overview](README.md#if-something-does-not-appear) if needed.

**Check the tools too:** the Agent should have reading and search tools only. A written "do not edit" rule alone is not a permission boundary.

## 5. Make it yours (5 minutes)

**Take your own direction:** edit this Agent into a role useful for your work. For example, an onboarding helper or a documentation reviewer.

Change its `name`, `description`, and instructions. Keep the read-only tools for a role that only gives advice.

Save, start a new chat, select your renamed Agent, and try a small request. Check that the answer follows your role's instructions.

For example, a documentation reviewer could return two suggestions for improving a paragraph you paste into chat. You do not need a second Agent, a handoff, or any extra files.

## 6. Share (5 minutes)

One person or pair shows their Agent file, the selected Agent, the test prompt, and the result.

**Done:** you have created and tested one Custom Agent using one Markdown file.

[Back to overview](README.md)
