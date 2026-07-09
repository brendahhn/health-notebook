# How this vault works

- This vault is a private git repo (`brendahhn/brain`). Git is the sync backbone: the
  Obsidian Git plugin syncs your devices; scheduled Claude Routines clone and push it in
  the cloud. Full design: `obsidian/ARCHITECTURE.md` in `brendahhn/health-notebook`.
- The **Librarian** (a scheduled Claude Routine, prompt at `librarian-prompt.md`) runs each
  morning: reads the three robots' notebooks + your inbox/journal, files durable knowledge
  here with wikilinks, and writes `50-newspaper/YYYY-MM-DD.md` + a Gmail draft.
- **Your only jobs:** dump thoughts into `00-inbox/inbox.md`; have meaningful Claude
  conversations in a Claude Code session on this repo (it reads `CLAUDE.md` and files
  things properly); read the newspaper.
- Filing rules for any Claude session live in `CLAUDE.md`. Templates in `90-meta/templates/`.
- Prompts (`librarian-prompt.md`, `CLAUDE.md`) are never edited by scheduled runs — only in
  attended sessions with Brendan reading the diff.
