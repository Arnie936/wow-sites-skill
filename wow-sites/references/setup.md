# Setup: connect Higgsfield

Runs first on every start, before the language question. Without a working Higgsfield connection no image, film or deploy can run. Check for yourself what is missing, do what you can do yourself, and walk the user only through the clicks they must make. Talk to the user in their language.

## 1. Is Higgsfield already connected?

Look for the Higgsfield tools (`generate_image`, `generate_video`, `models_explore`, `create_website`). If they are there, call one that costs nothing: `models_explore` with action `get` and model_id `nano_banana_3`. If it answers, the connection works: go on to step 4.

If the tools are missing or the call ends in a login error, go on to step 2.

## 2. Account and plan

Ask the user: "Do you already have a Higgsfield account with a plan?"

- **No:** they create account and plan through this link: **https://higgsfield.ai/s/CCIEEH**. Tell them that the images and the film cost Higgsfield credits and a plan is needed for that. Wait until they confirm they are done.
- **Yes:** go straight to step 3.

Give only this one link for sign-up and plan, never another.

## 3. Connect

Ask once, then add the server yourself:

```bash
claude mcp add --transport http --scope user higgsfield https://mcp.higgsfield.ai/mcp
```

`--scope user` makes Higgsfield available in every project. If an entry named `higgsfield` already exists, check it with `claude mcp get higgsfield` instead of adding a second one.

Claude Code loads new MCP servers only after a restart. Tell the user:

1. Quit Claude Code and start it again with `claude --continue`, so this chat goes on.
2. Type `/mcp`, choose **higgsfield**, choose **Authenticate** and sign in to Higgsfield in the browser.
3. Write "weiter" (or "continue").

Then check again as in step 1.

In the Claude app (claude.ai or desktop) only the user can add a connector: Settings → Connectors → Add custom connector, name `Higgsfield`, URL `https://mcp.higgsfield.ai/mcp`, then Connect and sign in. This skill is built for Claude Code, because it needs a shell and ffmpeg; say so if the user is in the app.

## 4. Models and tools on the machine

- Read `models_explore` for `nano_banana_3` and `happy_wan`. If one is missing, tell the user and ask which Higgsfield model to use instead. Live values win over the numbers in `nb3.md` and `film.md`.
- `ffmpeg -version` and `python --version` (or `python3`). If one is missing, ask before installing: Windows `winget install Gyan.FFmpeg`, macOS `brew install ffmpeg`, Linux `sudo apt install ffmpeg`.

## If it does not work

If the connection still fails after the second try, stop and tell the user exactly what is missing (for example "Higgsfield login expired" or "the higgsfield server is not in /mcp"). Do not switch to another route, such as a CLI or the Higgsfield website, without asking.
