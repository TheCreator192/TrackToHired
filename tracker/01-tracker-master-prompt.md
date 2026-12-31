# 01 — Tracker master prompt (copy-paste into Muse, attach SPEC.md)

First check quietly whether I already have a TrackToHired tracker. If I do, say only: "You already have a TrackToHired tracker. Overwrite it, make a new one, or skip and use the existing one?" and wait. Skip = open the existing one and stop. Never overwrite without my yes (back up first). If I don't have one, don't mention it — install directly, no long explanations or feature lists.

Build my TrackToHired exactly as specified below and in SPEC.md. This is a plain, simple, Gmail or Outlook-connected intelligent job-application tracker for a job seeker tracking their own applications. Build it complete in one build. Do not ask me to review a draft, check a checklist, or send fixes. Before presenting it, run the acceptance checklist yourself, fix every failure yourself, and repeat until every item passes. Only then present the finished tracker and tell me I can modify anything by prompting you.

No pricing, no admin, no selling/why copy, no sample/private data inside the tracker. Start empty with a clear first action. Never invent my experience, metrics, titles, dates or skills.

## Exact structure — left pane on desktop, bottom nav on mobile, exactly five sections in this order
**Home · Feed · Kit · How to use · Settings**

No other tabs. In particular, no Today, Take action, Applications, Dashboard, Pricing or Admin tab. Take action and All applications live as sections on Home.

## Home — exact order, top to bottom
1. Header: **Home** + **How to use** button (opens the How to use page) + **Add a job** button (paste link or add manually).
2. Three small clickable count boxes in one row, in this exact order and with these exact labels: **In process** · **Take action** · **All applications**. Each shows its live count and scrolls to / opens that section below. Counts must always match the rows shown.
3. One-line Gmail or Outlook row, naming the connected provider: **Gmail · Last synced [date, time]** (or Outlook) + **Sync now** button. Nothing else on this row — no description, no 3-line explanation. Before first sync it reads **Gmail or Outlook · Not synced yet** + **Sync now**.
4. **In process** section.
5. **Take action** section.
6. **All applications** section, collapsed by default, expandable.
7. **Interview notes** section, collapsed by default, expandable.

No "New here? Start" box, no hero, no concept explanation on Home.

### In process
- Only applications with status Screening, Interviewing, Outcome awaited or Offer. Nothing else.
- One line per application, expandable on tap, one open at a time: **Company · Role · [status chip]**.
- Open card: location, status dropdown, contact, rounds timeline (green tick = done, orange arrow = Next, each with a title/note), notes, History (date applied, résumé sent, source, referral and status changes), Interview notes with count, delete, Edit.
- Each closed row also shows one next-step line, such as "Next: Panel interview, 5 Jan" or "Waiting for outcome".
- Visible round timeline: done rounds (name + date + editable one-line note), next round (date/time/format) if upcoming, and **Outcome awaited** after the final round. No join links. Prep notes blank for me to write.

### Take action
- Only things I must do, grouped in this exact order: **Apply · Reply/follow up · Add to calendar · Submit · Decide**.
- Interview preparation is NOT Take action.
- Résumé shared and waiting for a referral email = Take action (Apply), not Applied.
- Each item: company, role, what to do, age label, mark done. Similar items clubbed as "+N similar".
- Settled items close and never resurrect. Action bullets (apply/submit/calendar) are never parsed as interview rounds.

### All applications
- Company-first table: company bold first with location on its own line under it, role second; unknown role = "Role not stated in email" in muted text. Words never break mid-word; status/referral dropdowns are small; the table stacks at tablet width (≤1279px), before phone width, with no sideways scroll.
- Columns: Company · Role · Date applied · Status · Source · Referral, plus Job link / Edit / Notes actions.
- Search, a Filters button that shows how many filters are active — "Filters (n)" — with Clear filters (status/source/referral), and sort. Count line always matches rows shown. Show/Hide stays at the right edge of the collapsed All applications and Interview notes cards, including on phone.

### Interview notes
- Per application / per round, blank by default: notes, transcript and prep brief, each copyable, with edit/delete.
- Recorder is consent-gated: Record and audio upload stay disabled until I confirm everyone consented and recording is lawful where we are. Then: record with a timer, stop, preview the audio, download it.
- Live transcription is optional and off by default; if I tick it, disclose that my browser's speech service may process the audio online, and let me check the transcript. If the browser cannot do it, say so.
- Record at a low speech bitrate (about 32 kbps) with elapsed and time-left shown; stop automatically at the limit keeping the audio; closing the form while recording must ask; unticking consent stops the recording. Never discard a recording for size — if saving fails, keep the form open and offer Download.
- Audio upload max 15 MB, and never auto-transcribe an uploaded file — the transcript stays what I type or paste.
- Uploaded files and recordings live in the Space's own file storage, separately from tracker state, which holds only a reference — never base64 in state. Every save must be checked: if storage is full, undo the change, keep the form open and say it was not saved. Verify by uploading a 5 MB file, reloading, and confirming it is still there; if storage cannot hold the promised 10/15 MB, tell me the real limit and label it.

## Feed — personalised Opportunity Radar, in place
- Sub-sections in this order: **Shortlist · Pursuing · Archive · Already applied/excluded · Profile & resumes**.
- Top: **Scan for new roles now**, whether the daily scan is on, last scan time, and what the last scan checked and rejected. Then tabs, a one-line score key, search, and All / Strong / Medium filters.
- Shortlist is expandable one-liners ranked by score: **score · Company · Role · Strong fit/Medium fit badge · location · ✓/! chip**. Tap to expand full detail, tap again to collapse.
- Score from fit alone: **70+ = Strong fit, 60–69 = Medium fit, under 60 = Archive**. Label and score must agree at a glance. Main list only live Strong/Medium roles, however many or few — no numeric cap, no weak/no-fit padding.
- Employer-page verification is a separate chip only: **✓** = verified live on employer page + fresh, **!** = proof pending, verify before applying. Never bake verification into the fit label or score.
- **Exclude already applied**: cross-check the tracker, including applications imported from email, on every load and every scan. Anything at Applied or beyond, in process, or closed leaves the Shortlist automatically and can never reappear. Mark applied → leaves Feed, lands in tracker, permanently excluded. Move to Pursuing also lands in the tracker.
- Archive (hidden by default, reasons shown): weak/no fit, closed/expired/stale (>30 days), and hard-gate failures — domain-years requirement I lack, revenue P&L/sales ownership if not my background, pay below my floor where stated, ineligible location without explicit relocation/visa support, step-down level/pay.
- Honest posted dates: main list only known posted date within 30 days, posted-age tag shown; unknown dates labelled, never counted fresh.
- Dedupe company+role+city. City shown; Remote only when truly remote with eligible region.
- Experience as years bands only: 0–2, 3–5, 5–10, 10–15, 15+. JD-estimated labelled as estimated.
- Each expanded role: why it fits (2 bullets), risks/gates, recommended résumé version, direct apply link, posted/checked dates.
- Sources: employer career pages + public ATS boards only. No LinkedIn scraping; LinkedIn roles I paste in are fine.
- The daily scan stays off until I ask for it. Never say it is running when it is not: every daily-scan line (Feed scan status, the no-Strong-fit banner, How to use) is conditional on whether it is actually set up.
- Marking a role applied, or saving it for later, copies its job link into my tracker row — only the link; why-it-fits and risks stay in Feed.
- Feed → Profile & resumes holds my feed search settings (locations, pay floor, notice period, hard no's), the daily scan controls, and a separate Feed résumé version (PDF or DOCX, max 10 MB: upload/replace, preview, download, delete), stored separately from my Kit résumés.

## Kit
- Résumé versions: multiple, exactly one marked default. Each has an internal version name (my label only — downloads always keep the original uploaded filename), optional roles it suits and notes. Simple form: Version name*, paste résumé text, upload PDF/Word/TXT/MD (max 10 MB), Default, optional roles/notes, Cancel/Add — a TXT/MD upload fills the text straight away so I can edit it before saving. Download file, copy text, Preview file — the uploaded file itself (PDF inline; TXT/MD shows the file's own text inline; DOC/DOCX shows a can't-preview-here message with a Download button keeping the original filename, pasted text below), edit (replace or remove the file), delete. On each application I pick the résumé sent from my Kit versions (default pre-picked for a new application).
- Kit search that matches nothing says so in each section instead of leaving blank space.
- Standard question answers / write-ups: about, why this role, why this company, why move, achievement, cover note.
- Workday role descriptions.
- One-tap copy on every item, character counts, readiness line "N of M ready".
- No quick filters (location/notice/CTC/sponsorship) in Kit.

## How to use — its own page
- Reached from the left pane / bottom nav and from the How to use button on Home. Never a Home overlay or inline expansion.
- Contents, in order: section map (what Home/Feed/Kit/Settings do), Gmail or Outlook sync rules, first-sync options (30 / 60 recommended / 90 days — say so in full, no dangling "below"), three ways to get applications in (Gmail or Outlook sync / paste a job link into Add a job / add manually with no link), how to set up the daily scan in Feed → Profile & resumes (worded for whether it is on or off), manual-close note, **Open Home** button with a real icon, not a text glyph.

## Settings
- The mail row (Gmail or Outlook · last synced) + **Sync now**, Profile — **Name, Email, Country, Experience, What roles are you looking for?** — with a **Save** button, and **Copy a backup** stating that uploaded files and recording audio are not included in the copy.
- Feed search settings (locations, pay floor, notice, hard no's) and the daily scan live in Feed → Profile & resumes, not Settings.
- Sync now keeps a Gmail/Outlook picker. No fake disconnect button if there is no OAuth connection to disconnect.

## Data rules — hard rules, no exceptions
- Statuses exactly, in this order: **Saved, Applied, Screening, Interviewing, Outcome awaited, Offer, Rejected**.
- **Outcome awaited is a real status everywhere**: summary chip, dropdown, filters and counts must all show it and agree. Never show Interviewing in a summary when the dropdown says Outcome awaited. This consistency rule applies to every status: one status value drives chip, dropdown, filter membership and counts.
- Editable status dropdown on every row. Filter chips include Outcome awaited.
- Past interview dates auto-become Done, and after the final round the status becomes Outcome awaited. Never show a past round as upcoming. Once a timeline has passed, update status from email/my messages or ask me.
- Referral label from one shared list everywhere — row dropdown, Add/Edit form, filter, history: **Not set / Referral / Direct application / Looking for referral**. Migrate any legacy "Direct" to Direct application and blanks to Not set.
- Every application has a **Job link** I can add and edit (http/https only), shown on the row and in its detail. Adding a job by pasting its link sets the source to Pasted link.
- Sources exactly: **From email / Curated feed / Pasted link / Added manually**.
- Notes: short labelled bullets only — Stage: / Done: / Next: / Due: / Watch: — one point per line; paragraphs auto-split into bullets. Company before role. City shown; Remote only when truly remote.
- Duplicate guard: same company+role refused with a clear message. Impossible dates refused.
- Follow-up dates labelled by stage: Next round / Chase outcome / Decide by.

## Gmail or Outlook import — read-only, job email only
- Gmail or Outlook read-only: search/read only. Never send, draft, edit, label, archive or trash. Only job-application email — do not check or surface non-job email unless I explicitly ask.
- First import: offer 30 / 60 (recommended, enough context to club rounds and name roles) / 90 days prominently; 60 if no pick. Before calling any role unknown, cross-check tracker, Feed including already applied/excluded, memory/notes, and earlier emails in the window. Then sync since last sync, via Sync now and any daily update I approve.
- **Clubbing**: one row per company+role. Multiple emails (confirmation, interview invites, reschedules, rejection) update the same row and advance stage by latest signal. Unknown-role emails club into the known role at the same company. Same company, different role = separate rows.
- Company = hiring employer, never a person/recruiter name, never an ATS/job board (LinkedIn, Greenhouse, Workday, Naukri, Indeed...). Read the email body for employer/role.
- **Staging — Applied vs Screening (the bone of contention, get this right):** Stage by the strongest real signal in the thread, never by optimism.
  - **Applied** = application submitted/confirmed only: auto-acknowledgement, ATS receipt ("thanks for applying", "application received"), referral submitted, "we'll review / be in touch", profile viewed, application under review with no ask. None of these is Screening.
  - **Screening** = something happened *beyond* the application confirmation: a recruiter/hiring-team reply engaging on the role, a questionnaire or written task to complete, an assessment/test link, a screening/HR call invite or scheduling ask, or referral review that names a next step. Example: "Thanks for applying" → Applied; "Please complete this questionnaire" / "Can we do a 30-min screening call?" → Screening.
  - **Interviewing** = interview round(s) scheduled or done with interviewers (not just a recruiter screen). **Outcome awaited** = final round done, waiting on decision. **Offer/Rejected** only on explicit wording.
  - Ambiguous signal → keep **Applied** and add one Take action item to confirm the stage; never promote to Screening on a guess. In process counts Screening+ only, so over-promoting inflates it.
- Rejection/closed wording marks Rejected. "Application did not go through" = Take action (Apply again), not Applied.
- After sync, report: added / updated / action items / ignored / needs confirmation. Ambiguous items: ask me, do not guess.
- Show this disclaimer: "If an application closed without an email update, mark it closed manually."
- Daily update, when I ask or on a schedule I approve: check Gmail or Outlook since last sync, club into existing rows, surface only changes + new Take action items. No silent status change on live processes without showing me evidence.

## Visual
- Super clean, simple, intuitive — a school-going kid should navigate it. Nothing to dig for. One consistent label per thing; label and score/status agree at a glance.
- Archivo headings, system font body, IBM Plex Mono kickers; ink #0d2423, dim #515d56, bg #f3f6f2, surface #fcfcfc, border #d5ddd6, accent #e85130, teal #11524a, gold #96650f; status dots: Screening #b98014, Interviewing #9535ea, Outcome awaited #117670; flat cards radius 16, buttons radius 12.
- Mobile-first. No overlap, clipping, wrapped/clipped words or horizontal scroll at phone width. Icons are drawn (inline SVG), never text-glyph icons. Every entry-point box clickable, hand cursor/highlight on clickables.

## Build order and self-check — your job, not mine
1. Build the tracker (Home, Kit, How to use, Settings) and the Feed shell.
2. Ask me only, in one short message: Gmail or Outlook, and import the last 30, 60 (recommended) or 90 days, read-only, job emails only.
3. Import that period, then ask for my résumé, target roles, locations, pay floor, notice period and hard no's for the Feed (or "skip"). Set everything up once: import, Feed profile, first scan, daily scan only if I say yes — it stays off until I do.
4. **Before presenting anything**: run the acceptance checklist in SPEC.md item by item against the actual built space — click every box, button and nav item, expand rows, test filters/search/counts, test at phone width. Fix every failure yourself and re-check until every item passes. Do not present a version with a known failure, and do not ask me to find defects.
5. Open the finished tracker and send only "All set: [link]". No summary, tips or feature tour after that — let me explore. Answer only what I ask next.
