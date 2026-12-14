# Deploy to Supercomputer (Higgsfield websites)

Ship every site live on Higgsfield's Supercomputer hosting: one website per site, live at `https://<subdomain>.higgsfield.app`. All tools are on the Higgsfield connector. Load them with ToolSearch first: `create_website`, `list_website_categories`, `website_repo_access`, `sandbox_exec`, `media_upload`, `media_confirm`, `deploy_website`, `website_status`, `list_websites`.

The site stays the static HTML, CSS and JS this skill builds. The Supercomputer repo (React 19 + TanStack Start, one Cloudflare Worker, project in `app/`) only carries it: the static files go into `app/public/`, and the Worker serves them at `/`.

## 1. Create the website once

- `list_websites` first: if this site already has one (same subdomain), reuse its `website_id`.
- `create_website` with `type: "website"`, no `template`, `category: "other"` (or the closest slug from `list_website_categories`), and a `subdomain` made from the brand: lowercase, digits and single hyphens, more than 4 characters (for example `oakhart-builders`). If it is taken, try a close variant.
- Do not call `publish_website`. It lists the site on the public Higgsfield community feed; do it only when the user asks for that.

## 2. Send the built site to the sandbox

The repo is edited in Higgsfield's remote sandbox (`sandbox_exec`), not on this machine. Move the files as one zip:

1. Locally, with Python so it works the same on Windows, macOS and Linux (`zip` is missing on Windows, and PowerShell's `Compress-Archive` can write backslash paths that break the site):
   ```bash
   cd <site folder> && python -c "import os,zipfile;z=zipfile.ZipFile('../<slug>-site.zip','w',zipfile.ZIP_DEFLATED);[z.write(os.path.join(r,f),os.path.relpath(os.path.join(r,f)).replace(os.sep,'/')) for r,d,fs in os.walk('.') if not r.replace(os.sep,'/').startswith('./raw') for f in fs if f!='.DS_Store'];z.close()"
   ```
   Use `python3` where `python` is not found. Leave out raw downloads. Every single file must be under 25 MiB, because the push refuses bigger files. The whole zip should be well under 100 MiB.
2. `media_upload` with `filename: "<slug>-site.zip"`. It is a general file and returns `upload_url`, a media id and a permanent URL.
3. Locally: `curl -f -X PUT -H 'Content-Type: <content_type>' --upload-file ../<slug>-site.zip '<upload_url>'`. The header is required: the upload URL is signed with the content type `media_upload` returned (for a zip, `application/octet-stream`), and the upload fails without it.
4. `media_confirm` with `type: "file"` and the media id. Use the permanent URL it returns, or the one from step 2.

## 3. Put it in the repo

`website_repo_access` with `operation: "checkout"` returns `checkout_path`. Then use one `sandbox_exec` call:

```bash
cd <checkout_path>/app
curl -fsSL '<permanent zip url>' -o /tmp/<slug>-site.zip
mkdir -p public && unzip -oq /tmp/<slug>-site.zip -d public
mv public/index.html public/home.html
```

Then replace the default export at the end of `app/src/server.ts` so `/` serves `home.html` from the static assets. Everything else, and every other path, goes to the template's SSR handler as before:

```ts
export default {
  async fetch(request: Request, env: unknown, ctx: unknown) {
    const url = new URL(request.url);
    if (url.pathname === "/" || url.pathname === "/index.html") {
      const assets = (env as { ASSETS: { fetch: (r: Request) => Promise<Response> } }).ASSETS;
      let res = await assets.fetch(new Request(new URL("/home.html", url)));
      const loc = res.headers.get("location");
      if (res.status >= 300 && res.status < 400 && loc) {
        res = await assets.fetch(new Request(new URL(loc, url)));
      }
      const headers = new Headers(res.headers);
      headers.set("content-type", "text/html; charset=utf-8");
      return new Response(res.body, { status: 200, headers });
    }
    try {
      const handler = await getServerEntry();
      const response = await handler.fetch(request, env, ctx);
      return await normalizeCatastrophicSsrResponse(response);
    } catch (error) {
      console.error(error);
      return new Response(renderErrorPage(), {
        status: 500,
        headers: { "content-type": "text/html; charset=utf-8" },
      });
    }
  },
};
```

Static files under `app/public/` are copied to `dist/client` and served asset-first, so relative paths in the page (`assets/…`, `film/…`, `fonts/…`) keep working from `/`. Do not set `run_worker_first`, and do not edit `wrangler.jsonc`: the deploy regenerates it.

Fill `app/src/app-meta.json`. Upload the social card and favicon (`media_upload`, PUT, `media_confirm`) and use their URLs:

```json
{ "og_title": "<Brand>: <what it does>", "og_description": "<one plain sentence>", "og_image_url": "<1200x630 card url>", "favicon_url": "<favicon url>", "og_video_url": null }
```

Commit in the same sandbox call: `git add -A && git commit -qm "Ship <brand> site"`. Then call `website_repo_access` with `operation: "push"` and confirm `status: "pushed"`.

## 4. Deploy and check

- `deploy_website` with the `website_id`. If it returns `pending`, poll `website_status` about once a minute. If the build fails, read the log, fix it in the checkout, commit, push and deploy again.
- Open the live URL in the browser at 1440×900 and 390×844, then run the same check as step 6 of SKILL.md: film scrubs both ways, the console is clear, fonts load, and `/` shows the site, not the template page.
- Report the live `https://<subdomain>.higgsfield.app` link first.

## Notes

- An unlisted `*.higgsfield.app` site answers `401 {"error":"unauthenticated"}` to anyone who is not signed in to Higgsfield, so curl and fresh browsers cannot see it. Do not poll the live URL with curl to decide that a deploy is done: use `website_status` (`production.status: "deployed"`). Check the page itself in the built-in browser where the user is signed in to Higgsfield. If it is not signed in, ask the user to open the link.
- `deploy_website` ships a live site, so the client may ask the user to approve each call. Ask for that approval once, when the site is finished. Do not deploy a half-built page (for example, before the film has rendered) just to deploy again later.

- The sandbox is shared by every session of the same user. A repository call holds a 15-minute lease. If a call is refused because the sandbox or lease is busy, wait 2–3 minutes and retry. Keep each sandbox step to one call: download, unzip, edit, commit.
- The host ignores Range requests, so the film is still fetched whole as Blobs (see `film.md`).
- To redeploy after a change: zip and upload again, check out, unzip over `public/`, `mv` the index again, commit, push, then `deploy_website`.
- Never put secrets in the repo. A static site needs none.
