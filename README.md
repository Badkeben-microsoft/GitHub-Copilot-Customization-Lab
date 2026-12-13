# GitHub Copilot: three simple hands-on labs

Create your own **Custom Instructions**, **Skill**, and **Custom Agent** using only local folders and Markdown files.

Each lab takes **20 minutes: 15 minutes to build and test, then 5 minutes to share**. You will create a small Python rock-paper-scissors game in Lab 2, document it with your Skill, and review it with your Security Agent in Lab 3. There are no third-party packages to install and no GitHub repository to create.

**The examples are starting points, not assignments you must copy. You can take a different direction and build something useful for your own work in every lab.**

## Before you start

You need VS Code with GitHub Copilot Chat installed, signed in, and working. Use a current version approved by your organization. These instructions use Copilot in VS Code; menus and supported features can differ in other clients.

To run the generated game and check its Python syntax, you also need Python 3 installed. Creating the customization files and reading the generated code do not require a Python interpreter; if one is unavailable, skip execution and note that behavior is unverified. No additional services or extensions are needed. Copilot still needs its usual account access and network connection.

1. Create a local folder named `copilot-labs`.
2. Use **File > Open Folder** in VS Code to open `copilot-labs`. Keep this same folder open for all three labs.
3. Create one `.github` folder inside it. Each lab adds files beneath this same `.github` folder; do not create separate lab folders or another `.github` folder.
4. Open Copilot Chat. Use the Copilot agent experience, not a different provider's agent harness. Work in the current local folder, not a cloud session or a new worktree.

## One folder for all three labs

Build this structure as you go. You do not need to create all the files before starting:

```text
copilot-labs
|-- .github
|   |-- copilot-instructions.md
|   |-- skills
|   |   `-- detailed-comments
|   |       `-- SKILL.md
|   `-- agents
|       `-- security-reviewer.agent.md
`-- rock_paper_scissors.py
```

**All customization files live beneath one `.github` folder.** Each main exercise adds only one customization Markdown file. The game created in Lab 2 lives in the root of `copilot-labs` and is reused in Lab 3; no extra test files are required.

The main Skills lab needs only `SKILL.md`. Adding a template is an optional bonus at the end of that lab.

The labs build on each other. Instructions from Lab 1 remain active when you test Skills and Agents. If you keep the name-greeting rule, every chat answer should start with your name before the lab's expected output, including follow-ups. That is normal. If you add your own rules, keep them consistent with the later labs.

All paths in the labs are relative to the folder you opened. `.github` is a real folder name, including the leading dot. Files ending in `.md` are plain-text Markdown files, not `.md.txt` files.

## Choose a lab

| Lab | What you create | How you use it |
| --- | --- | --- |
| [1. Custom Instructions](01-custom-instructions.md) | A rule to start every answer with your name | Copilot applies the rule automatically; test in a new chat and a follow-up. |
| [2. Skills](02-skills.md) | A Python documentation workflow with per-line intent comments and an end-of-file summary | Create the game, then use `/detailed-comments Please create detailed comments.` on it. |
| [3. Custom Agents](03-custom-agents.md) | One read-only Security Agent | Select Security Reviewer in the Agent picker and review the same game. |

**Remember:** Instructions = shared rules. Skill = reusable workflow. Agent = focused role with selected tools.

## Build your own version

You can follow the examples, adapt them, or start with your own idea:

| Customization | More ideas |
| --- | --- |
| Instructions | Documentation style, naming conventions, preferred language |
| Skill | Meeting summary, issue brief, handover checklist |
| Agent | Documentation reviewer, test planner, onboarding helper |

Keep it small: **one purpose, one example prompt, one result you can check**. No Git branch is needed to take a different direction; just change the files in your local practice folder.

Use fictional examples, not customer data, personal data, passwords, or other confidential information.

## If something does not appear

1. Save all files and check their names and folders.
2. Confirm VS Code has `copilot-labs` open, not `.github` or one of its subfolders.
3. Start a new chat after changing customization files.
4. If needed, run **Developer: Reload Window** from the Command Palette (`Ctrl+Shift+P`).
5. In versions that offer it, run **Chat: Open Customizations** to check whether the Instructions, Skill, or Agent is listed. If it is unavailable or blocked by policy, ask the facilitator.

For Skills and Agents, the opening and closing `---` lines are part of the file. Keep them. Spaces in the header matter; do not replace them with tabs.

These files guide Copilot; results can vary. Check the actual output and tool activity rather than assuming a file was followed because it exists.

## References

The labs accompany the workshop's Custom Instructions, Agent Skills, and Custom Agents sections. They intentionally leave out the application setup, scripts, and orchestration from the longer reference workshop.

- [Reference workshop: Customization in 90 Minutes](https://copilot-academy.github.io/labs/customization-in-90-minutes)
- [VS Code: Custom Instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [VS Code: Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [VS Code: Custom Agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [VS Code: Agent format and compatibility](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
