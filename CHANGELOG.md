# Changelog

## 2026-12-15 — Tweaked "Third Places, No Cover" angle (quick-picker + beyond libraries)

- **Project:** commonplace
- **Timestamp:** 2026-12-15
- **Headline:** Refined the third-places guide with a day-based quick picker and a non-library option.
- **Layman:** Updated the free-places post so it's easier to use: there's now a quick "pick based on your day" chooser near the top, plus a small "beyond libraries" note with a confirmed public civic-space backup (Markham Civic Centre) and a clear caveat that libraries remain the best no-cover spots.
- **Technical:**
  - `posts/third-places-no-cover-markham.json`: added a "Pick based on your day" route block (quick chooser) and a "Also worth knowing (beyond libraries)" section with a `venue` entry for Markham Civic Centre (101 Town Centre Blvd, Markham; Mon-Fri 8:30 AM-4:30 PM per markham.ca) and a note clarifying malls/cafes aren't truly no-cover. Softened lead to mention the civic backup.
  - `posts/index.json`: updated dek to reflect quick-picker + civic backup; bumped readMinutes to 8.
  - `sw.js`: bumped cache `commonplace-v21` -> `commonplace-v22` so clients fetch the revised post.
- **Verification:**
  - JSON validation: post/index parse; all block types supported (`route`, `venue`, `callout` etc.); index slug/file consistent.
  - Markham Civic Centre address/hours confirmed via markham.ca City Hall page.

## 2026-12-15 — Added "Third Places, No Cover" field guide (Markham/Richmond Hill)

- **Project:** commonplace
- **Timestamp:** 2026-12-15
- **Headline:** New field guide: free, no-cover places to sit, read, and work in Markham/Richmond Hill.
- **Layman:** Added a new blog post listing good free places to sit and get things done (or just read) around Markham and Richmond Hill — mainly libraries that welcome you without buying anything. Each spot includes the address, what it’s best for, and links to official hours.
- **Technical:**
  - Added `posts/third-places-no-cover-markham.json` (slug `third-places-no-cover-markham`, "Field Guide No. 07", 2026-12-15, 7 min read, tags Field Guide/Markham/Richmond Hill/Libraries/Work). 6 venues (Aaniin Library, Richmond Hill Central Library, Unionville Library, Richmond Green Library, Markham Village Library, Thornhill Community Centre Library) using existing block types (lead, p, callout, h2, stats, venue, checklist, divider, quote, sources).
  - Appended the post entry to `posts/index.json` (issue 07, published true).
  - Updated `sw.js`: bumped cache `commonplace-v20` -> `commonplace-v21` and precached the new post JSON.
  - Note: hours are intentionally not hardcoded (seasonal/holiday variance); post links to official MPL/RHPL hours/locations pages. Addresses verified against Markham Public Library (Bibliocommons locations) and RHPL locations pages.
- **Verification:**
  - JSON validation: post parses (21 blocks, all block types supported by `renderBlocks`); `posts/index.json` parses with 6 entries, no duplicate slug, and every index file path exists.
  - `sw.js` contains the new post filename and bumped version.

## 2026-12-15 — Removed "The 3-2-1 Backup" post (topic to be replaced)

- **Project:** commonplace
- **Timestamp:** 2026-12-15
- **Headline:** Removed the 3-2-1 backup post at user's request (wrong topic); will replace with a better-fit topic.
- **Layman:** I added a backup-how-to post, but you asked to change the topic, so I took that post back down. No replacement published yet.
- **Technical:**
  - Removed `posts/the-three-two-one-backup.json` and its entry from `posts/index.json`.
  - Updated `sw.js`: bumped cache to `commonplace-v20` and removed the post from the precache list.
- **Verification:** `posts/index.json` parses and references only existing post files (5 posts); the removed slug no longer appears in the index or service worker.

## 2026-12-08 — Cards: metadata back, summary removed

- Post cards now show the issue/date/read-time line and the title, without the summary paragraph. This is handled in the card renderer, so every existing and future post follows it automatically. Bumped `VERSION` to `commonplace-v17`.

## 2026-12-08 — Cleaner post cards

- Removed the issue/date/read-time metadata line from journal cards. Cards now show just the title, summary and read link. The change lives in the card renderer, so it applies to every existing and future post automatically. Bumped `VERSION` to `commonplace-v16`.

## 2026-12-08 — Non-sticky header

- Reverted the header to scroll away with the page instead of staying pinned to the top, and restored the original full **"Hide header"** button with the floating **"Show header"** control on every screen size.
- Returned in-page anchor offsets and the TOC to the normal page flow now that the header no longer overlays content. Bumped `VERSION` to `commonplace-v15`.

## 2026-12-08 — Vibrant theme + working reader controls + OpenDyslexic

- Rebuilt the visual theme: gradient-mesh background, glass sticky header with a logo mark, rounded card-based journal list, gradient hero, coloured course/venue cards, modern callouts, stats, routes and TOC. Light and dark palettes both updated.
- Fixed the header reader controls: font and text-size tools are now visible on every view, live in a sticky header, update the `Aa` preview and post excerpts, announce changes with a toast, and persist across reloads.
- Added **OpenDyslexic** as a fifth reading font (self-hosted WOFF2, precached), with extra letter/word spacing and line height when selected.
- Made in-page anchors aware of the sticky header: table-of-contents links, deep links and the active-section marker now offset by the live header height so headings are never hidden underneath it.
- Service worker now refreshes the page once when a new version takes control, and the CSS/JS URLs are versioned (`?v=14`) so a new theme loads on the first visit even when an older service worker cache is still present. Bumped `VERSION` to `commonplace-v14`.

## 2026-12-08 — Issue 06 (Kanopy Great Courses)

- Added **"Twenty Tickets, Four Courses: A Markham Guide to Kanopy's Great Courses"** (Field Guide No. 06). A 20-ticket monthly plan, a featured electronics/engineering track (Understanding Modern Electronics, Everyday Engineering, How to Program, structures, flight), a cooking track from the Culinary Institute of America (Cooking Basics, Everyday Gourmet, vegetables, spices, baking), the strongest courses in the other wings, and four ready-made four-course semesters.
- Registered it in `posts/index.json`, precached it in `sw.js`, and bumped `VERSION` to `commonplace-v9`. The journal now has six posts.

## 2026-12-08 — Issue 05 (sauna & cold plunge)

- Added **"Heat, Cold, Repeat: A Weekly Sauna & Cold-Plunge Guide to Markham and Richmond Hill"** (Field Guide No. 05). Seven rooms with drop-in prices, hours and facilities, an explicit answer to "will someone walk me through it?", a first-timer protocol, the unwritten etiquette and sources. The journal now has five posts.
- Extended the `venue` block renderer to accept a custom `facts` array, falling back to the original table fields for older posts, so non-pool guides can label their own facts.
- Registered it in `posts/index.json`, precached it in `sw.js`, and bumped `VERSION` to `commonplace-v7`.

## 2026-11-15 — Revert Issue 05 (posted to the wrong app)

- Removed the "Disney+ in 3D" post and its catalog entry. It was published here by mistake; the requested destination was the **notes-app** PWA on Vercel, where the list now lives as a synced note. Bumped `VERSION` to `commonplace-v6` so installed copies drop the old precache.

## 2026-11-12 — Simpler layout + hideable header

- Simplified the whole UI to a flat, text-first look: removed the body gradient, card borders/shadows, decorative cover art, stat strip, topics row, about strip, tag pills, chips and the big accent clap button. Post cards are now a plain ruled list; article blocks are separated by thin rules instead of boxes.
- The header is **no longer sticky** (`position: static`), so it scrolls away while reading a post.
- Added a **Hide header** control (or `H`) that removes the header entirely, plus a small floating **Show header** control (or `H` / `Esc`) to restore it. The choice is persisted with the other reader prefs.
- Adjusted TOC scroll offsets and scroll-spy thresholds for the non-fixed header.
- Bumped `sw.js` to `commonplace-v4` so the new shell is picked up immediately.

## 2026-11-12 — Issue 04

- Added **"The Quiet Download: What Your ISP Sees When a Server Does the Torrenting"** (How-to No. 04). A tech note comparing a direct BitTorrent download with a cloud box that torrents on your behalf and streams the finished file over HTTPS: what TLS hides, what the ISP still sees, the loopback hop behind a Cloudflare Tunnel, and the small serving details (URL decoding, Range support, partial-file guards) that make it work.
- Registered it in `posts/index.json`, precached it in `sw.js` (bumped `VERSION` to `commonplace-v3`), and added a matching optional row to `supabase/seed.sql`. The journal now has four posts.

## 2026-11-10 — Issues 02 & 03

- Added **"One Fare, End to End: A Slow Rider's Guide to the 501 Queen"** (City Notes No. 02) and **"How to Keep a Commonplace Book (and Why It's Worth the Trouble)"** (Essay No. 03). The journal now has three posts across three of its stated topics: a field guide, city notes and an essay/how-to.
- Registered both in `posts/index.json`, precached them in `sw.js` (bumped `VERSION` to `commonplace-v2`), and added matching optional rows to `supabase/seed.sql`.
- Gave each post a stable `issue` number used for its cover numeral (replacing the hardcoded `01`), made the homepage post count dynamic, and refreshed the stale "Issue 01" homepage copy so the site reads correctly with more than one issue.

## 2026-11-09 — Rebrand to Commonplace

- Reframed the site as a **general blog** (the pool-hall guide is just issue 01, not the theme) and renamed it **Commonplace** across the site, manifest, icons, repo (`ptonline33/commonplace`) and Vercel project.
- Live at https://commonplace-notes.vercel.app (the short `commonplace.vercel.app` was already taken); added it as a project-level production domain so every push updates it, and disabled deployment SSO protection for the public blog.
- Replaced the pool-specific 8-ball identity with a neutral "C." monogram and editorial cover art (issue numerals + rules).
- Replaced the Readalong dark-purple/tri-gradient look with a fresh **editorial light/dark theme**: warm paper or charcoal, a single oxide-red accent, Atkinson Hyperlegible for UI and Literata for display headings, thin rules and quiet cards.
- Added a system-aware light/dark appearance toggle in the header (persisted); simplified the reader tools to font choice + text size.
- Homepage now has general copy, general stats and a "What goes here" topics row instead of the pool-hall lineup.
- Kept all PWA, offline, Supabase and reader-control behaviour intact.

## 2026-11-09 — Issue 01

- Built the offline-first blog PWA and published **"Chalk, Cue & the 401: A Field Guide to the Best Pool Halls in the GTA"** — seven rooms (Corner Bank, Le Spot, Shoxs, VIP, Crooked Cue, Long Shot), honourable mentions, three pool crawls, etiquette, checklist, budget and sources.
- Added install prompt, manifest shortcuts, generated icons, service worker with full offline precache, reading progress, sticky TOC with scroll spy.
- Added reader controls: font family, reading theme and text size, all persisted.
- Added Supabase integration: `blog_posts` + `blog_reactions` schema with RLS, optional seed, Vercel serverless `/api/posts` and `/api/reactions` proxies, clap reactions with localStorage fallback.
- Created the GitHub repo and Vercel production deployment.
