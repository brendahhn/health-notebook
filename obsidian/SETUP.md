# Setting up the Brain — plain-English steps

Everything Claude could do alone is already done. These are the steps only you can do,
in order. Steps 1–3 take about 20 minutes total; step 4 takes 5.

## 1. Create the vault repo (one-time, 2 min)

1. Go to github.com → New repository.
2. Name: `brain`. Visibility: **Private**. Don't add a README (we're seeding it).
3. Then either ask Claude in a session: _"add repo brendahhn/brain and seed it from
   obsidian/vault-seed in health-notebook"_ — or copy the `vault-seed/` folder contents in
   yourself via GitHub's web upload. Claude doing it is easier.

## 2. Obsidian on your computer (one-time, ~10 min)

1. Download Obsidian (obsidian.md), install it.
2. Clone the `brain` repo to a folder on your computer. Easiest non-technical way:
   install **GitHub Desktop** (desktop.github.com), sign in, "Clone repository" → `brain`.
3. In Obsidian: "Open folder as vault" → pick that `brain` folder.
4. In Obsidian Settings → Community plugins → Browse → install **"Git"** (the Obsidian Git
   plugin) → enable it.
5. In the Git plugin settings: turn on auto-pull and auto-push (e.g. every 10 minutes,
   and pull on startup). That's the whole sync loop — you never think about git again.

## 3. Obsidian on your phone (one-time, ~5 min)

1. Install the Obsidian mobile app.
2. Create an empty vault named `brain`, then install the same **Git** community plugin
   inside it and clone the repo (the plugin walks you through it; you'll paste a GitHub
   personal-access token once — GitHub → Settings → Developer settings → Fine-grained
   tokens → access to only the `brain` repo, contents read/write).
3. Now the inbox is in your pocket: any thought → `00-inbox/inbox.md` → the Librarian
   files it overnight.

If the mobile git plugin fights you (it can on iOS), a fine fallback: use a Claude Code
session or claude.ai/code from your phone on the `brain` repo and just tell Claude what to
drop in the inbox.

## 4. Create the Librarian Routine (one-time, 5 min)

1. Go to claude.ai/code → Routines → New routine.
2. **Repositories/sources:** add all three — `brendahhn/brain`, `brendahhn/health-notebook`,
   `brendahhn/operator-notebook`.
3. **Schedule:** daily, early morning (e.g. 6:00 am your time), so the newspaper is ready
   when you wake up.
4. **Prompt** (thin bootstrap, same pattern as your other robots):

   > Read `librarian-prompt.md` at the root of the brain repository and follow it exactly,
   > end to end, in one run.

5. Connectors: enable **Gmail** (newspaper draft + the tea/travel email scan) and
   **Shopify** (daily tea-company snapshot) for the routine, same way your other bots have
   Gmail. If a connector isn't enabled, the Librarian skips that source gracefully and
   lists it under "gaps" in the newspaper.

## 5. Change one habit (ongoing)

- Chats that matter → claude.ai/code session on the `brain` repo (Claude there reads
  `CLAUDE.md` and files things properly). Throwaway questions → normal claude.ai, as now.
- Leave claude.ai's built-in memory ON — it's free continuity glue on top.
- Anything you'd otherwise forget → `00-inbox/inbox.md` from your phone. Don't sort it.
  Sorting is the Librarian's job.
