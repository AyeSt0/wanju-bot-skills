# WanJu Bot Skills

MIT-licensed, text-only Agent Skills for WanJu Bot.

## Short drama and comic-drama creation

- Skill: [`skills/wanju-drama-skill/SKILL.md`](skills/wanju-drama-skill/SKILL.md)
- Content version: `0.1.0`
- License: MIT; see [`LICENSE`](LICENSE).

Import this folder in WanJu Bot's Skills panel. Replace `<commit>` with the full 40-character commit SHA containing the version to import:

```text
https://github.com/AyeSt0/wanju-bot-skills/tree/<commit>/skills/wanju-drama-skill
```

Use a commit SHA instead of a branch name for a reproducible import. Bot verifies the GitHub file tree and stores a local copy; imported skills are disabled until reviewed and enabled by the user.

This is an ordinary Agent Skill, not a Skill Burger workflow. It contains no executable scripts or binaries and does not add media-generation, editing, or file tools. Bot does not automatically update imported skills or replace an existing skill with the same name. To update or roll back, remove the installed skill and import the desired commit.

Save creative work in a separate project directory, not in the skill installation folder.
