# The Brain — Obsidian × Claude Architecture

_Date: 2026-07-09. Status: designed in this session; vault repo not yet created._

## The decision

**The vault is a private GitHub repo (`brendahhn/brain`). Git is the backbone. Obsidian is
the window. Claude — in every form — is the operator.**

Why git and not Obsidian Sync / iCloud / a local-only vault:

- Your entire existing system (Health Robot, Trading Robot, Jobs Robot) already works this
  way: markdown files in a git repo ARE the memory. The vault is the same pattern, one level up.
- Scheduled robots and remote Claude Code sessions run in Anthropic's cloud. They can clone,
  read, write, and push a git repo. They can never reach a file that only lives on your laptop
  or in iCloud.
- Obsidian doesn't care where a vault syncs from — it's just a folder of markdown. The
  **Obsidian Git** community plugin auto-pulls/auto-pushes on desktop and works on mobile too,
  so your phone and laptop see the same brain the robots write to.
- Version history for free. Every thought the system ever files is diffable and restorable.

What we are NOT doing (and why):

- **Not editing the three existing bots to dual-write into the vault.** They run unattended;
  every prompt edit is a chance to silently break a run (see `.claude/skills/safe-bot-edits`).
  Instead the vault gets its own robot — the **Librarian** — that reads the bots' notebooks
  and files distilled knowledge into the vault. The bots don't know the vault exists. Zero
  changes to anything that currently works.
- **Not relying on claude.ai built-in memory as the brain.** It's useful glue (leave it ON),
  but it cannot be exported, searched, or fed by your robots — it's a closed store on
  Anthropic's side. The vault is the source of truth; claude.ai memory is convenience.
- **Not starting with a local MCP server into the Obsidian app.** That's a Phase-4 nice-to-have
  for rich desktop conversations. It only works on one machine, only while Claude Desktop is
  open, and can't serve scheduled robots or your phone.

## The flow

```
  Health Robot ──▶ health-notebook repo ─┐
  Trading Robot ─▶ (same repo, /trading) ├──▶ LIBRARIAN (daily Routine) ──▶ brain repo ◀──▶ Obsidian
  Jobs Robot ────▶ operator-notebook repo┘        │                          (GitHub)      (desktop+phone,
                                                  │                              ▲          Obsidian Git plugin)
                                                  └─▶ Daily Newspaper            │
                                                      (vault note + Gmail draft) │
  You, talking to Claude ─────────────────────────────────────────────────────────┘
  (Claude Code session on the brain repo = "talk to the vault";
   quick thoughts → 00-inbox from any device; Librarian files them overnight)
```

The Librarian is a new scheduled Claude Code Routine whose sources are **three repos**:
`brendahhn/brain` (read/write) + `brendahhn/health-notebook` and `brendahhn/operator-notebook`
(read-only by rule). Each morning it:

1. Reads what the bots wrote since its last run (their changelogs/notebooks).
2. Distills durable knowledge into the vault — project notes, the health log, cross-links.
3. Files whatever you dumped into `00-inbox/` into the right place, with `[[wikilinks]]`.
4. Writes the **Daily Newspaper** — one morning brief across all bots + your open threads —
   as a vault note and a Gmail draft.

## How each Claude surface touches the brain

| Surface | How it connects | What it's for |
|---|---|---|
| Scheduled Routines (Librarian + existing bots) | git clone/push in the cloud | The pipeline. Runs without your laptop. |
| Claude Code (web/terminal) session on `brain` | works directly in the repo | "Talk to the vault": deep sessions, retrospectives, "string the loose ties on my eye thing." `CLAUDE.md` in the vault teaches every session the filing rules. |
| Obsidian desktop + mobile | Obsidian Git plugin auto-sync | You reading/writing your own brain, graph view, backlinks. |
| claude.ai chats (web/phone) | built-in memory only (leave it on) | Casual continuity. Anything worth keeping → paste into `00-inbox/` via Obsidian mobile, or have the chat at claude.ai/code on the brain repo instead. |
| Claude Desktop + Obsidian MCP | local REST-API MCP server (Phase 4, optional) | Live wikilink-aware desktop conversations. Luxury, not foundation. |
| Cowork | scheduled tasks + connectors; no Obsidian connector today | Watch this space; the git-backed vault is exactly the shape Cowork tasks could consume later. |

**The honest limitation:** claude.ai chats cannot auto-export into the vault — there is no API
for chat transcripts or built-in memory. The fix is behavioral, and cheap: conversations that
matter happen in a Claude Code session on the brain repo (same chat experience, but it reads
and writes the vault); throwaway chats stay on claude.ai. Ten months later, "eye problem" is a
`grep` away — because it was filed, not because a chat log was mined.

## Vault structure (see `vault-seed/`)

```
brain/
├── CLAUDE.md               ← teaches every Claude session the filing rules
├── librarian-prompt.md     ← the Librarian robot's operating prompt
├── librarian-notebook.md   ← the Librarian's memory between runs
├── 00-inbox/               ← dump anything here from any device; Librarian files it
├── 10-projects/            ← one note per project: stock bot, footy bot, health bot, jobot…
├── 20-health/              ← health log + symptom threads (the "loose ties" live here)
├── 30-people/              ← people you mention repeatedly
├── 40-journal/             ← daily notes (yours, not the robots')
├── 50-newspaper/           ← the Librarian's daily morning brief, one note per day
└── 90-meta/                ← templates + how-this-vault-works
```

## Phases

- **Phase 0 (done, this session):** architecture + vault seed + Librarian prompt, in this repo
  under `obsidian/`.
- **Phase 1 (needs Brendan, ~20 min):** create the private `brain` repo, seed it, install
  Obsidian + Obsidian Git on desktop and phone. → `SETUP.md`, steps 1–3.
- **Phase 2 (needs Brendan, ~5 min):** create the Librarian Routine at claude.ai/code with the
  three repos as sources. → `SETUP.md`, step 4. This also delivers the Daily Newspaper you've
  wanted — it's the Librarian's last step, not a separate system.
- **Phase 3 (habit):** meaningful Claude conversations happen on the brain repo; quick thoughts
  go to `00-inbox/`. The vault compounds.
- **Phase 4 (optional):** local Obsidian MCP for Claude Desktop; revisit Cowork once a
  first-class vault connector exists.
