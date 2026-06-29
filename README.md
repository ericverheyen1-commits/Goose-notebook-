# The Zero Club

A page that tracks every player in your private ESPN fantasy football league
who scores exactly 0.00 fantasy points in a week — starters and bench, byes
included — plus a running season-long leaderboard of who's racked up the most.

## How it works

- `index.html` — the page itself (GitHub Pages serves this).
- `data/zero-club.json` — the data the page reads. Starts empty.
- `scripts/fetch_zero_club.py` — pulls box scores from ESPN and rewrites the JSON.
- `.github/workflows/update-zero-club.yml` — a GitHub Action that runs the script
  and commits the result. Triggered manually (a "Run workflow" button on GitHub,
  or remotely via the Cloudflare Worker below).
- `worker/` — a small Cloudflare Worker that lets the "Pull Latest Scores"
  button on the page trigger that Action **without exposing any token** in
  the page itself.

## One-time setup

### 1. Create the repo

1. Create a new GitHub repo (public is fine — none of your ESPN credentials
   live in the repo itself, only in encrypted Secrets).
2. Upload all these files, preserving the folder structure.

### 2. Turn on GitHub Pages

Repo → **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main`,
folder `/ (root)`. Your page will be live at
`https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/` within a minute or two.

### 3. Get your ESPN cookies (private league)

1. Log into [fantasy.espn.com](https://fantasy.espn.com) in your browser.
2. Open dev tools (F12) → **Application** (Chrome) or **Storage** (Firefox)
   → Cookies → `https://fantasy.espn.com`.
3. Copy the values of two cookies: `espn_s2` and `SWID` (SWID includes the
   curly braces, e.g. `{ABC123...}`).

### 4. Add GitHub Secrets

Repo → **Settings → Secrets and variables → Actions → New repository secret**.
Add three:

| Name | Value |
|---|---|
| `ESPN_S2` | the `espn_s2` cookie value |
| `ESPN_SWID` | the `SWID` cookie value, including `{ }` |
| `LEAGUE_ID` | your league ID (the number in your ESPN league URL) |

### 5. Test the Action manually

Repo → **Actions** tab → "Update Zero Club" → **Run workflow**. After it
finishes (~10–30 sec), check that `data/zero-club.json` updated with real
data, and refresh your live page.

If this works, you're done — you can stop here and just use the Actions tab
to refresh each week. Steps 6–7 below are only needed if you want the
in-page **button** to work too.

### 6. Deploy the Cloudflare Worker (powers the in-page button)

1. Free account at [dash.cloudflare.com](https://dash.cloudflare.com) if you
   don't have one.
2. On your computer: `npm install -g wrangler`, then `wrangler login`.
3. `cd worker`, then `wrangler deploy`.
4. Create a GitHub **fine-grained personal access token**
   (github.com → Settings → Developer settings → Fine-grained tokens):
   - Repository access: only this repo
   - Permissions: **Actions: Read and write**
5. Store it on the Worker, not in any file: `wrangler secret put GITHUB_TOKEN`
   and paste the token when prompted.
6. Edit `worker/worker.js`: fill in `GITHUB_OWNER`, `GITHUB_REPO`, and
   `ALLOWED_ORIGIN` (your GitHub Pages URL), then `wrangler deploy` again.
7. Copy the Worker's URL (shown after deploy, looks like
   `https://zero-club-refresh.yoursubdomain.workers.dev`) into `index.html`'s
   `REFRESH_ENDPOINT` constant, then commit and push.

### 7. Done

Click "Pull Latest Scores" on the live page any time during the week —
it'll fetch the latest box scores and the data updates within half a minute.

## Notes

- ESPN's API is unofficial — it can change without warning. If the Action
  starts failing, check the Action's log output first.
- Cookies (`espn_s2`) can expire after a long time logged out; if pulls start
  failing with auth errors, just grab fresh cookies and update the Secrets.
- "0 points" counts any rostered player (starter or bench), bye weeks included.
