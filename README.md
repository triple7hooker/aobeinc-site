# aobeinc.com — AOBE Incorporated company hub

The static site for **aobeinc.com**, the front door of AOBE
Incorporated (filed with the Colorado Secretary of State Dec 16, 2026,
Document #20268513969).

Since Dec 20, 2026 the site is the company hub: a top button bar on
every page (owner's order: HOME · THE RIGHT LOAD · STATS · THE TRUTH ·
PUBLISHING · ALERT · SERVE · SEND), a showcase grid on the home page,
and one full-page flyer per business, each ending in one big gold
button that leaves aobeinc.com for that business's real site. The live
AOBE Alert billboard embed rides at the top of **every** page (same
embed as the original home page — do not replace it with a picture).
The cleat section stays on the home page below the grid.

## Files

- `index.html` — home / front door (billboard, button bar, showcase
  grid, ENTER THE STORE, cleat section)
- `right-load.html` → therightload.com · `stats.html` → aobestats.com
- `truth.html` → 777thetruth.com · `publishing.html` → aobepublishing.com
- `alert.html` → aobealert.com · `serve.html` → aobeserve.com
- `send.html` → fixmymerch.com/send50000
- `aobe-logo-gold.png` — the gold AΩBE emblem (also used as the favicon)
- `stats-poster.jpg`, `right-load-poster.webp` — poster art reused on
  the Stats / Right Load flyers and home grid cards

## Deploy

Repo: **github.com/triple7hooker/aobeinc-site** (public) → Render
static site `aobeinc-site` auto-deploys from the repo. Upload changed
files to the repo root (GitHub web UI) and Render republishes.

## Where the button points

The ENTER THE STORE button currently links to the live Printify store:

    https://the-standard-athletics.printify.me

That is a placeholder destination on purpose. When the AOBE flagship store
is built, change the one `href` on the `.enter` link in `index.html` to the
flagship store's address. Nothing else on the page needs to change.

## Render setup (when it's time to go live)

1. In Render: **New → Static Site**, connected to the repo/folder that
   holds these files.
   - Build command: *(leave blank — there is nothing to build)*
   - Publish directory: `.` (the folder containing `index.html`)
2. In the new service: **Settings → Custom Domains → Add Custom Domain**
   - Add `aobeinc.com`
   - Add `www.aobeinc.com`
3. Render will show the exact DNS values to use. Copy them into Porkbun
   (below) — do not guess them; use whatever Render displays at that
   moment.

## Porkbun DNS records (fill in from Render's screen)

In Porkbun: `aobeinc.com → Details → DNS Records`.

- **Root domain (`aobeinc.com`)** — Render typically asks for either:
  - an `A` record pointing at Render's IP: `<RENDER_A_RECORD_IP>`, or
  - an `ALIAS`/`ANAME` record pointing at the Render hostname:
    `<RENDER_ONRENDER_HOSTNAME>`
- **`www`** — a `CNAME` record:
  - Host: `www`
  - Answer/target: `<RENDER_ONRENDER_HOSTNAME>`

Replace the `<...>` placeholders with the exact values shown on Render's
custom-domain screen, then wait for DNS to propagate and for Render to
issue the HTTPS certificate (both automatic; propagation can take a
while). The domain is registered at Porkbun through Dec 16, 2027, with
auto-renew and WHOIS privacy on, and its registrant organization already
reads "AOBE Incorporated."

## Notes

- No analytics, no forms, no cookies — the page collects nothing.
- The Printify store keeps its current storefront name until a planned
  rename; this page never displays that name, only the button.
