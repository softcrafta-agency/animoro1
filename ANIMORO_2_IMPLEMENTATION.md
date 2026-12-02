# ANIMORO 2.0 — Implementation report

(Use this file to resume work if a session is interrupted: everything below is done unless listed under "Not done".)

## Design system (`css/animoro.css`)
**Original Animoro theme** (restored at the owner's request): background `#0a0c12`, surfaces `#121520`/`#161a27`, line `#232a3d`, text `#f8fafc`, crimson `#e11d48` (primary), cyan `#06b6d4` (secondary). Fonts: Outfit (display) + Plus Jakarta Sans (body). Colours live in the `:root` tokens at the top of `css/animoro.css` (the token names `--violet`/`--ember` are historical and now hold crimson/cyan). Signature element: drifting, tilted "poster wall" behind the hero. Radius scale: posters 10px, panels 18px, controls 12px, pills. Tokens, controls, cards/rails, states (loading/empty/error), tabs, filters, pagination, modal, footer, motion (respects `prefers-reduced-motion` and an in-app "Reduce motion" setting).

## Shared code
- `scripts/shell-template.mjs` + `scripts/apply-shell.mjs` — one header/drawer/bottom-nav/footer for all pages (`node scripts/apply-shell.mjs --check` verifies none drift).
- `js/components.js` (poster/wide cards, rails, skeletons, states, pagination, toast), `js/shell.js` (drawer, search overlay with suggestions, `/` and Ctrl/Cmd+K), `js/auth-nav.js` (new markup, same auth logic).
- `js/browse-state.js` (pure) + `js/browse.js` — one filter/sort/pagination engine with URL-synced state, used by Discover, the catalogue and genre pages.
- `js/discovery-profiles.js` (moods, story, main-character types, hidden gems, similar), `js/genre-data.js`, `js/anime-filters.js` (excludes adult genres), `js/editorial-data.js`, `js/watch-status.js`.

## Navigation
Home, Discover, Anime, Genres, Recommendations, Schedule, News. Account: Search, My List, Profile/Log in. Mobile: bottom bar (Home, Discover, Search, My List, Menu) + drawer. No duplicate links.

## Pages
Homepage (hero, trending, mood, popular, seasonal tabs, genres, hidden gems, similar picker, collections, upcoming, airing today, news, articles), `/discover`, `/anime-list`, `/genres`, `/genre/:slug`, `/anime/:slug` (cinematic detail with characters, staff, relations, trailer, similar, related articles), `/recommendations`, `/schedule`, `/news`, `/my-list`, `/account.html` (profile/settings/security), restyled login/register, `/terms`, and the existing upcoming, calendar, search, article, category, author, manhwa, about, contact, privacy pages.

## Backend changes (additive only)
- `api/_lib/tenrai.js`: `characters`, `staff`, `recommendations` detail collections; `min_score` and `letter` filters.
- `api/_lib/seo-page.js`: server-rendered genre pages; anime-detail JSON-LD; catalogue-only schema/FAQ removed from detail responses.
- `api/_lib/sitemap.js`, `public/llms.txt`, `vercel.json`, `firebase.json`, `vite.config.ts`: new routes (see SEO report).

## Not done / deliberately not done
- No Vite production build was run (no package installs available).
- My List was not exercised against a live Firebase project (see test report).
- Tenrai `characters` / `staff` / `recommendations` endpoint shapes are unverified against the live service; the UI hides those sections if a call fails.
- Social links left empty on purpose.
- Footer "Guides"/"Reviews" use the existing category pages.
