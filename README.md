# Bailey Cove Tool Co-Op

A shared tool-lending library. One URL, one library: everyone who visits sees the
same tools and the same live availability. Tools, descriptions, categories, and
check-out status are stored server-side in **Netlify Blobs** through a Netlify
Function, so nothing is lost when the app closes.

## What's here

```
public/index.html            The app (front-end)
netlify/functions/tools.mjs  The API, backed by Netlify Blobs, served at /api/tools
netlify.toml                 Build/publish config
package.json                 Declares @netlify/blobs
```

## Deploy

**Option A - connect a Git repo (recommended)**

1. Push this folder to a GitHub/GitLab repo.
2. In Netlify: Add new site -> Import an existing project -> pick the repo.
3. Netlify reads `netlify.toml`; no build command needed. Deploy.
4. Share the site URL with your friends. That's the one library.

**Option B - drag and drop won't work here.** Drag-and-drop only uploads static
files and skips the function, so the library can't save. Use the Git import above
or the CLI below.

**Option C - Netlify CLI**

```
npm install
npm install -g netlify-cli
netlify deploy --build --prod
```

## Run it locally

```
npm install
netlify dev
```

Then open the local URL Netlify prints. `netlify dev` runs the function and Blobs
locally, so check-in/out works just like production.

## Notes

- **One library, no stray copies.** Because it's a single hosted URL with a single
  shared datastore, there's no way for separate libraries to spring up. Just share
  the link rather than each person making their own.
- **Your name is local.** Each person's name lives in their own browser
  (`localStorage`), so borrows are attributed without any login.
- **"Clear all tools"** in the footer wipes the shared library for everyone. The
  card ✕ removes a single tool for everyone too, since the list is shared.
- Blobs are automatically provisioned on Netlify; no keys or config to set.
