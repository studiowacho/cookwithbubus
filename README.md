# What's for dinner

A pantry-to-recipe matcher for two people. Add what's in your fridge, rate recipes
individually, and the app surfaces the ones you'll *both* actually want.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build   # outputs a single self-contained file to /dist/index.html
```
The build uses `vite-plugin-singlefile`, so `/dist/index.html` runs standalone —
double-click to open, or drop it on any static host.

## Stack
- Vite + React + TypeScript
- Tailwind CSS
- Framer Motion (animation)
- Lucide (icons)

## How it works
- `src/data.ts` — recipe database + matching engine. Each recipe is scored on
  ingredient coverage (what % is in your fridge) plus a standing bonus derived from
  ratings. `resolveStanding()` turns two people's votes into one of: loved (both up),
  liked (one up), split (one up / one down), rejected (a down vote), or neutral.
- `src/useRatings.ts` — localStorage-backed hook. Votes persist across reloads;
  clicking the same vote again clears it.
- `src/App.tsx` — UI. Header has a person switcher (you / Kratai); every card and the
  detail sheet has thumbs up/down for the active person. "Both love it" filters to
  recipes you've each thumbed up. Rejected recipes fade and sink in the ranking.

## Next steps
- Swap seed recipes for a real API (Spoonacular / Edamam "search by ingredients").
- Sync ratings to a shared backend so two devices stay in step (currently per-device).
- Add a third+ household member by extending the `PEOPLE` array.
