# How to Install the second-opinion Skill

A skill is a small instruction file Claude reads by itself when the job calls for it. This one gives finished work to a fresh reviewer that never saw it.

Pick the Claude you use. Menus move now and then. If a name below isn't where I say, search Settings for "Skills".

## Claude.ai (web or the desktop app)

1. Find the folder `skill/second-opinion` in this download. It has one file in it, `SKILL.md`.
2. Zip that folder. On a Mac, right-click it and choose Compress. On Windows, right-click, Send to, Compressed folder.
3. In Claude, open Settings, then Capabilities, then Skills.
4. Upload the zip and turn the skill on. If Claude asks you to turn on code execution first, turn it on. Skills need it.
5. Start a new chat and say: `Use the second-opinion skill for everything in this chat.`

## Claude Cowork

Cowork uses the skills on your Claude account, so the steps above cover it.

A second way that always works: put this whole download in the folder Cowork is working in, then say:

```
Read skill/second-opinion/SKILL.md and follow it for everything in this task.
```

## Claude Code

Copy the skill folder into your skills folder. This command copies. It doesn't move or delete anything.

```
mkdir -p ~/.claude/skills && cp -R skill/second-opinion ~/.claude/skills/
```

Start a new session. Claude loads the skill when you ask for a review, or you can type `/second-opinion`.

To use it in one project only, copy it to `.claude/skills/` inside that project instead.

## No skills on your plan, or you use ChatGPT

Open `skill/second-opinion/SKILL.md`. Copy everything below the top block (the part between the two `---` lines). Paste it into your project instructions or custom instructions, or as the first message of a chat.

## Check it's working

In a brand new chat, ask: `Give me a second opinion on my homepage.`

A working install doesn't start praising the page. It asks for 2 things: what the client asked for, and the finished result.

## One habit that matters

Always run this skill in a new chat, never in the chat that did the work. A chat that saw the work can't give a fresh review, and the skill will tell you so.
