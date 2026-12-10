# Trip Spending: old address (frozen)

This repo only serves **https://trip.sycheng.com/** for older versions of the app and for links and QR codes
already shared. **Edit the pages in `trip-spending-pages`** (https://trip.jsvk.co.uk/), not here.

- Never change `CNAME`, `.well-known/` or `.nojekyll`: Apple and Google read the app-link files on this exact
  domain and don't follow redirects. App versions before 1.5.1 only open invite links on trip.sycheng.com.
- `index.html` and `privacy.html` redirect to the same pages on trip.jsvk.co.uk (keeping `#delete-data`).
- `join/` stays as it is until 1.5.1 is live on both stores, then redirects to https://trip.jsvk.co.uk/join
  keeping `?code=`.

Plan: `trip-spending` repo, `docs/plans/domain-move.md`.
