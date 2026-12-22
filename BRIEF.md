# Ramadan Planner – build brief

Output for this repo: `index.html` (the whole app, one self-contained page) and `GUIDE.md`
(short guide, choices made, test results, honest list of anything unfinished).

Build a complete, polished Ramadan Planner web app. Work through all phases in order.

=== MY DETAILS ===
City: Karachi (other major Pakistani cities selectable)
Languages: English and Urdu (right-to-left)
Ramadan start: 8 February 2027 (estimate, editable after moon sighting)
Users: my family, mostly on Android phones
Style: calm, modern, deep green and warm gold, light and dark mode

=== RULES ===
- I will be away. Do not ask questions. Make sensible choices, list them.
- One self-contained web page. No login, ads or paid services.
- Save data in the browser. Include backup, restore and reset.
- Never write Quran verses, hadith or duas from memory. Leave a labelled space for me to add verified text.
- Do not give religious rulings. Where opinions differ, offer a setting.
- Test each phase and fix errors before moving on.

=== PHASE 1: SETUP AND DESIGN ===
- Welcome flow: name, city, language, start date, Quran target
- Bottom menu: Today, Goals, Meals, Quran, More
- Large tap areas, readable text, clear Urdu font, adjustable text size
- Up to 6 profiles on one device, each with separate progress
- Child profile with simple goals and stars

=== PHASE 2: TODAY SCREEN ===
- Ramadan day, Islamic and normal date, current ashra
- Sehri and Iftar times with a live countdown
- All five prayer times: Karachi method, Hanafi or Shafi Asr setting
- Manual minute adjustment for each time
- Today's goals, meals, Quran target and progress ring
- Countdown to Ramadan before it begins, Eid message after it ends
- Note to confirm times with the local mosque

=== PHASE 3: GOALS AND WORSHIP ===
- Five prayers: on time, late, missed, in congregation
- Taraweeh: 8, 20 or custom rakats
- Dhikr counter with custom targets
- Custom goals: daily, weekly or one time
- Fast status: completed, missed, excused, with private notes
- Make-up fast counter that continues after Ramadan
- Daily reflection and gratitude journal

=== PHASE 4: MEALS AND GROCERIES ===
- 30 Sehri and 30 Iftar plans with limited repetition
- Affordable Pakistani food, with lighter choices to balance fried items
- Each meal: ingredients, quantities, steps, cooking time
- Filters: vegetarian, quick, budget, child-friendly
- Swap, edit, favourite and add my own recipes
- Quantities adjust to family size
- Weekly grocery list by category, with checkboxes, prices and total
- Iftar guest planner and a water tracker between Iftar and Sehri

=== PHASE 5: QURAN TRACKER ===
- 1, 2, 3 or custom completions, tracked by juz, surah or page
- Adjustable total pages, because printed editions differ
- Split the daily target across the five prayers
- Recalculate kindly if I fall behind or read ahead
- Bookmark, reading log, notes and estimated finish date
- Check surah names and juz boundaries against a reliable source

=== PHASE 6: LAST TEN NIGHTS, CHARITY AND EID ===
- Special plan for the last ten nights, with odd nights highlighted
- Itikaf checklist and personal dua list in my own words
- Charity log with a monthly target
- Zakat estimate: I enter assets, debts and the current nisab value. Show the calculation and advise confirming with a scholar
- Eid checklist: clothes, gifts, Eidi budget, food, Fitrana

=== PHASE 7: PROGRESS ===
- 30-day calendar: tap any day to view or edit it
- Charts for prayers, fasting, Quran and goals
- Streaks, gentle badges and a weekly summary
- End-of-Ramadan report that prints cleanly
- Encouraging wording only. Never shame missed or excused days

=== PHASE 8: TESTING ===
- Small phone, tablet and desktop, in light and dark mode
- Every screen in English and Urdu, with no cut-off text
- Reload, backup, restore, profile switching and empty screens
- Day change at midnight, 29 and 30 days, changed start date
- Compare prayer times with a trusted timetable for 3 dates

=== PHASE 9: DELIVERY ===
Send the working app, a short guide, choices made, test results and an honest list of anything unfinished.

PRIORITY if time or usage runs short: 1, 2, 3, 5, 4, 7, 6.
Always complete Phases 8 and 9 for whatever was built.


=== PHASE 10: EXTRA FEATURES (added later) ===
Same rules apply: no Quran verses, hadith or duas written from memory (labelled
spaces only), no religious rulings (settings where opinions differ), encouraging
wording only, English and Urdu for every new screen, works on small Android phones.
- Sehri and Iftar alerts: browser notifications plus vibration a set number of
  minutes before each time (user chooses the minutes), optional gentle chime made
  with the Web Audio API. Explain that alerts only work while the app is open.
- Qibla compass: bearing to the Kaaba calculated from the chosen city; use the
  phone's compass (DeviceOrientation) where available, otherwise show the bearing
  in degrees with a static arrow. Advise checking with a local mosque.
- Family view: every profile's day on one screen (fast, prayers, Quran, stars),
  with no rankings or comparisons.
- Share cards: a daily progress image drawn on a canvas, and an Iftar invitation
  for the guest planner, shared with the Web Share API or a WhatsApp link, with a
  download fallback.
- 30-day kindness challenge: one simple, practical good-deed idea per day
  (written by you, not religious text), in English and Urdu, with a checkbox.
- Quran reading timer: start/stop timer that adds the session and pages read to
  the reading log.
- Moon phase (calculated) and an Eid countdown on the Today screen.
- Sadqa jar: a jar graphic that fills as charity is logged toward the monthly
  target.
- Water reminders between Iftar and Sehri (notification while the app is open).
Add these to the welcome tour or a "What's new" card, test them like Phases 1-8,
and add them to GUIDE.md.

=== PHASE 11: MORE FEATURES (added later) ===
Same rules as Phase 10.
- Calendar export: download an .ics file with all Sehri and Iftar times (and
  optionally the five prayers) for the month, with alarms, so the phone's own
  calendar reminds the family even when the app is closed. Use the user's
  adjusted times; note that times change if settings change.
- Printable 30-day timetable (Sehri, Iftar, five prayers) for the fridge, A4,
  English or Urdu.
- My mosque: save one or more local mosques with their own jamaat times; show
  the next jamaat on Today.
- Iftar duty roster: who cooks, sets the table, washes up, per day, rotating
  through the family profiles.
- Ramadan budget: log spending by category (groceries, iftar, guests, Eidi,
  charity), compare with a budget, simple chart.
- Sleep and energy check-in: bedtime, wake time, nap, energy 1-5, gentle tips
  about rest (no medical advice).
- Kids corner: a 30-door surprise calendar that opens one door per day with a
  star and a simple activity idea; sticker collection.
- Easy view: extra-large, simplified Today screen for elderly family members
  (times, countdown, fast check box only).
- Accessibility settings: high contrast, reduce motion, haptic feedback on/off,
  optional automatic dark mode after Maghrib.
- Undo for deletions (snackbar), and the live countdown in the browser tab title.
- Data safety: a schema version with migrations, recovery from corrupt or
  missing localStorage, and a reminder to make a backup every 7 days.

=== EXTRA TESTS AND CHECKS ===
Add these to Phase 8 and report each result in GUIDE.md:
- Automated accessibility scan (axe-core) on every screen in both languages;
  fix all serious and critical issues.
- Tap targets at least 44x44 px; text contrast at least 4.5:1 in light, dark
  and high-contrast modes.
- Keyboard-only navigation and visible focus on desktop.
- Time zone: run the date tests with the browser in Asia/Karachi and in a
  different zone (e.g. Europe/London) and make sure Karachi times stay correct.
- Prayer times compared with a trusted timetable for 5 dates and 3 cities
  (Karachi, Lahore, Islamabad); list any difference over 2 minutes.
- Edge cases: Ramadan crossing a month boundary, start date moved forward and
  back after data was entered, a leap year, very long names and notes, Urdu
  and English mixed text, 6 full profiles with 30 days of data.
- Backup: restore rejects a damaged or wrong file with a clear message; old
  backups from an earlier schema version still restore.
- Corrupt localStorage and full storage (quota exceeded) handled without a
  crash, with a friendly message.
- .ics file validates (correct format, times, alarms) and the printable
  timetable fits A4.
- Page works opened as a file and from a local web server; no console errors
  or warnings on any screen; index.html size and first render time recorded.
- A final end-to-end "family week" test: script 7 days of use by 3 profiles
  (including a child) and check every screen, chart and report afterwards.
