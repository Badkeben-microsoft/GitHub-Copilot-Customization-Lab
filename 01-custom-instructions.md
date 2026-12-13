# Lab 1: Custom Instructions

**20 minutes: 15 minutes to build and test, then 5 minutes to share.**

**Goal:** Make Copilot begin every answer with your name, without including your name in the test prompt.

## 1. Understand Custom Instructions (3 minutes)

Custom Instructions are **reusable rules written in a Markdown file**. Copilot includes them automatically in its chat context for the open project, so you do not have to repeat them in every prompt.

For example, you can ask Copilot to use plain language, follow your team's naming conventions, or explain unfamiliar terms.

In this lab, we use `.github\copilot-instructions.md`. This file provides **project-wide guidance**. It is not a Skill or a Custom Agent: you do not run a slash command or select a special role to use it.

Keep instructions short, specific, and easy to check. They guide Copilot, but do not guarantee that every answer will follow every rule.

**Our first rule is deliberately simple:** begin every reply in every interaction with the participant's name. This makes the effect easy to spot.

**You can also take your own direction and create different instructions.** Start with this example if you want a quick first success, then adapt it in "Make it yours."

## 2. Create the folder structure (2 minutes)

Open your local `copilot-labs` folder in VS Code using **File > Open Folder**. Keep this same folder open for all three labs.

In the Explorer:

1. Create a folder named `.github`, including the leading dot, if it does not already exist.
2. Inside `.github`, create a file named `copilot-instructions.md`.

Your local folder should look like this:

```text
copilot-labs
`-- .github
    `-- copilot-instructions.md
```

That is all you need. No application, scripts, Git setup, or additional instruction files are required.

In the next labs, you will add `skills` and `agents` inside this same `.github` folder. Do not create separate lab folders.

## 3. Add your first instruction (3 minutes)

Open `.github\copilot-instructions.md` and paste:

```markdown
# Conversation greeting

Please always greet me during every interaction with my name [your name].
Please start every answer with "[your name]:", then answer my request.
Apply this to every reply, including follow-ups in the same conversation.
```

**Replace both occurrences of `[your name]` with your own name or a fictional nickname, without the brackets.** It means the participant's name, not the agent's name.

For example, if you choose Alex, the instruction becomes:

```markdown
# Conversation greeting

Please always greet me during every interaction with my name Alex.
Please start every answer with "Alex:", then answer my request.
Apply this to every reply, including follow-ups in the same conversation.
```

Save the file with `Ctrl+S`. This is a plain Markdown file; no `---` header is needed.

## 4. Test it with a simple prompt (3 minutes)

Open Copilot Chat, start a **new chat** in this folder, and select the built-in **Agent**.

Send only:

```text
Say hey!
```

If you used Alex, the first answer should look like:

```text
Alex: Hey!
```

The exact capitalization may differ. **The important check is that the answer starts with the name you put in the file**, even though the prompt did not mention it.

Do not paste or attach the instruction file. You are checking that Copilot includes it automatically.

Send `Say hey again!` as a follow-up in the same chat. That answer should also start with your name. Then start another new chat and send `Say hey!` again. **Every answer should begin with your name**, in both existing and new conversations.

If the name does not appear, save the file, check its location and spelling, and confirm that `copilot-labs` is open in VS Code. Then start a new chat.

## 5. Make it yours (4 minutes, then 5 minutes to share)

**Now branch out: adapt the example or create your own Custom Instructions.** You do not need a Git branch; simply edit the same local file.

Choose a rule you would find useful. For example:

| Add this instruction | Try this prompt in a new chat |
| --- | --- |
| Use plain English and avoid jargon. | Explain what an API is. |
| When explaining a technical concept, include one everyday analogy. | Explain version control. |
| When information is missing, say "Not provided" instead of guessing. | Who is the owner of this project? |

You can keep or remove the name rule. Save your changes and test in a **new chat**, without repeating the rule in your prompt.

Your instructions remain active in Labs 2 and 3 because all three labs use the same folder. A name greeting before a Skill or Agent response is expected if you keep that rule.

Ask yourself: **can I see the effect of my instruction in the answer?** If not, make the rule more specific and try again.

### Share your result (5 minutes)

One person or pair shows their instruction file, their test prompt, and the result. Explain which rule they would use in their own work.


[Next: Skills](02-skills.md) | [Back to overview](README.md)
