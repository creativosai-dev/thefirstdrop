# The First Drop — Website

Landing page for **The First Drop**, a curated, invite-only D2C brand showcase in Bangalore (Edition 01).

A single-file static site: `index.html`. No build step, no dependencies.

## Run locally

Just open `index.html` in a browser. Or, for a proper local server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

The easiest (and free) deployment options for this static site:

### Option A — GitHub Pages (recommended, free)

After pushing to GitHub:

1. Go to your repository → **Settings → Pages**.
2. Under "Build and deployment" → "Source" choose **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Wait 30–60 seconds. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.
5. To use your own domain (e.g., `thefirstdrop.in`): add a `CNAME` file containing `thefirstdrop.in`, then point your domain's DNS to GitHub Pages.

### Option B — Netlify Drop

Drag the `thefirstdrop-website/` folder onto https://app.netlify.com/drop — instant URL.

### Option C — Vercel / Cloudflare Pages

Connect your GitHub repo at vercel.com or pages.cloudflare.com → auto-deploys on every push.

## Before going live

The registration form needs a backend endpoint. Open `index.html` and find:

```js
const FORM_ENDPOINT = "https://formspree.io/f/YOUR_FORM_ID";
```

Replace with your endpoint from one of:

- **Formspree** (formspree.io) — 50 free submissions/month
- **Web3Forms** (web3forms.com) — unlimited free
- **Google Apps Script** — append to a Google Sheet

Also update the WhatsApp number in the `wa.me/` link near the bottom of the HTML — currently a placeholder.

## Project structure

```
thefirstdrop-website/
├── index.html        # the entire site
├── README.md         # this file
└── .gitignore
```
