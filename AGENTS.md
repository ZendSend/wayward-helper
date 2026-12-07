# Instructions for any AI working on this repo

> **Any AI (Claude Code, Codex, Cursor, Gemini CLI, Copilot, ChatGPT…): read this whole file before you change anything.** `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` only point here.

This repo is the public download page for the **Wayward PC Helper** app (made by ExTendZone). This file says "the owner" for the person who owns it.

## Owner's standing rules (all three repos, always)

These come from the owner and apply to every AI, every repo, every task. They win over anything else in this file.

1. **Dark backgrounds only.** Every page, guide, screenshot, picture, HTML file and UI you make has a dark background. Never white or light. When you screenshot someone else's site, use its dark theme.
2. **Example characters are always Boa Hancock.** Sample packs, screenshots, test data, docs examples: use Boa Hancock, nobody else.
3. **Keep people private.** Never write the owner's real name or the game developer's name anywhere: code, comments, commits, branch names, PRs, docs, release notes, posts. Credit is "by ExTendZone"; say "the owner" and "the game's developer". Never quote or pass on private replies (the developer's messages, private chats). Never commit, quote or describe unreleased game code; use only the game's released `mods/README.md` and `REFERENCE.md`.
4. **Don't use the owner's screen or browser.** No computer use, no driving their browser or apps. Approved folder access on their PC (for example dev2) is fine for copying files, with backups first.
5. **Tokens never go in chat.** Never ask for, print, echo, log or commit a token, password or key (GitGud, GitHub, Cloudflare, `ADMIN_KEY`, `OWNER_KEY`, Discord). Tell the owner which settings page to paste it into themselves. If one is pasted in a chat, tell them to replace it.
6. **The crowd kit stays GitHub-free for pack owners and works on every OS.** Every owner step must work with no GitHub account, on Windows, Mac and Linux. The Deploy button is an optional extra route only.
7. **Work in the background.** Just do the work and report. Ask only when the owner's own hands are needed (a sign-in, a secret, a test in the game) or for an OK to go live (merge to `main`, a release, a public post, deleting something).
8. **Hand over before you run out.** If your usage limit is close, save every file, then leave a short `HANDOVER.md` (done, not done, next step) where the next AI will find it (the project folder `lab-build/<work>-<date>/` if you have it, otherwise in the chat), so any AI can carry on.

## The three repos

GitGud (gitgud.io, user ExTendZone) is the **main copy** of each repo. Each has a GitHub mirror of the same name, which the builds, deploys and AI sessions work through. They are kept the same both ways (see "GitGud and GitHub" below).

| Repo | What it is | GitGud (main) |
|---|---|---|
| `wayward-guidepost` (private) | The Guidepost site, the Wayward mods (Mod Hub and the "Wayward …" mods), the admin Worker with the Hook Database, and the source of the Wayward PC Helper app | https://gitgud.io/ExTendZone/wayward-guidepost |
| `wayward-helper` (public) | Public download page for the Wayward PC Helper app: its releases hold the app and the full bundles. No app code lives here | https://gitgud.io/ExTendZone/wayward-helper |
| `wayward-crowd-kit` (public) | The crowd pack kit: a pack maker hosts their own image pack on their own free Cloudflare account | https://gitgud.io/ExTendZone/wayward-crowd-kit |

Each repo has its own `AGENTS.md` with the same standing rules and its own build, test and release steps.

## What is in this repo

| What | Where |
|---|---|
| The download page players see | `README.md` |
| The two-way GitGud sync | `.github/workflows/sync-gitgud.yml`, `.github/sync-gitgud.sh` |
| AI instructions | `AGENTS.md` (this file), pointers `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` |

That's all. **There is no app code here.** The app (`mods/helper-app/launcher.js`) and the helper it starts (`mods/zip-root/mods/wayward-workflows/helper/`) live in the private `wayward-guidepost` repo. Change them there, following that repo's `AGENTS.md`.

## How a release happens

Releases are made from `wayward-guidepost`, not here:

1. A merge to `main` in `wayward-guidepost` that touches `mods/helper-app/` or the mods (or a manual run) starts its **Build helper app** workflow.
2. It builds the app for Windows, Mac (arm and intel) and Linux, plus complete bundles (mods + app), and makes a release in the **GitGud** project `ExTendZone/wayward-helper`, tagged `guidepost-<date>-<run>-<attempt>`. It needs the `GITGUD_TOKEN` secret in `wayward-guidepost`.
3. Players always get the newest from https://gitgud.io/ExTendZone/wayward-helper/-/releases/permalink/latest. Each zip has a fixed address: `…/-/releases/permalink/latest/downloads/<file>`, for example `Wayward-Guidepost-win.zip` (also `-mac-arm`, `-mac-intel`, `-linux`) and the app-only `WaywardHelper-<system>.zip`.

Don't make releases on GitHub and don't link players to GitHub. Deleting the old GitHub releases or making the GitHub mirror private is planned but needs the owner's OK first.

## Build and test

Nothing to build or test here. To check a change to `README.md`: links must point to GitGud (or the Guidepost site, https://wayward-guidepost.pages.dev/), wording stays short and plain for players, and the helper is called "Wayward PC Helper" in player text (file names like `WaywardHelper` stay as they are). To change the sync, change the same files in all three repos together and keep them identical.

## How a change goes live

A merge to `main` changes the public page as soon as the sync copies it to GitGud (within minutes). Work on a branch, open a pull request, and let the owner merge it.

## GitGud and GitHub (sync)

- **Sync with GitGud** (`.github/workflows/sync-gitgud.yml` running `.github/sync-gitgud.sh`) runs after every GitHub push and once a day at 10:17 UTC (for changes made on GitGud). It copies branches and tags both ways, fast-forward only.
- Same branch changed on both sides: **GitGud wins**, and GitHub's version is kept as `github-conflict/<branch>-<time>`. Nothing is lost, but check for those branches if your change seems to vanish.
- Delete branches on GitHub (the delete reaches GitGud). A branch deleted only on GitGud comes back. Tags are never deleted.
- Secrets, in each GitHub repo under Settings › Secrets and variables › Actions (the owner adds them; you never see or print the values):
  - `GITGUD_TOKEN`: GitGud personal token, scopes `api` + `write_repository`. Needed for the sync (and, in `wayward-guidepost`, for helper app releases). One token covers all three repos.
  - `GH_SYNC_TOKEN` (optional): GitHub fine-grained token for the repo, Contents + Workflows read/write. Without it, changes pulled in from GitGud don't start deploys and can't change workflow files.
  - Optional variable `GITGUD_PROJECT` if the GitGud path ever changes.
- 14 days before either token expires, the sync opens a GitHub issue so the owner gets an email. A 401 in the sync log means the GitGud token expired: ask the owner to make a new one and replace the secret. Don't try to fix it yourself.
- GitHub pauses scheduled runs in a public repo after 60 days without activity: Actions › Sync with GitGud › Enable.
- Work on GitHub as usual: a branch, then a pull request. Never push a sync fix by rewriting history on `main`.
- Player-facing download links point to GitGud, never to GitHub.
