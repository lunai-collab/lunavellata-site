# Luna Vellata — Deployment Checklist

Step-by-step guide for getting the new site onto your GitHub repo and live on Netlify.

---

## What's in this folder

After the rebuild, the LUNAVELLATA folder now contains:

| File | What it is |
|------|------------|
| `index.html` | **The new site.** Single self-contained file — all CSS, JS, layout, and copy live inside. This is the only file Netlify needs to serve. |
| `IMAGE_PROMPTS.md` | Reference guide for generating original images later. Not deployed — keep it in the repo as documentation only. |
| `DEPLOYMENT_CHECKLIST.md` | This file. Reference only — not deployed. |
| `UPDATED.html` | **The old site.** Keep it for now, archive it later (instructions below). |
| `NYC_High_Society_Brand_Bible.docx` | Existing brand reference. Keep. |
| `NYC_High_Society_Summer_2026_Plan.docx` | Existing plan doc. Keep. |

---

## Which files control what (your reference)

There is now only one file controlling the website itself: **`index.html`**.

Inside `index.html`:
- **Lines 1–10** — `<head>` (page title, fonts, meta description). Edit the `<title>` tag or `<meta name="description">` here if you want different SEO copy.
- **The `<style>` block** — all CSS. The `:root` section near the top holds the entire color palette. Change a single variable there (e.g. `--gold: #B89968`) and every gold accent across the site updates.
- **The `<nav>` block** — the top navigation. Edit menu items here.
- **Each `<div class="page" id="page-XXX">`** — one block per page: home, shop, styling, journal, about, contact, inner-circle. Edit the copy inside any of these to change a section.
- **The `<footer>` block** — the footer. Edit links and copy here.
- **The `<script>` block** — page routing, mobile nav, scroll animations. Don't edit unless you're comfortable with JS.

---

## Pre-deployment: One decision

Netlify always serves a file named `index.html` by default. Your old site was deployed from `UPDATED.html`, which means Netlify is currently set up to serve that specific filename. You have two options:

**Option A (Recommended — cleanest):** Rename or delete `UPDATED.html`. Netlify will then default to serving `index.html` (the new site). No Netlify settings to change.

**Option B:** Keep `UPDATED.html` as a backup, but point Netlify at `index.html`. In Netlify dashboard → Site Settings → Build & deploy → Post processing → "Pretty URLs" should be on, and the publish directory should be the repo root (it almost certainly already is). The default `index.html` will then take precedence.

I recommend Option A — push the new `index.html`, archive `UPDATED.html` to a `_archive/` folder so the new site is the only thing live.

---

## Step-by-step: Get the new site live

Pick the workflow that matches how you usually push to GitHub. The end result is the same.

### If you use GitHub Desktop (recommended for simplicity)

1. Open **GitHub Desktop**.
2. Select your Luna Vellata repository in the sidebar.
3. Confirm the local folder GitHub Desktop is tracking is the same `/Users/lunaisrael/LUNAVELLATA/` folder you have open in Finder. (If not — File → Add Local Repository → select that folder.)
4. You should now see three new files in the "Changes" tab on the left:
   - `index.html` (new)
   - `IMAGE_PROMPTS.md` (new)
   - `DEPLOYMENT_CHECKLIST.md` (new)
5. **Optional but recommended:** In Finder, create a new folder inside `LUNAVELLATA` called `_archive` and drag `UPDATED.html` into it. GitHub Desktop will show this as a move. This archives the old site so Netlify defaults to the new `index.html`.
6. At the bottom-left of GitHub Desktop, write a commit message:
   - **Summary:** `Rebuild site as Luna Vellata lifestyle brand`
   - **Description:** `New single-page site with Shop, Styling & Staging, Journal, About, Contact, Inner Circle. Image placeholders ready for AI-generated originals.`
7. Click **Commit to main** (or `master`, whichever your default branch is).
8. Click **Push origin** at the top of the window.
9. Open **Netlify** → your site dashboard → **Deploys** tab. You should see a new deploy starting within 30 seconds, triggered automatically by the GitHub push.
10. Wait for the deploy to complete (usually 30 seconds to 2 minutes). When it says "Published", click **Open production deploy** to view the live site.

### If you use the GitHub website (drag-and-drop)

1. Go to `https://github.com/[your-username]/[your-luna-vellata-repo]`
2. Click **Add file → Upload files**.
3. Drag `index.html`, `IMAGE_PROMPTS.md`, and `DEPLOYMENT_CHECKLIST.md` from your `LUNAVELLATA` folder into the upload area.
4. **To archive the old file:** In a separate step, click on `UPDATED.html` in the repo → click the three dots (•••) → **Delete file** → commit. (Or rename it to `_archive/UPDATED.html` via the same menu.)
5. Scroll down. Commit message: `Rebuild site as Luna Vellata lifestyle brand`. Click **Commit changes**.
6. Open **Netlify** → your site dashboard → **Deploys** tab. The new deploy will auto-trigger from the GitHub push.
7. Wait for "Published", then click **Open production deploy**.

### If you use the command line (Terminal)

```bash
cd "/Users/lunaisrael/LUNAVELLATA"

# Optional: archive the old site
mkdir -p _archive
git mv UPDATED.html _archive/UPDATED.html

# Stage the new files
git add index.html IMAGE_PROMPTS.md DEPLOYMENT_CHECKLIST.md _archive/

# Commit
git commit -m "Rebuild site as Luna Vellata lifestyle brand

Single-page site with Shop, Styling & Staging, Journal, About,
Contact, and Inner Circle. Image placeholders ready for originals."

# Push to GitHub
git push origin main
```

(If your branch is `master` rather than `main`, replace accordingly.)

Then open Netlify → **Deploys** → wait for the auto-build to finish.

---

## Verify the new site is live

Once Netlify says **Published**:

1. Open your live URL (`lunavellata.com` or whatever Netlify domain you use).
2. Hard-refresh: **Cmd+Shift+R** on Mac, **Ctrl+Shift+R** on Windows. This bypasses cache.
3. You should see the new hero: *"A quiet world, composed in candlelight."*
4. Click each nav item (Home, Shop, Styling & Staging, Journal, About, Contact, Inner Circle) — each should swap the visible page smoothly without a full reload.
5. Resize your browser narrow (or open on phone) — the layout should collapse cleanly, and the mobile menu icon should appear at the top right.
6. Scroll the Shop page — the sticky category bar should follow you down.

If anything looks broken, in Netlify → **Deploys** → click the most recent deploy → **Rollback** to the previous deploy while you debug. You can always re-push a fix.

---

## After it's live — the next phase

The site is fully built and structured. The remaining work is purely **content**:

1. **Generate the images.** Open `IMAGE_PROMPTS.md`. Generate `LV-01.jpg` through `LV-34.jpg` (homepage / styling / journal / about) first — these are the highest-impact slots. The shop catalog images (`LV-S01`–`LV-S30`) can come after.
2. **Drop them into the repo.** Create an `images/` folder in the repo root. Save each generated image with its exact filename (e.g. `images/LV-01.jpg`).
3. **Swap the placeholders.** In `index.html`, find each `<div class="img-placeholder">` block — there's an `LV-XX` label inside identifying which image goes there. Replace the block with:
   ```html
   <img src="images/LV-01.jpg" alt="Brief description" loading="lazy" style="width:100%; aspect-ratio:21/9; object-fit:cover; display:block;" />
   ```
   (Adjust the `aspect-ratio` value to match what the placeholder had — `data-ratio="3-4"` becomes `aspect-ratio:3/4`.)
4. **Commit and push.** Same workflow as above. Netlify auto-deploys.
5. You can do this in batches — swap one image, push, see it live, swap the next. The site stays fully working through every step.

---

## Future content edits (the maintenance pattern)

Whenever you want to change a product name, swap a section heading, add a new candle, or tweak copy:

1. Open `index.html` in any editor (VS Code, Sublime, even TextEdit).
2. Use `Cmd+F` to find the text you want to change.
3. Edit, save.
4. Commit and push (any of the three workflows above).
5. Netlify auto-deploys within seconds.

No build step, no dependencies, no terminal required. Single file in, single file out.

---

## A note on the contact form

The contact form on the Contact page is set up for **Netlify Forms**, which is free and built into your Netlify account. After your first successful submission, the form will appear in your Netlify dashboard under **Forms** — you'll receive submission notifications by email. No additional setup needed; Netlify detects the `data-netlify="true"` attribute automatically.

If you want email notifications sent to a specific address: Netlify dashboard → Forms → your form → Settings & usage → Form notifications → Add notification.

---

## If something breaks

- **Site shows old content after deploy:** Hard-refresh (Cmd+Shift+R). Browsers cache aggressively.
- **Fonts look wrong:** Check that your domain isn't blocking Google Fonts. The two fonts (Cormorant Garamond + Inter) load from `fonts.googleapis.com`.
- **Mobile menu doesn't open:** Inspect the page in browser dev tools (F12) → Console tab. Any JS error will show there. Most likely cause: a stray edit broke a `<script>` tag.
- **Netlify build fails:** It shouldn't — there's no build step, just a static file serve. If it does, check that `index.html` is at the repo root (not inside a subfolder).
- **Rollback if needed:** Netlify → Deploys → click any prior deploy → **Publish deploy**. You're back to the previous version in seconds.
