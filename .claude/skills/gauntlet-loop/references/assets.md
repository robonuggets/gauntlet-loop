# Asset source directory

**Live-verified 16 August 2026.** Reference data rots — FreePD died, NASA's URL moved, Megascans' free era ended, Smithsonian started blocking bots. If this date is more than a few months old, re-verify before leaning on a link, and update this stamp when you do.

Verification levels used below:
- **end-to-end** — a real file URL was resolved and returned HTTP 200 without auth
- **terms-page** — the licence was read from the source's own licence/FAQ page
- **live** — confirmed up, terms not machine-readable

**Every source here is usable without an account or login.** That is a hard requirement — an agent cannot sign in. Mixamo, Fab (so Paragon, Megascans, MetaHuman), the Unity Asset Store, Sketchfab, Blend Swap, Freesound and CraftPix all gate downloads behind accounts and are excluded, however good the content. If the user offers to log in and hand files over, that changes; never assume it.

## What this shelf can and cannot reach

Stylised excellence is fully reachable: cohesive low-poly worlds, pixel art, strong PBR surfacing, real scanned props, pro-grade audio. **Photoreal AAA characters and bespoke AAA environments are not on this shelf** — that content lives behind accounts (Paragon, Megascans) or budgets. If the bar demands it, the critic must name the asset ceiling as the gap rather than looping forever, and the honest moves are: change the bar, change the art direction to stylised, or ask the user for logged-in assets or budget.

## Agent-drivable endpoints (no key, no auth)

- `api.polyhaven.com` — Poly Haven's public API. Asset lists, metadata, direct download URLs per resolution/format for models, textures, HDRIs. All CC0. **end-to-end verified**: `/files/<asset>` JSON → `dl.polyhaven.org` file → 200.
- `ambientcg.com/api/v2/full_json` — searchable, paginated, returns direct download links for 2,800+ textures, materials, HDRIs, decals. CC0. **end-to-end verified** (unauthenticated API response).
- `github.com/KhronosGroup/glTF-Sample-Assets` — clonable reference glTF models for pipeline testing.
- `gdc.sonniss.com` — direct links to the current GDC audio bundle; ~200GB of past years mirrored at `archive.org/details/sonniss.com-gdc-gameaudio-bundles`. **Sonniss forbids AI/ML training use** — fine for shipping games, never repurpose as training data.
- OpenGameArt.org, Game-icons.net, Lospec — plain HTTP, scrape-friendly. **live/terms-page**.
- **Kenney.nl and Quaternius.com download without an account, but the links are JS-triggered, not plain hrefs** — curl/scrape fails, a browser tool works. Kenney packs are also mirrored on itch.io. **terms-page** (both CC0).

## 3D — multiple options per need

| Need | Sources | Licence | Verified |
|---|---|---|---|
| Low-poly models and kits | Kenney 3D; Quaternius; KayKit (kaylousberg.itch.io — characters, dungeons, nature, matching animation packs, any engine); Poly Pizza as browser fallback (aggregator incl. the Google Poly archive — its API needs an account key, so browse only) | Kenney/Quaternius/KayKit CC0; Poly Pizza per model | terms-page |
| Photoscanned / photoreal props | Poly Haven models (scanned, CC0); Smithsonian Open Access 3D (3d.si.edu — museum-grade scans; the site 403s automated fetches, use a browser tool; CC0 status from memory, confirm on-page); NASA 3D Resources (science.nasa.gov/3d-resources — free download confirmed, GitHub mirror) | CC0 / US-gov open | mixed — see notes |
| Rigged + animated characters | KayKit characters with their animation packs; Quaternius animated packs (many ship rigged and animated) | CC0 | terms-page |
| Motion capture | CMU Motion Capture Database (mocap.cs.cmu.edu — thousands of clips, free for any use; ancient server with broken TLS, fetch over plain http; community BVH/FBX conversions exist) | free, no account | live (http 200) |
| PBR textures and materials | ambientCG; Poly Haven; cgbookcase ("100% free, no restrictions"); 3DTextures.me (CC0; 4K variants behind Patreon, free tier lower-res) | CC0 | end-to-end / live |
| HDRIs, skyboxes, lighting | Poly Haven; ambientCG | CC0 | end-to-end |
| Pipeline test models | Khronos glTF-Sample-Assets | open | live |

## Everything else

| Need | Sources | Licence | Verified |
|---|---|---|---|
| 2D sprites, tilesets, UI kits | Kenney.nl; OpenGameArt.org (incl. the LPC character sets); itch.io free packs filtered by licence (most download without an account — verify per pack) | Kenney CC0; others per-pack | terms-page / live |
| Pixel art, palettes | Lospec; itch.io pixel packs | varies per pack | live |
| Game icons (abilities, items, HUD) | Game-icons.net — thousands, one consistent style | CC-BY 3.0 | terms-page |
| SFX, generated | jsfxr (sfxr.me), Bfxr (bfxr.net), ChipTone (sfbgames.itch.io/chiptone) — in-browser, no account; ChipTone output is explicitly CC0 | n/a / CC0 | live |
| SFX, recorded | Sonniss GDC bundles (direct download); OpenGameArt audio | royalty-free / per-file | end-to-end / live |
| Music | Incompetech (CC-BY 4.0, Kevin MacLeod's catalogue, attribution format on his licence page); OpenGameArt music (per-track CC0/CC-BY); Free Music Archive (check per track, some NC) | CC-BY / per-track | terms-page |
| Fonts | Google Fonts; The League of Moveable Type (OFL, no account); Font Squirrel (did not respond to automated fetch when last checked — browser fallback) | open licences | terms-page / live |
| UI icons (menus, settings) | Lucide, Heroicons, Phosphor — one set, never mixed | open | unverified this pass (npm-distributed, low risk) |
| VFX and particles | Kenney particle pack; engine particle systems fed with the texture sources above | CC0 | terms-page |
| Photography and footage | Unsplash, Pexels; Coverr ("no sign-up needed" in their own words) | open | Coverr terms-page; Unsplash/Pexels unverified this pass |

## Licence rules

Prefer CC0 so licensing never blocks shipping. CC-BY is fine — the credits screen is where attribution lives. Avoid NC-licensed anything (ccMixter is NC-heavy and was removed for it; much Shadertoy code is CC-BY-NC and cannot ship commercially). Avoid "free" assets with no stated licence at all.

## Removed on verification — do not re-add without re-checking

- **FreePD** — permanently closed (confirmed dead 16 Aug 2026)
- **ccMixter** — NC-licensed core
- **Texture Ninja** — JS-only page, unverifiable
- **Pixabay audio** — download gating unclear
