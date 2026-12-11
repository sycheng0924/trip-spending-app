# Trip Spending: old address (frozen)

This repo only serves **https://trip.sycheng.com/** for older versions of the app and for links and QR codes
already shared. **Edit the pages in `trip-spending-pages`** (https://trip.jsvk.co.uk/), not here.

- Never change `CNAME`, `.well-known/` or `.nojekyll`: Apple and Google read the app-link files on this exact
  domain and don't follow redirects. App versions before 1.5.1 only open invite links on trip.sycheng.com.
- `index.html` and `privacy.html` redirect to the same pages on trip.jsvk.co.uk (keeping `#delete-data`).
- `join/` redirects to https://trip.jsvk.co.uk/join/ keeping `?code=` (since 2026-12-11, when 1.5.1 was live on
  both stores).

Plan: `trip-spending` repo, `docs/plans/domain-move.md`.
