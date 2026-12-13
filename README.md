# Clue Solver

A free, single-page helper for the board game Clue / Cluedo. No build step, no server code.
Live at https://clue.hixon.me

## Deploy (GitHub + Cloudflare)

`hixon.me` needs to be on your Cloudflare account (using Cloudflare's nameservers).

1. On GitHub, create a new repository named `clue-solver`.
2. Choose "uploading an existing file", then drag in everything from this folder
   (including the `public` folder and `wrangler.jsonc`) and commit.
3. In the Cloudflare dashboard, open **Workers & Pages** > **Create application** >
   **Import an existing Git repository**.
4. Connect GitHub and pick `clue-solver`. Keep the project name `clue-solver`
   (it must match `wrangler.jsonc`). Leave the build command empty, then **Deploy**.
5. Check the `workers.dev` address it gives you.
6. Open the Worker > **Settings** > **Domains & Routes** > **Add** > **Custom Domain**,
   and enter `clue.hixon.me`. Cloudflare creates the DNS record and certificate.

If `clue.hixon.me` already has a DNS record, delete it first.

Later updates: change `public/index.html` in GitHub and commit. Cloudflare redeploys it.

## After it's live

- Add the site in Google Search Console and submit `https://clue.hixon.me/sitemap.xml`.
- Do the same in Bing Webmaster Tools.
- Link to it from hixon.me.
