# Addy CDN Scripts

> **A new version tag plus a Framer publish is a production release.** The public addy.com
> pages load these files from GitHub through jsDelivr at a fixed version, so merging to `main`
> alone changes no live page. There is no build, no CI and no staging copy: test before
> tagging, and follow "Releasing" below.

Plain browser JavaScript for Addy's public web pages. The marketing site is built in Framer,
so any logic those pages need (consent form, email preferences, lender directory, Chrome
extension install and uninstall pages, Google Ads conversions) lives here and is embedded as
a `<script>` tag. The scripts talk to the backend `api` Cloud Function; nothing in this repo
is used by the app, the client or the extension.

How a page loads a file:

```
https://cdn.jsdelivr.net/gh/addy-ai/cdn-scripts@v1.0.0/landing-page/js/consent-form.min.js
```

jsDelivr minifies on request, so the repo holds only `consent-form.js`; never commit `.min.js`.

## Folder map

```
landing-page/js/       one script per Framer page: consent-form, email-preferences,
                       email-client (request access), delete-account, chrome-extension,
                       chrome-uninstalled (feedback), lenders + lenders-list (directory data),
                       pricing, home, home-2, subscribed, help-center, how-to-train,
                       accept-business-invite; plus a couple of .html snippets
customer-inquiry-bot/js/index.js   older chat-bubble embed (the live bot has its own repo)
ui-framework/          small experimental input, selector and slider widgets, not loaded
                       by any page found in this repo
```

## Releasing

1. Merge the PR to `main`.
2. Tag `main` with the next version and push the tag:
   `git fetch origin && git tag v1.x.y origin/main && git push origin v1.x.y`
3. Open the changed file at the new tag (`...@v1.x.y/<path>.min.js`) and check it has the change.
4. In Framer, change the version in the embed on each page that loads the file, then publish.
   Pages that load an unchanged file can stay on their current version.
5. Load the live page in a browser. Check it requests the new version and still works.

**Roll back:** point the Framer embed at the previous tag and publish. Then fix forward with a
new tag.

- Never move, reuse or delete a tag. jsDelivr stores each tagged file permanently, so a moved
  tag keeps serving the old code. Ship a new version instead.
- Never use `@latest`, `@main` or no version in an embed. `@latest` means the newest tag, so a
  new tag would change that page without a Framer publish, up to 7 days later.

| Page on addy.com | File in `landing-page/js/` |
|---|---|
| `/`, `/mortgage-ai` | `home-2` |
| `/lenders` | `lenders` and `lenders-list` |
| `/consent-form`, `/email-preferences`, `/email-client`, `/delete-account`, `/accept-business-invite`, `/chrome-extension`, `/chrome-uninstalled`, `/subscribed`, `/help-center`, `/how-to-train` | same name as the page |

`home.js`, `pricing.js` and `customer-inquiry-bot/` were loaded by no live page on 28 Dec 2026.

## Running and validating

There is no `package.json`, no lint, no tests and no build. To check a change, open a page
that embeds the script, or serve a local HTML file that loads your working copy, and watch
the browser console and network tab.

## Worth knowing

- The file path is the public URL. Renaming or moving a file breaks every page that embeds
  it; add the new path and leave the old one until the Framer page is updated.
- One page serves dev and prod: `consent-form.js` uses the dev API
  (`addy-ai-dev`) only when the page URL has `?env=dev`, otherwise prod. Most other scripts
  hard-code the prod `api` URL.
- These are not Node modules: no `require`, no bundler. Scripts run as classic `<script>`
  tags (some wrapped in an IIFE), so keep them self-contained and avoid leaking globals.
- Forms here collect borrower contact and consent data from the public internet. Validate
  input, and never log it to the console.
- `lenders-list.js` is a large generated data array (~20k lines); edit it with a script,
  not by hand.

## Workspace

Work on this repo only from inside addy-workspace (`addy-workspace/javascript/cdn-scripts`), where the
team rules load. Opened anywhere else, `.claude/hooks/require-workspace.sh` blocks edits,
commits and pushes: clone addy-workspace and run its `scripts/setup.sh` instead.
