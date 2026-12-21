# Saint Andrews Park HOA Portal (saphoa-hub)

Community portal for Saint Andrews Park, a 29-home HOA in Marietta, GA. Live at https://sapga.org.
Maintained by Jacob (HOA board secretary). Neighbors use it on their phones, so mobile comes first.
GitHub repo: https://github.com/hoover814/sap-hoa (local folder is named `saphoa-hub`).

## Stack
- React + Vite. Most of the app lives in `src/App.jsx`.
- Hosting: Cloudflare Pages. Every push to `main` deploys to sapga.org automatically.
- Data: Contractors and BoardContent sheets are read through the Sheets API. The Directory sheet is private and only comes through its Apps Script after the portal password is checked.
- Writes: four Google Apps Script deployments (Directory, Contractors, ARC, Board).

## Secrets and config
- API key, spreadsheet IDs, Apps Script URLs and the board password are Cloudflare environment variables with the `VITE_` prefix. Anything with that prefix ends up in the public website code, so never use it for a real secret.
- The portal password is NOT a `VITE_` variable. It lives in the Directory Apps Script under Project Settings > Script Properties > `PORTAL_PASSWORD`. Change it there; no website update is needed.
- Never hardcode or commit these values. Read them with `import.meta.env.VITE_...`.
- The Sheets API key is restricted to sapga.org, so Sheets reads may fail on localhost. That is expected.

## Google Sheets schema
- BoardInfo: A=Role, B=Name, C=Email, D=Phone, E=Photo URL, F=Status
- Contractors: A=Category, B=Business, C=Contact, D=Phone, E=Website, F=Recommended By, G=Note, H=Thumbs Up
- If you change read logic, double check the column indexes against this schema. A mismatch here once broke the board member cards.

## Assets
- Board photos go in `public/photos/` and are served at `https://sapga.org/photos/FILENAME.png`. The URL goes in BoardInfo column E.

## Features in production
- Portal-wide password gate with a "Need Help?" panel
- Mobile-first hamburger slide-in navigation
- Bylaws tab with searchable covenants and an embedded PDF viewer
- "Meet Your Board" section from the BoardInfo sheet
- Newsletter tab (accordion layout, editions written as JSX)
- Portal Feedback card with modal (email and clipboard options)
- Contractor directory with "Recommended By" and anonymous thumbs-up voting (localStorage)

## Lessons learned (please respect these)
- No base path. `vite.config.js` and PDF URLs must not use `/sap-hoa/`. That was removed for the custom domain.
- Directory form submissions to Apps Script use `mode: "no-cors"` to avoid CORS errors.
- Keep global `box-sizing: border-box` and `overflow-x: hidden` to prevent mobile overflow.
- Cloudflare script injection can truncate single HTML files. Keep functions in one script block for any standalone HTML pages.

## Local setup notes (Windows)
- `vite.config.js` uses `@cloudflare/vite-plugin`, which starts `workerd` during `npm run dev`.
- On a fresh Windows install, `npm run dev` crashes with "Error: write EOF" until the Microsoft Visual C++ Redistributable (x64) is installed.
- npm may block install scripts for `esbuild`, `workerd` and `sharp`. Approve them with `npm install-scripts approve <pkg>`, then `npm rebuild`.

## Working agreements
- Run `npm run build` before committing to make sure the build passes.
- For bigger changes, use a branch so Cloudflare gives a preview link before anything hits `main`.
- Ask before pushing to `main`, since that goes live for the whole neighborhood.
- Write commit messages in plain language.
- Tone for any user-facing copy: warm, supportive and neighborly. No em dashes.

## On the horizon
- Zelle payment information section
- Weather forecast card on the Dashboard
- Local news card on the Dashboard, updated daily. Idea: a Google Apps Script collects headlines each morning from trusted local sources (county, city, one local outlet), and the card shows about five headlines with links, below announcements and events. Check first that each source offers a feed and allows this use, and decide how to filter unwanted stories.
