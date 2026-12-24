# SYAM ELITE — ECE Focus Planner

A mobile-friendly, installable Progressive Web App for SYAM's B.Tech ECE Semester I exam preparation.

## Included
- Premium dark dashboard and responsive mobile layout inspired by the SHYAM ELITE website structure.
- Daily schedule from Thursday 24 December 2026, with the supplied wake-up, gym, bath, meals, study and sleep routine.
- Full-syllabus coverage sprint: all 128 listed topics across Physics, Basic Electrical Engineering, English and Mathematics-I are distributed over 24 Dec 2026–4 Jan 2027, with four daily study-block targets. The exams remain Physics (5 Jan 2027), Basic Electrical Engineering (7 Jan), English (8 Jan), Mathematics-I (11 Jan).
- Full unit/topic checklist for the four supplied ECE subjects, with separate Study and Revision checkboxes.
- Checklists, topic progress, notes and flashcards saved in browser local storage; completed daily tasks stay checked until deliberately reset.
- Previous dates, analytics, focus timer, optional browser notifications, light/dark theme, offline caching and PWA install support with PNG install icons and visible Install / Uninstall-help controls.
- Official syllabus books separated from additional suggested books. Extra books are optional support, not official course requirements.

## Publish with GitHub Pages
1. Extract the ZIP.
2. Open your GitHub repository `study-sem1-2` (or create a new repository).
3. Upload the contents of this folder to the repository root (not the enclosing ZIP folder).
4. Commit the files to the `main` branch.
5. In Settings → Pages, choose Deploy from a branch → `main` → `/ (root)` → Save.
6. Open the Pages URL over HTTPS. In Chrome on Android, use menu ⋮ → Install app / Add to Home screen.

## Data and privacy
Your checklist, notes, flashcards and settings are stored locally in the browser on that device. They are not automatically synced between devices. Use the browser's site-data backup/export or keep your own copy of important notes. Clearing browser site data may erase progress.

## Important syllabus note
Topic lists and official book lists were transcribed from the Semester I syllabus PDF provided in the conversation (document pages 9–16). Confirm the syllabus version with your college before relying on it for the examination. The English unit and reference reading section are also included. The exam dates are taken from the timetable image supplied by the user.

## Schedule note
The timetable is a study plan, not a college-issued timetable. Gym and personal routine slots follow the times supplied by SYAM. Study blocks are prioritized by the next examination. Adjust the schedule if travel, classes or health/rest needs change.
\n\n## Install / uninstall\n- Deploy the extracted folder contents to GitHub Pages and open the HTTPS Pages URL in Chrome or Edge.\n- Use the visible Install App button, or the browser menu's Install page as app option.\n- A web page cannot uninstall itself; the Uninstall button shows the browser/Windows steps.\n

## Chrome native installation
This project is deployed for the GitHub Pages path `/study-12/`. The manifest has an explicit app ID, start URL, scope, and 192/512 PNG icons; the service worker is registered within that same path. Chrome decides whether and where to show its own install affordance. The website does not draw or imitate Chrome's address-bar icon. After deploying, open `https://syam31109.github.io/study-12/` in Chrome and reload after the service worker updates. If Chrome still does not offer installation, check DevTools → Application → Manifest and Service Workers for any installability errors.


## Updated study schedule (24 Dec 2026)
- Uses a 12-hour AM/PM clock.
- Four separate, uninterrupted 2-hour blocks: Physics, Basic Electrical Engineering, English, and Mathematics.
- Each subject's daily block lists new topics and the previous day's topics for a second revision pass.
- Free time was adjusted around the four subject blocks; 8:45–9:30 PM is available for optional catch-up.


## End-semester schedule update
- Free-time blocks are capped at 30 minutes.
- Morning revision (9:30–10:25 AM) names two subjects and exact topics from the supplied syllabus.
- Evening spaced revision (8:45–9:30 PM) is retained for 3/7/14-day recall and error-log review.
- Each main study block displays its subject and planned syllabus coverage.


## ECE Semester I end-semester plan (24 Dec 2026 – 11 Jan 2027)

- NXT Wave: a dedicated 2-hour daily class from 24–30 December; paused starting 31 December, five days before the first end-semester paper.
- Two separate revision sessions every day: Revision 1 (same-day active recall) and Revision 2 (spaced revision, practice questions, formulas and error-log).
- English receives a shorter daily study block (45 minutes) than Physics, BEE and Mathematics.
- The plan covers Engineering Physics (ECE102), Basic Electrical Engineering (ECE103), English / Language and Communication Skills (ECE104), and Engineering Mathematics-I (ECE101), using the official ECE syllabus topics.
- Engineering Graphics & Design (ECE105) is intentionally excluded because the user said that examination is already completed.
- Exam dates: Engineering Physics 5 Jan 2027; Basic Electrical Engineering 7 Jan 2027; English 8 Jan 2027; Engineering Mathematics-I 11 Jan 2027. All are scheduled 10:00 AM–1:00 PM according to the supplied timetable image.
