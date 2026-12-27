# Movie Explorer — Day 210 (v1.0)

A React + Vite reference project demonstrating reusable components, an API service layer, React Router, Context, localStorage, loading/error states and accessible controls.

## Run locally
1. Install Node.js 18+.
2. Run `npm install`.
3. Create `.env` in the project root:
   `VITE_OMDB_API_KEY=YOUR_REAL_OMDB_API_KEY`
4. Run `npm run dev` and open the local URL.

Get an OMDb API key at https://www.omdbapi.com/apikey.aspx.

## Build
Run `npm run build`, then `npm run preview`. Vite creates the production build in `dist/`.

## Deploy to Vercel
Import the GitHub repository into Vercel. Use build command `npm run build` and output directory `dist`. Add `VITE_OMDB_API_KEY` under Project Settings → Environment Variables, then redeploy.

Note: Vite variables beginning with `VITE_` are exposed in browser code. Do not use them for private server secrets. The OMDb key in this learning project can be visible to visitors.

## Folder structure
- `src/components/` — reusable UI
- `src/context/` — shared favourites state
- `src/pages/` — route-level screens
- `src/services/` — API requests
- `src/App.jsx` — routes and app shell
- `src/main.jsx` — React entry point
- `src/styles.css` — global styles

## Day 210 release checklist
- [ ] Search works
- [ ] Movie detail route works
- [ ] Back navigation works
- [ ] Favourites persist after refresh
- [ ] Loading and error states work
- [ ] Mobile layout and keyboard navigation work
- [ ] `npm run build` succeeds
- [ ] Production deployment works

## Git release
After reviewing your changes:
```bash
git status
git add .
git commit -m "Day 210: Review and release Movie Explorer"
git push
git tag -a v1.0 -m "Version 1.0: React Movie Explorer"
git push origin v1.0
```
Only tag after the final changes are committed. This is a reference starter, not a copy of your existing repository; compare it with your own project before replacing anything.
