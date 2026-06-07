# Quiver Pro — Marketing Site

This is the **public marketing site** for **Quiver Pro**, the native Windows app for
browsing, editing, syncing and managing the skills, MCP servers and plugins that power
AI coding agents (Cursor, Claude Code, Codex, Hermes, Pi, and OpenCode).

It is a static site — plain HTML and CSS, no build step, no frameworks, no external fonts.

```
quiver-site/
├── index.html        # Home / landing page
├── pricing.html      # Pricing + full Free vs Pro matrix
├── changelog.html    # Release notes
├── styles.css        # Shared design system (dark-first, indigo #4F46E5 accent)
├── assets/
│   └── logo.svg      # Q logo (indigo #4F46E5 rounded square)
├── .nojekyll         # Tells GitHub Pages to skip Jekyll processing
└── robots.txt        # Allow all crawlers
```

---

## ⚠️ DO NOT PUBLISH YET — read this first

> **WARNING:** Do **NOT** enable GitHub Pages or otherwise make this site public until
> **BOTH** of the following are true:
>
> 1. **Legal / IP sign-off is cleared.** The legal and intellectual-property review must be
>    complete and signed off before any public claims, trademarks, or product naming go live.
> 2. **The Lemon Squeezy store is live with a real checkout URL.** The Lemon Squeezy store
>    must exist and the real checkout URL must be created and verified. Until then, every
>    "Buy" button points at a **placeholder** that does not work.
>
> Publishing before both conditions are met means the site advertises a product that cannot
> be purchased and may make claims that have not been legally cleared. Keep this repository
> **private** and Pages **disabled** until the gate above is cleared.

Note: `terms.html`, `privacy.html`, and `refunds.html` are linked from the footer but do
**not exist yet**. They must be authored as part of the legal/IP sign-off before launch
(see "Placeholders to replace" below).

---

## How to enable GitHub Pages (only after the gate above is cleared)

1. Push this repository to GitHub.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set the branch to **`main`** and the folder to **`/ (root)`**, then click **Save**.
5. Wait for the deployment to finish; GitHub will show the published URL.

The included `.nojekyll` file ensures GitHub Pages serves the files as-is without running
Jekyll. `robots.txt` allows all crawlers — appropriate once the site is intentionally public.

---

## Placeholders to replace before launch

| Placeholder | Where | Replace with |
| --- | --- | --- |
| `https://quiver.lemonsqueezy.com/buy/quiver-pro` | Every "Buy" button in `index.html`, `pricing.html`, `changelog.html` (each marked with a `<!-- TODO(human): replace with the real Lemon Squeezy checkout URL -->` comment) | The **real Lemon Squeezy checkout URL** from the live store |

After creating the real checkout URL, search the repo for the placeholder URL and the
`TODO(human)` comments to confirm every "Buy" link has been updated.

Also outstanding before launch (part of the legal/IP sign-off):

- `terms.html` — Terms of Service (linked in the footer; not yet created)
- `privacy.html` — Privacy Policy (linked in the footer; not yet created)
- `refunds.html` — Refund Policy (linked in the footer and FAQ; not yet created)

---

## Brand

- Accent color: **indigo `#4F46E5`** (defined as `--color-accent` in `styles.css`).
- Logo: the **Q** mark in `assets/logo.svg` (white "Q" on an indigo rounded square).
- Design system: dark-first, single indigo accent, system font stack only.
