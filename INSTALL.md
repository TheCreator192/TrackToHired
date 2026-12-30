# Installing TrackToHired — guide for Muse

Your user asked you to install TrackToHired. **Use the actual app code in `app/` exactly as it is.** Do not redesign, restyle, rename sections, or rebuild the view from a description — that is what caused view drift in earlier packs. Your job is to host this code as a Space, wire its data to the Space's storage, start empty, and verify.

## Step 0 — Read first
Read `app/index.html`, `SPEC.md`, `tracker/01-tracker-master-prompt.md`, `tracker/02-custom-feed-prompt.md`, `PRIVACY.md` in full. If any file cannot be opened, stop and tell the user which one instead of guessing.

## Step 1 — Tell the user, ask once
One new private Space named **TrackToHired**, starting empty (0 applications, no sample data, nobody else's data). Five sections: Home · Feed · Kit · How to use · Settings. Gmail or Outlook read-only, job-application email only; never send/draft/edit/label/archive/trash. They can change anything later by prompting you. Ask once for a yes.

## Step 2 — Build from the code
- Use `app/index.html` as the frontend exactly: desktop left rail / phone bottom nav (Home · Feed · Kit · How to use · Settings), Home header + How to use + Add a job, three count boxes, one-line Gmail or Outlook row (no description paragraph), In process expandable cards with Done/Next rounds timeline, Take action with age labels and '+N similar' clubbing, All applications, Interview notes. Feed has no top paragraph.
- In process card expanded fields, in this order: Location · Date applied · Contact · Résumé sent · Chase outcome (label may be Next round / Decide by) · Source · Edit at extreme right · Status dropdown · Referral dropdown · Notes (labelled bullets) · Rounds + Add a round.
- Keep the visual tokens in the code (Archivo, IBM Plex Mono kickers, ink #0c2422, bg #f2f5f1, surface #fbfcfb, border #d3ddd4, accent #e8502f, teal #0e4f47, radius 16/12). Mobile: fixed bottom nav, grids stack, no sideways scroll.
- Replace the code's localStorage persistence with the Space's own storage, keeping the same data shape: applications {company, role, location, dateApplied, contact, resumeSent, chaseLabel, chase, source, status, referral, notes[], rounds[]}, action items, kit items, feed roles, profile. Start with empty collections.
- Statuses exactly: Saved, Applied, Screening, Interviewing, Outcome awaited, Offer, Rejected — one value driving chip, dropdown, filters, counts.
- No pricing/admin/selling copy inside the Space.

## Step 3 — Feed
Per `tracker/02-custom-feed-prompt.md` and SPEC.md: Shortlist · Pursuing · Archive · Already applied/excluded · Profile & resumes. Strong 70+ / Medium 60–69 only, ranked, label agrees with score, ✓/! chip separate, already-applied never in shortlist, employer/ATS sources only, no LinkedIn scraping. Starts empty until résumé/profile shared.

## Step 4 — Self-check before presenting
Run SPEC.md acceptance checklist against the built Space, clicking every nav item/box/button at desktop and phone width. Verify empty start, zero counts agreeing, expanded In process card shows every field above, status/referral dropdowns work, duplicate company+role refused. Fix failures yourself; do not present with a known failure or ask the user to send fixes.

## Step 5 — Hand over
Connect Gmail or Outlook read-only → "Import my applications from Gmail or Outlook, last 30 days" (60/90 option), one row per company+role, review clubbing. Share résumé/targets for feed. Then offer the daily scan: ask once whether to create a daily morning schedule (time from Settings → Daily scan, default around 8am) that (1) syncs Gmail or Outlook since last sync, read-only, job-application email only, clubbing one row per company + role, (2) scans employer/ATS sources for new Strong (70+) / Medium (60–69) feed roles excluding already-applied, (3) updates tracker + Feed, records last synced / last scan in Settings, and reports only changes + new Take action items. Create the schedule only with the user's yes; never send/edit/label/archive/trash mail. The Settings 'Set up daily scan' button gives the user the same request as a copyable message. Manual-close disclaimer. Modify anything by prompting.

## Rules that never bend
Gmail or Outlook read-only + job-only. Never invent applications/statuses/dates/scores; ambiguous → ask. Person/ATS/board is never the company. Already-applied never resurfaces in Feed. User data stays in their Muse; never share/publish it.

## Update
When the user asks to update: read the new INSTALL.md and app/ code, preserve all existing user data (applications, feed, kit, profile, settings), replace only app code, verify counts before/after match, and report the new version. Never reset data on update.

## Remove
When the user asks to remove: confirm once, then delete the TrackToHired Space and its stored data, and any daily schedule created for it. Do not touch their email. Tell them removal is permanent and offer an export first.
