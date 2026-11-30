# School Sorter

A pastel, single-page planner for school assignments. On first launch you pick your classes, and each class gets its own tab with a reference sheet (formulas, key facts, dates, verb charts) and its own assignment list. Paste in a Google Classroom to-do list, a syllabus, or your own notes. It sorts everything by due date, explains what each assignment asks you to do, and gives you a rundown of what to tackle first. An AI tutor in a side panel uses ChatGPT (free, no key) to help you study.

Everything is in one file: `index.html`. No build step and no installs.

## Features

- **Class picker on first launch:** 18 built-in classes (Algebra 1 & 2, Geometry, Precalculus, Calculus, Statistics, Biology, Chemistry, Physics, Earth Science, English, U.S. & World History, Government, Economics, Spanish, French, Computer Science, Psychology) plus your own custom classes
- **A tab for each class:** a searchable reference sheet with an Explain button on every entry that sends it to the tutor, plus that class's assignments
- **AI reference sheets** for custom classes
- **Sorted by due date:** Overdue, Today & tomorrow, This week, Later, No due date, Finished
- **Paste to sort (AI):** Claude pulls the assignments, due dates, classes and a plain-English summary out of whatever you paste
- **Rundown (AI):** a short plan for today and the week
- **AI Tutor (ChatGPT):** explains topics, works through problems step by step, quizzes you, and knows your assignment list
- **Without AI:** add, edit, mark done, delete and filter by class all work with no key
- Your classes and assignments are saved in your browser (localStorage)

## Open it on a Chromebook

**Option A: GitHub Pages (recommended, gives you a link)**

1. Create a new repository on github.com, for example `SCHOOLSORTER`.
2. Click **Add file → Upload files** and upload `index.html` and `README.md`, then **Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, set the branch to `main` and the folder to `/ (root)`, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/SCHOOLSORTER/`. Bookmark it, or in Chrome use **⋮ → Cast, save, and share → Install page as app** to put it in your Chromebook shelf.

**Option B: open the file directly**

Download `index.html` to your Chromebook's Files app and double-click it. It opens in Chrome.

## AI features: free ChatGPT, no key

AI sorting, the rundown, AI reference sheets and the AI tutor use **ChatGPT for free through [Puter.js](https://docs.puter.com)**. You don't need an API key.

1. Use any AI feature, like **Sort it for me** or the **AI Tutor**.
2. The first time, a Puter window pops up. Sign in, or create a free Puter account.
3. That's it. Free accounts include a usage allowance, so AI features pause if it runs out.

What you send to the AI (assignment text and tutor questions) goes to Puter and OpenAI to generate answers. Tap **AI: ChatGPT** at the top right to sign out of Puter.

The model is set by `GPT_MODEL` in `index.html`.

## Notes

- Data lives in one browser. Opening the app on a different computer or browser starts with an empty list.
- If your school manages your Chromebook, it may block GitHub Pages or Puter. The non-AI features still work.
- The opening animation is skipped if your device is set to reduce motion.
