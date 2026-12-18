# Backstage v2: API + SPA Rebuild

## Context
The current Blade + Alpine app is treated as a proof of concept. It showed what people need (sign-up
sheets for jams, sets organised in advance, a shared list of standards), but it grew feature by
feature without a shared model. Pages poll the server and swap in HTML fragments
(`SessionCardFragment`, `resources/js/utils/sessionFragments.js`), concurrent editing is awkward, and
the navigation has about twelve destinations that overlap.

Goal: build Backstage v2 from a clean start, as a versioned JSON API in Laravel plus a React
single-page app, designed around one idea: **a sign-up sheet passed around a jam, except everyone
has it on their phone or tablet**. Existing data is imported; nobody re-registers or re-enters sets.

The product design lives in the "Backstage Design Brief" (Claude Doc). Progress is tracked in the
"Backstage SPA Migration" project plan artifact. AI rule changes are listed in
`.ai/roadmap/api-spa-migration-ai-rules-gap-analysis.md`.

## Core Model
Four core things, three links where the rules live. Everything else is built around them.

| Core | Notes |
| --- | --- |
| Person | An account or a **guest** (a name on a sheet with no account, claimable later). Deleted accounts are anonymised, not removed. |
| Song | One shared songbook. Standards are a flag on a song, with its usual parts. Replaces Jam Standards. |
| Jam | A date, a venue, sign-ups open or closed, a running order on the night. |
| Set | Belongs to a jam (or to no jam yet, when planned in advance). Has an owner and collaborators. |

| Link | Rules |
| --- | --- |
| Set song (set ↔ song) | Position, notes, who asked for it. |
| Slot (set song ↔ part ↔ person) | Free, taken, not taking names; one name per person per song; part conflicts. |
| Attendance (jam ↔ person) | Coming, then checked in at the door. |

Built around them: swaps and asks, "I can play this", standards suggestions, collaborators,
attachments, activity and notifications, settings.

## Target Architecture

### Hosting and auth
- One Laravel app serves both the API and the SPA shell on the same origin.
- Laravel Sanctum in SPA (stateful cookie) mode. Password and Socialite login carry over from v1.
- Guests get a device-bound guest session scoped to the jam they joined, which expires when the
  host closes that jam's session (no time-based fallback for now; revisit if hosts forget). They
  can read the sheet, put their own name down and take it off. Nothing else. Their names stay on
  the sheet after expiry and remain claimable.
- A guest becomes an account by giving an email address (verified by emailed link). The guest's
  slots and attendance move to the new account.

### API
- `/api/v1`, `auth:sanctum` (plus the guest guard where allowed).
- Thin controllers under `App\Http\Controllers\Api\V1`: authorize, validate (Form Request), call a
  domain action, return an Eloquent API Resource.
- One error format (Laravel's 422 shape) and one pagination envelope.
- **Abilities in responses.** Every resource the UI can act on includes server-computed `abilities`
  (`{"take": true, "ask": false, "rub_out": true}`). The SPA never re-derives permissions.
- Business rules live in domain actions, which also fire broadcast events.

### Concurrency and poor signal
- **Reads:** TanStack Query caches server state; realtime events invalidate query keys. Polling is
  the fallback when the socket is down.
- **Realtime:** Laravel Reverb + Echo. Small "changed" events on private channels per jam, set and
  person. Payloads are not applied directly.
- **Writes:** optimistic UI with small requests. Mutable resources carry a `version`; a stale write
  returns `409 Conflict` with the current state, and the UI says who got there first.
- **Offline:** writes made without signal queue on the device and replay in order when the
  connection returns. A quiet marker shows "Saving…" / "Offline"; a write that finally fails says
  which change it was. The last loaded sheet stays readable offline.

### Frontend stack
- React + TypeScript, TanStack Query, React Router or TanStack Router (choose in Phase 1).
- Radix + shadcn/ui on Tailwind 4, Heroicons. Colour tokens from the brief (amber action, sky you,
  emerald others, dark emerald live, purple gap for you, red error). Dark theme for live and door
  views.
- Types generated from the API: Scramble → OpenAPI → `openapi-typescript`.
- Tests: Pest for API and domain; Vitest + Testing Library for components; Pest browser tests for
  journeys and multi-user concurrency.

## Approved Dependencies
Approved on 2026-11-15. Agents may install these when the relevant phase needs them without asking
again. Anything not on this list still needs approval.

| Package | Ecosystem | Purpose | Phase |
| --- | --- | --- | --- |
| `laravel/sanctum` | Composer | SPA cookie authentication for `/api/v1` | 1 |
| `dedoc/scramble` | Composer (dev) | OpenAPI spec generated from controllers, requests and resources | 1 |
| `pestphp/pest-plugin-browser` | Composer (dev) | End-to-end and multi-user browser tests in Pest | 1 |
| `laravel/reverb` | Composer | Self-hosted WebSocket server for broadcasting | 3 |
| `react`, `react-dom` | npm | UI library | 1 |
| `typescript`, `@types/react`, `@types/react-dom`, `@vitejs/plugin-react` | npm (dev) | Type checking and JSX build | 1 |
| `@tanstack/react-query` | npm | Server-state cache, refetching, mutations | 1 |
| `react-router` (or `@tanstack/react-router`) | npm | Client-side routing; choose one in Phase 1 | 1 |
| Radix UI primitives + shadcn/ui (and its helpers: `class-variance-authority`, `clsx`, `tailwind-merge`) | npm | Accessible component building blocks styled with Tailwind | 1 |
| `@heroicons/react` | npm | Icon set | 1 |
| `openapi-typescript` (and optionally `openapi-fetch`) | npm (dev) | TypeScript types generated from the OpenAPI spec | 1 |
| `vitest`, `@testing-library/react`, `@testing-library/user-event`, `jsdom` | npm (dev) | Component tests | 1 |
| `laravel-echo`, `pusher-js` | npm | Client for Reverb channels | 3 |

The offline write queue is built on TanStack Query's paused mutations and persistence. If a
persistence package is needed (`@tanstack/query-sync-storage-persister` or similar), it needs
approval first.

## Data Migration
The importer is an Artisan command in v2 that reads the v1 database through a second, read-only
`legacy` connection. It never writes to v1.

### Mapping
| v1 tables | v2 | Notes |
| --- | --- | --- |
| `users`, `social_accounts` | Person | Password hashes and social logins carry over. |
| `songs` (one copy per set) | Song + Set song | Matched into one songbook entry (see Songbook matching). |
| `jam_standard_songs`, `jam_standard_slots` | Song (standard) + usual parts | Merged with the set songs. |
| `slots` incl. `manual_performer_name` | Slot | Written-in names become guests. |
| `slot_types`, `slot_type_conflicts` | Parts + conflict rules | The `name` enum becomes rows. |
| `jam_session_attendances`, `jam_session_sign_ins` | Attendance | One record per person per jam. |
| `jam_standard_user_slots` | "I can play this" | |
| `band_templates`, `band_template_slots` | Quick sets | |
| `slot_assignments`, `song_requests`, `jam_standard_song_requests` | Swaps, asks, standard suggestions | Pending items for upcoming jams; history to decide. |
| `attachments` | Attachments | Stored files copied too. |
| `jam_sessions`, `sets` | Jam, Set | Soft-deleted rows: import or purge, to decide. |
| `notifications`, `notices`, `notice_dismissals`, `notification_push_subscriptions` | Not imported | Push subscriptions are tied to the v1 origin and VAPID keys. |

### Songbook matching
One normaliser is shared by the import and the live songbook lookup:
- Case, punctuation, a leading "The", and "&" vs "and" are ignored.
- Version tags in brackets or after a dash are stripped: Remastered, Remaster YYYY, Live, Live at …,
  Radio Edit, Single Version, Mono, Stereo, Demo, Bonus Track, Deluxe. So "Enter Sandman
  (Live at Monsters of Rock 1992)" matches "Enter Sandman".
- "feat." credits are dropped from the artist.
- Exact normalised matches merge automatically. Near matches (edit distance or token overlap above a
  threshold) go to a review list.

### Process
1. **Idempotent runs.** A `legacy_imports` table maps each v1 table + id to its v2 record, so the
   command can run repeatedly and pick up where it left off.
2. **Dry run** (`--dry-run`): a report with counts in and out per table, unmapped rows, and the
   songbook review list.
3. **Review decisions** (merge, keep separate, fix title) are stored and reused on every later run.
4. **Rehearsal** on a copy of production until the report is clean, then spot checks: several
   people's histories and one complete past jam compared against v1.
5. **Cutover between jams:** v1 read-only, final import, domain switch, v1 URLs redirected to the
   matching v2 jam or set (shared links live in group chats).
6. v1 stays available read-only for a few weeks as a fallback.

Run the first dry run early (Phase 2): the size of the songbook review list affects the timeline.

## Phases

### Phase 0: Decisions
- ~~Approve new dependencies~~ Approved (2026-11-15).
- New repository for v2, or a clean app in this one.
- Location for domain logic (`app/Actions` vs `app/Services`).
- Settle the open questions in the design brief (guest claims, recycle bin import, request history).
- Feature inventory: every v1 feature marked keep, merge, rework or drop against the brief.
- Apply the AI rule changes from the gap analysis.

### Phase 1: Foundations
- Laravel 13 app, Sanctum, `/api/v1` group, rate limiting, `GET /api/v1/me`.
- API conventions in code: base resource, abilities helper, error and pagination shape, 409 handling.
- SPA shell, router, query client, auth bootstrap, the five places (Home, Sheets, My sets, Songbook,
  You).
- Design system from the brief: tokens, slot component, set card, person chip, badges, Undo toast,
  connection marker, confirmation for irreversible actions only.
- Test infrastructure (Pest API helpers, Pest browser plugin, Vitest) and type generation.

### Phase 2: Core model and import
- Migrations, models, factories and seeders for the core model and links.
- Songbook normaliser with unit tests drawn from real v1 titles.
- Importer with mapping table, dry-run report and review decisions. First dry run on a production
  copy.

### Phase 3: The sheet
- Jam sheet: sets, set songs, slots; sign up, take your name off, ask to swap, not taking names.
- Pencil-and-eraser editing: start a set, write a song (songbook → online → write in), add a part,
  rub out with Undo.
- Guests: join by link or QR code with only a name; access ends when the jam ends; create an
  account with an email address at any time (offered after the first song); claiming.
- Reverb realtime, 409 handling, offline write queue, connection marker.
- Pest browser tests with two users on the same sheet, including a simulated offline write.

### Phase 4: The other places
- Songbook: search, standards filter, "I can play this", suggest as a standard, admin merges.
- My sets (planned sets, quick sets), Home (your next jam, needs you, gaps for you, changes), You
  (profile, settings, directory, admin).

### Phase 5: On the night
- Live view (running order, now playing, you're up next) and host controls.
- Door view (check-in, write in a guest). Dark theme for both.

### Phase 6: Notifications
- Activity and notifications reworked from the v1 catalog to fit the sheet; web push from the SPA.

### Phase 7: Rehearsal and cutover
- Full import rehearsals, spot checks, redirect map from v1 URLs.
- "What's changed" welcome on first visit. Launch on an ordinary day between jams, since the app is
  used to organise sets before the night.
- v1 read-only, final import, switch, fallback period, then decommission v1.

## Working Rules
- v1 gets bug fixes only; new features go into v2.
- Domain rules live in actions, never in controllers or the SPA.
- Each slice ships with API feature tests, component tests for non-trivial UI, and at least one Pest
  browser journey.
- Every screen passes the brief's feature-fit test ("Where would this be on paper?").

## Risks
- **Songbook dedupe size:** a long review list delays cutover. Mitigated by an early dry run and
  saved review decisions.
- **Import gaps:** v1 data that doesn't fit the new model. Mitigated by the dry-run report and
  rehearsals on production copies.
- **Offline writes conflicting:** two queued changes to the same slot. The server's 409 decides; the
  device shows who got there first.
- **Scope creep:** every new idea goes through the feature-fit test before it is built.
- **Reverb hosting:** needs a long-running process alongside the app (confirmed available).
