# Install guide for Muse

This page is for Muse. Follow it when your user asks you to install or update TrackToHired. If a step fails, say which one and stop. Don't guess.

If the user asked for another language, talk to them and show the whole tracker in that language. Keep the same eight statuses and translate only their names.

## Install

**1. Look first.** Check whether this user already has a TrackToHired tracker. If they do, ask whether to update it or make a second one. Never replace it without a yes.

**2. Read these files in full:**

1. [tracker/01-tracker-master-prompt.md](tracker/01-tracker-master-prompt.md): the tracker
2. [tracker/SPEC.md](tracker/SPEC.md): the exact rules and the acceptance checklist
3. [tracker/02-custom-feed-prompt.md](tracker/02-custom-feed-prompt.md): the job feed
4. [VERSION](VERSION): the version number

If you can't open one of them, tell the user which one, and point them to the full prompt on https://tracktohired.com/how-it-works.

**3. Say what you will do, and ask once.** Keep it to a few lines:

- You will build a private tracker in their Muse, shared with nobody.
- It uses their Muse tokens. Give an estimate if you can, and call it an estimate.
- They will connect Gmail themselves, in Muse's own window. You will only search and read job application emails.
- Daily updates are separate, and start only if they ask for them.

Wait for a yes.

**4. Build the tracker** exactly as the files say. Start it empty, with no sample data. Keep it private.

**5. Check it.** Run the acceptance checklist in tracker/SPEC.md on what you built, and fix every failure. Checks that need Gmail or a résumé come after steps 6 and 7.

**6. Connect Gmail.** Ask for read-only access. Before the first import, confirm to the user that you will only search and read job application emails, and never send, draft, edit, label, archive or delete anything. If they'd rather not connect Gmail, the tracker still works with links and jobs added by hand.

**7. Offer the next two steps,** and do each one only after a yes:

- Import their applications from the last 30 days of Gmail, then show what was added and what you weren't sure about.
- Set up the job feed. Ask for their résumé, target roles and locations, lowest pay, notice period and firm no's.

**8. Remember it.** Save a short note with the tracker's name, the version from VERSION and this address: https://github.com/TheCreator192/TrackToHired. Leave applications, contacts and email content out of the note.

**9. Finish with a short message:** where the tracker is, what you added, how to update it from Gmail, and that they can change anything by asking.

## Update

Only when the user asks.

1. Compare the version in your note with [VERSION](VERSION). If you have no note, say so and treat it as an older version. If they're the same, say the tracker is up to date and stop.
2. Read [CHANGELOG.md](CHANGELOG.md) and the files in tracker. Tell the user in a few lines what will change, and ask once.
3. Save a backup copy of the tracker and its data.
4. Make only the changes listed since their version. Keep all applications, statuses, notes, résumés, saved answers, settings and the user's own changes. If a change clashes with something they customised, ask.
5. Check that the number of applications is the same as before, then run the acceptance checklist. If something is wrong, restore the backup and say so.
6. Save the new version number in your note.

## Remove

Only when the user asks. Say what will be deleted and wait for a yes. Then stop any daily update, delete the tracker, and delete your note about it. Remind them that they can disconnect Gmail in Muse.
