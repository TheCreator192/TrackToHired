# SPEC — plain Gmail or Outlook-connected tracker + personalised feed (attach with prompts)

Build exactly this. Before presenting, self-check the acceptance checklist below against the built space, fix every failure yourself, and repeat until every item passes. The user does not review drafts or send fixes.

## Sections — left pane / mobile bottom nav, exactly five, in this order
Home · Feed · Kit · How to use · Settings. No Today/Take action/Applications/Dashboard/Pricing/Admin tabs; Take action and All applications are sections on Home. No pricing/admin/selling/why copy inside the tracker.

## Home — exact order
1. Header: Home + How to use button (opens How to use page) + Add a job (paste link/manual).
2. Three clickable count boxes in one row: In process · Take action · All applications. Live counts, scroll to/open section, counts match rows.
3. One-line email row naming the connected provider: "Gmail · Last synced [date, time]" + Sync now only ("Gmail or Outlook · Not synced yet" before first sync). No description paragraph.
4. In process. 5. Take action. 6. All applications (collapsed/expandable). 7. Interview notes (collapsed/expandable).
No "New here? Start" box, no hero, no concept copy on Home.
- In process: Screening/Interviewing/Outcome awaited/Offer only; rows show Company · Role, a next-step line and a status pill with coloured dot, one open at a time; open card: location, status dropdown, contact, rounds timeline (green tick = done, orange arrow = Next, each with a title/note), notes, History (date applied, résumé sent, source, referral and status changes), Interview notes with count, delete, Edit; round timeline (Done rounds, next round, Outcome awaited after final); no join links; prep notes blank.
- Take action: Apply · Reply/follow up · Add to calendar · Submit · Decide only, fixed order; interview prep excluded; résumé-shared-waiting-referral = Take action not Applied; age labels; clubbed "+N similar"; mark done; settled items close, never resurrect; action bullets never parsed as rounds.
- All applications: company-first table (Company · Role · Date applied · Status · Source · Referral), location on its own line under the company, words never break mid-word, small status/referral dropdowns, table stacks at ≤1024px (before phone width) with no sideways scroll; search, Filters button showing active count "Filters (n)" with Clear filters (status/source/referral), sort; count line matches rows. Show/Hide stays at the right edge of the collapsed All applications / Interview notes cards, including on phone.
- Interview notes: per application/round, blank by default; notes + transcript + prep brief (each copyable), edit/delete. Recorder is consent-gated: Record and audio upload stay disabled until the user confirms everyone consented and recording is lawful; then MediaRecorder with timer, stop, audio preview, download. Optional live transcription is off by default, opt-in per recording, with disclosure that the browser speech service may process audio online; unavailable browsers say so. Audio upload max 15 MB and is never auto-transcribed. Oversize recordings/uploads refused.

## Feed (personalised Opportunity Radar, in place)
Sub-sections: Shortlist · Pursuing · Archive · Already applied/excluded · Profile & resumes. Top: Scan for new roles now, daily scan state, last scan time, what the last scan checked and rejected. Then tabs, score key, search, All/Strong/Medium filters. Shortlist expandable one-liners ranked by score: score · Company · Role · Strong fit/Medium fit badge · location · ✓/! chip. Score from fit alone: 70+ Strong fit, 60–69 Medium fit, under 60 Archive; label/score agree; live Strong/Medium only, no numeric cap, no weak padding. Verification chip separate: ✓ verified live+fresh, ! proof pending. Exclude applied/in-process/closed including email/tracker applications — cross-check tracker every load and every scan; applied roles never reappear; mark applied leaves Feed, lands in tracker, permanently excluded. Archive hidden by default with reasons: weak/no fit, closed/expired/stale >30d, hard gates (domain-years lacked, revenue P&L/sales if not background, pay below floor where stated, ineligible location without explicit relocation/visa, step-down level/pay). Honest posted dates ≤30d in main list with posted-age tag; unknown dates labelled. Dedupe company+role+city. City shown; Remote only truly remote. Years bands 0–2/3–5/5–10/10–15/15+, JD-estimated labelled. Expanded role: why it fits (2 bullets), risks/gates, recommended résumé version, direct apply link, posted/checked dates. Employer pages + public ATS only, no LinkedIn scraping. Scan now + daily scan. Daily-scan wording is conditional on settings.dailyScan everywhere (Feed scan line, no-Strong banner, How to use): off = say it is off and where to set it up, never claim it runs; on = say it is on with its time. Mark applied / Save for later copies the role's job link into the tracker row's link — only the link; why/risks stay in Feed.

## Kit
Résumé versions (multiple, one default): upload PDF/DOC/DOCX/TXT/MD max 10 MB, paste text, or both (TXT/MD upload also fills the text); download, copy text, preview (PDF inline, text inline, DOC/DOCX download-to-view), edit (replace/remove file), delete. Plus standard question answers/write-ups (about/why role/why company/why move/achievement/cover note) + Workday role descriptions. One-tap copy, readiness "N of M ready". Kit search with no matches says so per section instead of showing blank space. No quick filters.
Feed → Profile & resumes holds the feed search settings (locations, pay floor, notice period, hard no's), the daily scan controls, and a separate Feed résumé version store (PDF/DOCX max 10 MB, upload/replace/preview/download/delete) — separate from Kit résumés, which are listed there but stored in Kit. Uploaded files and recordings are stored in the tracker state (data URLs) so they persist with it; if storage is full, refuse and roll back rather than pretend to save.

## How to use (own page)
From left pane/bottom nav and Home button; never a Home overlay. Order: section map, Gmail or Outlook sync rules, first-sync options (30 days default, expandable to 60 or 90 days — stated in full, no dangling "below" pointer), three ways in (Gmail or Outlook sync / paste a job link into Add a job / add manually), daily scan setup line (Feed → Profile & resumes, conditional on settings.dailyScan), manual-close note, Open Home button.

## Settings
Exactly: mail row (provider · last synced) + Sync now, then Profile — Name, Email, Country, Experience, What roles — and Save. Nothing else: feed search settings and daily scan live in Feed → Profile & resumes. Sync now keeps the Gmail/Outlook picker. No fake disconnect if no OAuth connection exists.

## Data — hard rules
Statuses exactly: Saved, Applied, Screening, Interviewing, Outcome awaited, Offer, Rejected. One status value drives summary chip, dropdown, filter membership and counts — they must always agree; Outcome awaited is a real status in all four, never summarised as Interviewing. Status editable on every row; filter chips include Outcome awaited. Past rounds auto Done, final round passed → Outcome awaited; never show a past round as upcoming; update from email/messages or ask. Referral: one shared list everywhere (row dropdown, Add/Edit form, filter, history) — Not set / Referral / Direct application / Looking for referral; legacy "Direct" and blank values migrate to Direct application / Not set on load. Job link: Add/Edit field on every application (validated http/https, shown as Job link on the row and detail; legacy postingUrl migrates into link); adding by pasted link sets Source to Pasted link. Sources: From email / Curated feed / Pasted link / Added manually. Notes labelled bullets (Stage/Done/Next/Due/Watch), paragraphs auto-split. Duplicate company+role refused; impossible dates refused. Follow-up dates labelled Next round / Chase outcome / Decide by. Settled Take action items never resurrect.

## Gmail or Outlook
Read-only, job-application email only unless user explicitly asks otherwise; never send/draft/edit/label/archive/trash. First import 30 days (60/90 option), then since last sync. Club one row per company+role, latest signal advances stage, unknown role clubs into known role, same company different role separate. Company never person/ATS/board; read body for employer/role. Interviewing only explicit invite. Rejection marks Rejected. Failed delivery = Take action. Ambiguous → ask. Report added/updated/action items/ignored/needs confirmation. Manual-close disclaimer shown: "If an application closed without an email update, mark it closed manually."

## Visual
Archivo headings, system font body, IBM Plex Mono kickers; ink #0d2423, dim #515d56, bg #f3f6f2, surface #fcfcfc, border #d5ddd6, accent #e85130, teal #11524a, gold #96650f; status dots: Screening #b98014, Interviewing #9535ea, Outcome awaited #117670; flat cards radius 16, buttons radius 12. Mobile-first, no overlap/clipping/scroll-x at phone width. App icons are inline SVG (home, mail, note…), never text-glyph icons. One consistent label per thing. Every entry-point box clickable.

## Acceptance checklist — Muse must self-check and fix before presenting
Run every item against the actual built space, clicking every box/button/nav item and testing at phone width. Fix failures yourself and re-check until all pass. Do not present with a known failure.
- [ ] Exactly five sections in order: Home · Feed · Kit · How to use · Settings; Home is the tracker; no extra tabs
- [ ] Home order exact: header, three boxes, Gmail or Outlook one-liner, In process, Take action, All applications, Interview notes; no "New here" box or concept copy
- [ ] Three Home boxes clickable; counts match section rows
- [ ] Gmail or Outlook row shows last synced + Sync now only, no description
- [ ] In process only Screening/Interviewing/Outcome awaited/Offer; rows expand one at a time; round timeline visible
- [ ] Outcome awaited (and every status) agrees in chip, dropdown, filters and counts; filter chips include Outcome awaited
- [ ] Past rounds show Done / Outcome awaited, never upcoming
- [ ] Take action categories exact and in order; no interview-prep items; settled items do not resurrect
- [ ] All applications company-first; search/status/source filters and sort work; counts consistent; no sideways scroll on phone
- [ ] Status + referral editable on row from the one shared list (Not set / Referral / Direct application / Looking for referral; legacy Direct migrated); duplicate company+role refused; impossible dates refused
- [ ] Job link addable/editable, shown on row + detail; Feed → tracker copies the link only
- [ ] Filters button shows active count and Clear filters resets status/source/referral
- [ ] Table: location own line, no mid-word breaks, small dropdowns, stacks ≤1024px; Show/Hide at right edge on phone
- [ ] Notes are labelled bullets; paragraphs split into bullets
- [ ] Feed: Shortlist Strong (70+)/Medium (60–69) only, ranked, expandable one-liners, label/score agree, ✓/! chip separate, no cap
- [ ] Feed excludes applied/in-process/closed including email-imported applications, on load and scan; mark applied removes, adds to tracker, permanently excludes
- [ ] Archive hidden by default with reasons; hard gates, closed/stale and weak fit archived; posted dates honest ≤30d in main list
- [ ] Kit: résumé upload PDF/DOC/DOCX/TXT/MD ≤10 MB or paste, download/copy/preview/edit/delete, one default; standard answers + Workday descriptions; search no-match text; no quick filters
- [ ] Feed Profile: search settings + daily scan + separate Feed résumé (PDF/DOCX ≤10 MB) upload/preview/download/delete; Settings is mail row + Sync and Name/Email/Country/Experience/roles + Save only
- [ ] Interview notes: consent gate blocks record/upload until ticked; recorder timer/preview; live transcription opt-in with disclosure; audio upload ≤15 MB with no auto-transcript; transcript/prep brief copy/edit/delete
- [ ] Daily scan text conditional on settings.dailyScan in Feed, banner and How to use; How covers paste-link/manual and daily scan setup, 60/90 stated in full
- [ ] How to use is its own page from nav and Home button; Settings has profile + Gmail or Outlook sync, no fake disconnect
- [ ] Gmail or Outlook import clubs duplicates into one row per company+role, reports added/updated/action/ignored/needs-confirmation, read-only + job-only respected
- [ ] Phone width clean: no overlap/clipping/horizontal scroll; no dead boxes; no pricing/admin/selling copy
