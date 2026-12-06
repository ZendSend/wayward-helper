# Wayward PC Helper

An unofficial community PC companion for Wayward's mods. It runs the PC-side helper for Workflows (your ComfyUI workflows, Model library and This PC), Packs, Saves, Picture Review, and starting ComfyUI and the game's image server.

## Get the complete package

For a new install on Windows, Mac or Linux, use the matching **Wayward Guidepost + Helper** bundle from the [latest release](https://gitgud.io/ExTendZone/wayward-helper/-/releases/permalink/latest). It includes the mods and the matching desktop app.

1. Extract the complete bundle into the game's folder (the folder with `index.html` and `mods`).
2. Open `WaywardHelper`. This PC opens in your browser.
3. In This PC > Status, turn on **Start with this computer** if you want it to start when you sign in.

Already have the mods? The latest release also has app-only downloads for each desktop system. Put the app next to the game's `index.html`, then open it.

- Windows: if SmartScreen appears, choose **More info > Run anyway** the first time.
- Mac: right-click the app and choose **Open** the first time.
- Linux: make the app executable if needed, then open it.

It runs the helper from `mods/wayward-workflows/helper`, so updating the mods updates the helper too. It listens only on this computer (`127.0.0.1:8790`).

## Phones and tablets

The Helper app is for Windows, Mac and Linux; it is not an Android app. The game mods themselves run in the game's browser. Mod Hub, Prompts, Image Variants and Bug Report work on phones/tablets. Features that need ComfyUI, start PC programs, or read/write PC files need the Helper on the computer that has those files.

For the mods-only download and mobile install steps, see [Wayward Guidepost](https://wayward-guidepost.pages.dev/get-mods).

## AI handoff (any AI can pick up the work)

If one AI's limit runs out, open any other (Claude Code, Codex, Cursor, Gemini CLI, Copilot, ChatGPT…) in this repo and paste:

```
Read AGENTS.md in this repo first and follow it. Then: <your task>
```

Where the instructions are (GitGud is the main copy):

| Repo | Instructions |
|---|---|
| Guidepost site and mods (private) | https://gitgud.io/ExTendZone/wayward-guidepost/-/blob/main/AGENTS.md |
| Wayward PC Helper downloads | https://gitgud.io/ExTendZone/wayward-helper/-/blob/main/AGENTS.md |
| Crowd pack kit | https://gitgud.io/ExTendZone/wayward-crowd-kit/-/blob/main/AGENTS.md |

`CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` only point to `AGENTS.md`. Codex and Cursor read `AGENTS.md` by themselves.