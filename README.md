# Alice Rock Chip Repair — official website (owned by Alicelantian)

- Live site (GitHub Pages, free): https://alicelantian.github.io
- `index.html` is a single self-contained page (images/video embedded). Booking form sends through FormSubmit (free) to the business inbox.
- Hosting: GitHub Pages serves the `main` branch of this repository automatically (repository name `Alicelantian.github.io`). No paid services.

## Update the site
Edit `index.html`, commit to `main`; GitHub Pages republishes in about a minute.

## Booking form notes
- FormSubmit must be activated once per new site address: the first submission sends an "Activate Form" email to the business inbox; click Activate.
- The form's `fetch` sets `referrerPolicy: 'strict-origin-when-cross-origin'` so FormSubmit receives the site origin (it rejects requests without a Referer).

## Restore / move elsewhere
The whole site is `index.html`. Any free static host (Azure Static Web Apps, Cloudflare Pages, Netlify) can serve it unchanged; re-activate FormSubmit for the new address.

Built from 大宝's design (2026-12-12) with 三宝's booking fix. The older site (sydkaka/AliceRockChipRepair) is kept unchanged.
