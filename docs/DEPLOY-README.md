# Deploy: Cohort Data Dashboard → aifacultyconvenings.org

Two files, both go in the ROOT of vrcalip-pixel/larc-convenings (main branch),
at the same level as contact.html.

## 1. cohort-dashboard.html  (NEW FILE)
- Repo root → "Add file" → "Upload files" → drop it in → Commit.
- Fully self-contained (charts + data bundled). No other files or folders needed.

## 2. index.html  (REPLACES the current index.html)
- This is your live index.html fetched from main today (Aug 27), with exactly
  7 lines added and nothing else touched — verified by diff:
    • 1 line:  "Cohort Data" link in the sticky top nav (before Contact)
    • 6 lines: "Regional Cohort Data" card in Program Quick Access (after Project Website)
- Repo root → open index.html → "Upload files" with this copy (or paste contents
  over the old file in the web editor) → Commit.

## Safety net
- ONLY commit this index.html if you have NOT edited index.html since Aug 27.
  If you have, don't use this file — tell me and I'll re-patch the newer version.
- GitHub keeps full history: if anything looks wrong after deploy, open the
  commit in History → "Revert" restores the previous index.html in one click.

## Verify after commit (~1–2 min for Pages to rebuild)
1. https://aifacultyconvenings.org/ — "Cohort Data" appears in the top nav,
   and the "Regional Cohort Data" card appears in Program Quick Access.
2. https://aifacultyconvenings.org/cohort-dashboard.html — dashboard loads,
   all seven tabs render. Append ?cb=1 to the URL if you see a cached copy.
3. On your phone: the nav link is hidden by design (site hides non-CTA links
   on small screens) — the resource card is the mobile path. Confirm it's tappable.

## Future data refreshes
The whole dataset is one line inside cohort-dashboard.html — search "const RAW=".
Send me the updated manifest and I'll regenerate that single line for a surgical swap.
