# Install a skill

1. **Find it.** The catalogue is large, so start with `search` and `type: "skill"` (1 credit), or the free search in the main skill. Use `list_skills` when the user wants to browse; it is free but long.
2. **Choose.** Keep skills whose description does the user's task. Show at most three: what it makes, what it needs (another app, an API key, a graphics card) and whether it is paid. Put your pick first. If the user already named one, skip this.
3. **Get it.** Call `get_skill` with the slug.
   - `packageZip` is set: download it into a new empty folder, check that every path stays inside one skill folder, then copy that folder into the skills folder. It has `references/` and `scripts/`, which the skill needs.
   - No `packageZip`: write `skillMd` to `<skills folder>/<installPath>`.
   - The link in `packageZip` belongs to this user. Don't print or save it.
4. **Look before it runs.** Read `SKILL.md` and skim the scripts. Tell the user in a sentence what it runs and what it installs. If something doesn't match its description, stop and show them.
5. **Keep what is there.** If a skill with that name exists, say so and ask before replacing it.
6. **Use it.** Follow the new `SKILL.md` for the user's task right away. The client may list the skill only in a new session.

Skills folder: `~/.claude/skills` in Claude Code, `~/.codex/skills` in Codex, or `.claude/skills` inside a project when the user wants it only there.

To remove one, delete its folder after the user agrees.
