# Changelog

## 1.3.2 — 2026-12-31

- Kit: preview the uploaded résumé file itself — **Preview file** on every version with an upload. PDF opens inline in the tracker, TXT/MD shows the uploaded file's own text (not only pasted text), and Word (DOC/DOCX) shows a clear can't-preview-here message with a Download button (any pasted text still shows below). The original filename is shown in the preview and kept on download; multiple versions, the default and the per-application picker from 1.3.1 are unchanged.

## 1.3.1 — 2026-12-31

- Kit résumé versions, finished: keep multiple versions, each with its own internal version name (your label only — downloads always keep the original filename, exactly as uploaded), optional roles it suits and notes, and one default (the first version is default until you pick another; deleting the default promotes the next). Simple Add/Edit form: Version name*, paste résumé text, upload PDF/Word/TXT/MD (max 10 MB), Default, optional roles/notes, Cancel/Add. A TXT/MD upload fills the résumé text straight away so you can check or edit it before saving, and saving never overwrites text you edited.
- Per-application résumé picker: Add/Edit application now picks the version sent from your Kit versions (default picked first for a new application), with a type-it-yourself fallback for a version not in Kit; older typed values are kept. Marking a Feed role applied records the recommended Kit version, or your default.

## 1.3.0 — 2026-12-30

- Compact scale matching the real tracker (14.5px base, hub boxes ~140px tall, smaller cards/nav/buttons) — boxes no longer look oversized next to the original. Click wiring hardened: each Home/Feed/Kit section renders independently so one bad row cannot kill the page, inline handlers no longer reference closure-local state directly (`setFitFilter`, `downloadFeedResume`), and INSTALL.md now requires Space installs to register handlers before first render and click-test with jobs present.
- Table buttons are no longer cut off on laptops, and long dropdown text fits.
- If a save goes over the network and fails late, a "Not saved yet" bar stays until it is saved, and an open page never overwrites newer data.
- Installing is quieter: Muse just installs, gives you the link and asks which email to connect.
- File upload and recording can each be switched off where a Space doesn't support them.
- Round-2 review fixes (data loss first): every save is now checked — if storage is full or blocked, the change is undone, the form stays open and the app says "Not saved" instead of pretending (add/edit/status/referral/rounds/actions/settings/feed/Kit/notes). Uploaded files and recording audio are stored separately from tracker `state` (IndexedDB in the standalone page; the Space's own file storage when installed — see INSTALL.md step 4), with only a reference in `state`, so the 10 MB résumé / 15 MB audio limits are no longer squeezed into one ~5 MB browser store; legacy in-state files are migrated, and if a file cannot be stored you are told and keep the file. Recording is 32 kbps speech (about an hour fits 15 MB), shows time left, stops by itself at the limit keeping the audio, and offers Download if saving fails; closing the form while recording asks first, and unticking consent stops the recording. Record/Stop/Remove no longer show together (`[hidden]` fix). Settings has "Copy a backup" again, stating files/audio are not included. README sample picture restored. Desktop table actions (Job link/Edit/Notes/delete) sit on one line.

- PR review fixes: one shared referral list (Not set / Referral / Direct application / Looking for referral, legacy "Direct" migrated); daily-scan wording conditional on it really being set up (Feed, banner, How to use); table location on its own line, no mid-word breaks, smaller dropdowns, stacks earlier; Job link on Add/Edit and copied from Feed (link only); How to use covers paste-a-link/manual adding and daily scan setup; Kit search no-match text; Filters (n) with Clear filters; Show/Hide pinned right on phone; drawn app icons instead of ⌂/✉.
- Kit résumés: upload PDF/DOC/DOCX/TXT/MD (max 10 MB) or paste text, with download/copy/preview/edit/delete. Feed → Profile & resumes: feed search settings, daily scan, and a separate Feed résumé version (PDF/DOCX). Interview notes: consent-gated recorder with timer/preview, optional disclosed live transcription, audio upload (max 15 MB, no auto-transcript), transcript and prep brief with copy/edit/delete. Settings matches the real tracker: mail row + Sync now, and Name/Email/Country/Experience/roles + Save.

- Visual match to the real tracker screenshots (recreation, not original source): collapsed All applications / Interview notes cards with counts and Show/Hide, All search/sort/Filters/Showing and table status/referral dropdowns with Posting/Edit/Notes/delete, Take action empty wording, Feed “Already applied / excluded” tab and daily-scan wording/banner, Kit readiness checklist/search/résumé cards, exact How to use cards with Gmail or Outlook wording.
- Deletes ask in-page (ask/askBox) for applications, actions, notes, Feed roles and Kit items — no browser confirm/alert popups.
- All v1.2.0 fixes retained: timezone-safe dates, Shortlist auto-cleanup (applied/under 60/over 30 days), forms ask before closing when typed, Sync Gmail/Outlook picker, empty start, one INSTALL.md copy-exactly with never-replace-without-yes.

## 1.2.0 — 2026-12-30
- Dates now work in every time zone. Before, dates were refused in India, Singapore, Japan and much of Europe.
- New look, matching the original tracker: menu icons, coloured status dots, live breakdowns, and an interview timeline with notes and history.
- Every job in process shows what happens next.
- Feed: search, Strong and Medium filters, and the last scan's results. Roles you've applied to, roles under 60 and roles older than 30 days leave the Shortlist by themselves.
- Forms ask before closing if you've typed something.
- Sync now lets you pick Gmail or Outlook.
- All applications: filter by source, and sort.
- Settings: copy a backup.
- One install guide and one copy of each tracker file.

## 1.1.1 — 2026-12-30
- Recreation fixes to match the real tracker (still a recreation, not the original Space source code, which cannot be exported).
- Mail row is one line only: "Gmail or Outlook · Last synced [date, time]" (or "Not synced yet") + Sync now, on Home and in Settings. No description paragraph.
- Rounds render as a Done/Next timeline (past-dated rounds show Done; Outcome awaited shown after the final round), with date + Done/Next when adding a round.
- Take action shows age labels (Today / Nd old / Due in Nd / Overdue Nd) and clubs similar items behind "+N similar".
- Feed has no top paragraph, matching the real tracker.
- Daily scan: Settings toggle + morning time + last scan, "Set up daily scan" message, and INSTALL.md instructs Muse to create the daily schedule (email sync + feed scan, read-only) with the user's approval.

## 1.1.0 — 2026-12-30
- Complete working recreation of the TrackToHired tracker in `app/` (a recreation, not the original Space source code, which cannot be exported).
- Everything works: add/open/edit/delete any application at any status, status changes update counts and lists immediately, search + filter All applications.
- Feed (Shortlist · Pursuing · Archive · Already applied/excluded · Profile & resumes), Kit (résumé versions + saved answers, copy), Settings (profile + email choice) all editable and saved.
- Gmail or Outlook, read-only; Sync now states exactly what to ask Muse.
- Starts empty, no personal data. Persistence survives close/reopen.
- One root `INSTALL.md` (with Update and Remove); prompts single copy in `tracker/`.

## 1.0.0
- First GitHub install pack.
