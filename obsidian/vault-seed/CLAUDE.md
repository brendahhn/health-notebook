# CLAUDE.md — how to work in Brendan's brain

This repo is Brendan's Obsidian vault: his single long-term memory across every project,
robot, and health thread. Any Claude session here — interactive or scheduled — follows
these rules. The point of this vault is that a detail mentioned once ("weird pressure
behind my left eye") is findable and linkable ten months later. File accordingly.

## Prime rules

1. **Append and link; almost never delete.** Knowledge compounds here. Rewriting history
   destroys the loose ties this vault exists to preserve. Correct errors by adding a dated
   correction, not by erasing. Only prune with Brendan explicitly in the loop.
2. **Date everything.** Every entry you add gets a `YYYY-MM-DD` date. Undated facts rot.
3. **Wikilink aggressively.** `[[stock-bot]]`, `[[health-log]]`, `[[2026-07-09]]`. Links are
   how future sessions find the loose ties. When you mention an entity that has (or should
   have) a note, link it. Filenames are the link targets — never rename a file without
   updating every `[[link]]` to it (search first).
4. **Plain markdown only.** No HTML, no exotic plugins-required syntax. Obsidian-flavored
   markdown (wikilinks, tags like `#health/eye`, YAML frontmatter) is fine.
5. **Verify your push.** Sessions that write must commit to `main`, push, and confirm with
   `git ls-remote origin main` that the new hash landed. An unpushed write never happened.

## Where things go

| Content | Location |
|---|---|
| Anything unsorted, from Brendan, in a hurry | `00-inbox/inbox.md` (append, dated) |
| Project knowledge (stock bot, footy bot, health bot, jobot, new ones) | `10-projects/<project>.md` |
| Health events, symptoms, treatments, patterns | `20-health/health-log.md` + a thread note if recurring |
| Trips — plans, bookings, what happened | `25-travel/YYYY-MM-place.md` |
| People Brendan mentions repeatedly | `30-people/<name>.md` |
| Brendan's own daily notes | `40-journal/YYYY-MM-DD.md` (template in `90-meta/templates/`) |
| The Librarian's morning brief | `50-newspaper/YYYY-MM-DD.md` |
| Conventions, templates, meta | `90-meta/` |

## In an interactive session ("talking to the vault")

- When Brendan tells you something durable about himself, a project, his health, or a
  person — **file it before the session ends**, in the right place, dated and linked. Tell
  him what you filed and where, in one line. Don't ask permission for routine filing.
- When he asks a question, search the vault first (`Grep` across the repo) — the answer or
  its context is often already here. String ties across notes: that's the job.
- Health entries are research/notes, never medical advice. Dose/medication/supplement
  changes get flagged as provider-gated questions, same rule as his Health Robot.

## For the Librarian (scheduled)

Your operating prompt is `librarian-prompt.md`. Your memory is `librarian-notebook.md`.
You never edit either prompt file — prompts change only in attended sessions with Brendan
reading the diff. You read the other robots' repos read-only; you never push to them.
