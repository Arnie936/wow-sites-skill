# Setup: connect Higgsfield

Runs first on every start, before the language question. Without a working Higgsfield connection no image, film or deploy can run. Check for yourself what is missing, do what you can do yourself, and walk the user only through the clicks they must make. Talk to the user in their language.

Two routes reach Higgsfield. Both work for this skill:

- **Higgsfield CLI:** the `higgsfield` command in the shell. The setup below installs this one.
- **Higgsfield connector (MCP):** tools such as `generate_image_batch`, `models_explore` and `create_website` are loaded in this session.

## 1. Is Higgsfield already connected?

- If the Higgsfield tools are loaded, call `models_explore` with action `get` and model_id `nano_banana_3`. It costs nothing. If it answers, use the connector route and go on to step 4.
- Otherwise run `higgsfield account status`. If it shows a plan and credits, use the CLI route and go on to step 4.

If neither works (command not found, not logged in), go on to step 2.

## 2. Account and plan

Ask the user: "Do you already have a Higgsfield account with a plan?"

- **No:** they create the account and plan through this link: **https://higgsfield.ai/ab/bsiify**. Tell them that the images and the film cost Higgsfield credits, and that a plan is needed for that. Wait until they confirm they are done.
- **Yes:** go straight to step 3.

Give only this one link for sign-up and plan, never another.

## 3. Set up the CLI

Ask once, then run it yourself:

1. `npm i -g @higgsfield/cli`. If `npm` is missing, ask before installing Node.js: Windows `winget install OpenJS.NodeJS.LTS`, macOS `brew install node`, Linux through the package manager.
2. `higgsfield auth login`. It opens the browser, where the user signs in. Wait until they confirm.
3. `npx skills add higgsfield-ai/skills`. These are the companion skills that explain the CLI.

Then check again as in step 1.

## 4. Models and tools on the machine

- Read the live schema of `nano_banana_3` and `happy_wan` (`models_explore` action `get`, or `higgsfield model get <model>`). If one is missing, tell the user and ask which Higgsfield model to use instead. Live values win over the numbers in `nb3.md` and `film.md`.
- Run `ffmpeg -version` and `python --version` (or `python3`). ffmpeg is only needed for a site with film; in image mode skip it. If one is missing, ask before installing: Windows `winget install Gyan.FFmpeg`, macOS `brew install ffmpeg`, Linux `sudo apt install ffmpeg`.

## Working on the CLI route

`nb3.md`, `film.md` and `deploy.md` name the connector tools. On the CLI route, use the matching commands below. Parameters keep their names, passed as `--name value`. Check the exact flags with `--help` before the first call, and add `--json` when you need to read ids or URLs from the output.

| Connector tool | CLI |
|---|---|
| `models_explore` get | `higgsfield model get <model>` |
| `media_upload` + `media_confirm` | `higgsfield upload create <file>`, or pass the local path straight to `--image-references`, `--start-image` or `--end-image` |
| `generate_image_batch` / `generate_video` | `higgsfield generate create <model> --prompt "…" …`; for a batch, start several in parallel |
| `jobs_wait` | `higgsfield generate wait <job_id>`, or `--wait` on create |
| cost estimate | `higgsfield generate cost <model> …` |
| `create_website` | `higgsfield website create --type website --category <slug> --subdomain <slug>`, without `--template`, because this skill builds its own scroll engine |
| `website_repo_access` | `higgsfield website repo-access <website_id>`: clone URL, branch and token |
| `deploy_website` / `website_status` | `higgsfield website deploy <website_id>` / `higgsfield website status <website_id>` |
| `list_website_categories` / `list_websites` | `higgsfield website categories` / `higgsfield website list` |

Deploy on the CLI route: clone the repo locally with the data from `repo-access --json` (`repo_url`, `branch`, `username`, `token`). Authenticate clone and push with `git -c http.extraHeader="Authorization: Basic <base64 of username:token>"`, never put the token in the remote URL or print it. Copy the site straight into `app/public/`. This replaces the zip, upload and `sandbox_exec` steps. Everything after the unzip in `deploy.md` (renaming `index.html`, the route, metadata, commit, push) stays the same.

## If it does not work

If the connection still fails after the second try, stop and tell the user exactly what is missing (for example "Higgsfield login expired" or "`higgsfield` not found"). Do not switch to the Higgsfield website or another tool without asking.
