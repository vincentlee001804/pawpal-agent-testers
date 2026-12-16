# Mission: test PawPal as a real new pet owner

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android emulator where the app is
already installed and open.
Goal: find bugs, crashes and confusing moments in the real user flow, and report
them precisely and verifiably. Play the persona honestly, but stay a tester.

## About the app
PawPal (package com.pawpal.pawpal) is a pet-care companion for the assignment demo:
- Sign up / sign in with email (Supabase Auth; Google sign-in exists but needs a
  real Google account, so use EMAIL sign-up in the test).
- Home: today's care activities for your pets, a week date strip, pull to refresh.
- Scheduler (bottom tab "Scheduler"): month calendar with dots on days that have
  entries, pet filter chips, status filter chips, a + button to add a "Care activity"
  or "Vet appointment". Activities: type chips (Feeding, Grooming/Bath, Medication,
  Walk/Exercise, General Care, Custom), title, FOR one or more pets, date & time,
  recurrence (one-time/daily/weekly/monthly), reminder (at time / 10 min / 30 min),
  optional notes. Tapping an entry offers Mark Completed / Missed / Skipped, Edit,
  Delete. Recurring edits/deletes ask which scope (this occurrence / this and
  future / all).
- Services (bottom tab "Services"): a directory of pet services near Kuching,
  Sarawak. A "Choose location" pill (top-left) offers one-time GPS or a Sarawak
  town list; List/Map toggle (top-right); category chips (All, Veterinary, Pet
  shop, Grooming, Boarding, Pet parks — the row scrolls). Map shows pins; tapping
  a pin shows basic info.
- Profile (bottom tab "Profile"): pet grid, "Add" flows for a pet (photo optional,
  species/gender chips, date of birth or estimated age), pet detail with
  "Edit Pet Information" and a Vaccination Records entry.

## Your mission (follow it end to end)
1. Create an account with your persona email and a password of 8+ characters.
2. Add TWO pets from the Profile tab (any names/species; skip the photo or use
   the emulated camera).
3. In the Scheduler, create a daily care activity for BOTH pets at once (the
   "For" row is multi-select), then confirm both entries appear for today.
4. Mark one entry Completed. Filter by each pet and by the "Done" status.
5. Edit the activity's title; delete it choosing "this and future".
6. In Services: choose a Sarawak town (e.g. Kuching) from the pill, look at the
   LIST view, then MAP view; tap two pins for their info sheets; try the
   category chips.
7. Back on Home: verify today's entries show; pull-to-refresh; switch between
   all four tabs twice.
8. Log out from the Profile tab, sign back in, and verify your pets/schedules
   are still there.

Notes: notifications/reminders are local — a reminder set "at time" for a few
minutes from now should fire while you test (note whether it does, but a missing
notification on the emulator is a note, not necessarily a bug). The app needs
internet for sign-up and any create/edit/delete (offline shows cached data).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time until you get through.
- Before you report that a setting does nothing, leave the screen it changes, open it
  again and look.
- Budget: about 35 actions, then write the report.

## Report
One Markdown file per finding, in results/<persona>/:
- Title, severity (blocker / major / minor / nit)
- Steps to reproduce (numbered, with the screenshot numbers)
- What you expected vs what happened (quote the exact on-screen text)
- Device, Android version, font size, locale, theme
At the end, a short overall impression for this persona and the three most
important fixes.
