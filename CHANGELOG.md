# Changelog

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
