# School Sorter

A pastel, single-page school organizer with assignments, a calendar, a weekly planner, grades with GPA, and flashcards. On first launch you pick your classes, and each class gets its own tab with a reference sheet (formulas, vocabulary, key facts) plus its own assignments, flashcards and grade. Paste in a Google Classroom to-do list, a syllabus, or your own notes. It sorts everything by due date, explains what each assignment asks you to do, and gives you a rundown of what to tackle first.

Everything is in one file: `index.html`. No build step and no installs.

## Features

- **Sign up / sign in:** the first time you open the app, a Welcome page asks for just a name and a password (no email). After that it remembers you and greets you with "Welcome back, [name]". Several people can have separate accounts on the same device. Accounts are saved in this browser for now, so other devices don't sync yet
- **Class picker on first launch:** 22 built-in classes, from Algebra through Calculus and Statistics, Biology, Chemistry, Physics, Earth & Environmental Science, Anatomy, English, U.S. & World History, Government, Economics, Spanish, French, Computer Science, Psychology, Health and Art, plus your own custom classes
- **A tab for each class:** a searchable reference sheet of formulas, vocabulary and key facts, that class's assignments and flashcards, and its current grade
- **Assignments:** paste a Google Classroom to-do list, a syllabus or notes and AI sorts it by due date and class. Also includes an AI rundown of what to do first
- **Calendar:** month view of due dates and your own events (tests, games, practices). Import any `.ics` calendar file
- **Planner:** a weekly view that fills in due dates and events automatically, plus your own daily to-dos
- **Grades:** paste your grades page from eSchoolPLUS / Home Access Center, PowerSchool, Infinite Campus, Skyward, Aeries, Canvas, Schoology and others, and AI imports each class average. Includes weighted and unweighted GPA and a "what do I need on the final?" calculator
- **Flashcards:** import Quizlet sets (Quizlet → ⋯ → Export → copy, then paste), make cards from notes with AI, or turn any class's reference sheet into a deck. Study mode has flip cards, shuffle, and Got it / Still learning
- **Settings & themes:** six built-in themes (Pastel, Christmas with falling snow, Midnight, Ocean, Bubblegum and Sunset). A **pastel color wheel** and a **full color wheel** recolor any part of the app: page background, cards, tab bar, main and other buttons, button text, highlights, page text, header glows and each class's color. You can also change fonts, corner roundness and effects (opening animation, cursor motion, snow, header glow), save your own themes, and share or import themes as a code or `.json` file
- **Without AI:** everything except paste-sorting, grade import, the rundown and AI-made cards and sheets works with no account
- Everything is saved in your browser (localStorage), separately for each account

**Why copy-paste instead of logging in?** Quizlet and school grade sites like eSchool don't offer a way for other apps to sign in and read your data. Copy-paste works with all of them and keeps your password out of this app.

## Open it on a Chromebook

**Option A: GitHub Pages (recommended, gives you a link)**

1. Create a new repository on github.com, for example `SCHOOLSORTER`.
2. Click **Add file → Upload files** and upload `index.html` and `README.md`, then **Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, set the branch to `main` and the folder to `/ (root)`, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/SCHOOLSORTER/`. Bookmark it, or in Chrome use **⋮ → Cast, save, and share → Install page as app** to put it in your Chromebook shelf.

**Option B: open the file directly**

Download `index.html` to your Chromebook's Files app and double-click it. It opens in Chrome.

## AI features: free ChatGPT, no key

AI sorting of pasted assignments (including from Google Classroom), grade import, the rundown, AI flashcards and AI reference sheets use **ChatGPT for free through [Puter.js](https://docs.puter.com)**. You don't need an API key.

1. Paste your assignments and press **Sort it for me**.
2. The first time, a Puter window pops up. Sign in, or create a free Puter account.
3. That's it. Free accounts include a usage allowance, so AI features pause if it runs out.

What you send to the AI (the assignment, grade or notes text you paste) goes to Puter and OpenAI to generate answers. Tap **AI: ChatGPT** at the top right to sign out of Puter.

The model is set by `GPT_MODEL` in `index.html`.

## Notes

- Data lives in one browser. Opening the app on a different computer or browser starts with an empty list.
- If your school manages your Chromebook, it may block GitHub Pages or Puter. The non-AI features still work.
- The opening animation is skipped if your device is set to reduce motion.
