# 519 PICK — Daily Curated Briefing

Static one-page web magazine for **519 PICK**. No build step: `index.html` (+ `og.png` for the share card).

- Live (GitHub Pages): https://bonny0519-cloud.github.io/519-briefing/
- Mirrors the Netlify deployment `519-briefing.netlify.app` (Issue 01, 2026-12-13).

## Updating to a new issue

1. In `index.html` change `Issue 01` / date in the masthead, `<title>`, `og:title`, the cover headline and deck, the three table-of-contents entries, the `#picks` cards, `#money`, `#lab`, the next-issue note, and the JSON-LD `issueNumber` / `datePublished`.
2. Refresh `og.png` (1200×630) and bump `og:image` if the file name changes.
3. Commit and push to `main`.

```bash
git add -A && git commit -m "Issue 02" && git push
```

## Rules kept in this repo
- No personal information; brand names `519 PICK` / `519 COMPANY` only.
- Coupang Partners disclosure stays in both the picks section and the footer; affiliate links keep `rel="noopener sponsored"`.
- Prices carry the date they were checked; no invented figures or awards.
