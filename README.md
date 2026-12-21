# TridaPro: student web app

A static site for Vercel, with no build step. Learn, Practice and Revise cover Class XI and XII Physics, Chemistry and Mathematics.

```
index.html        The whole app
chapters.json     Course data: classes → subjects → chapters → files
vercel.json       Caching, security headers, page routing
content/          All study material, one folder per chapter
```

## Folder layout: one folder per chapter

```
content/class-11/physics/04-laws-of-motion-and-friction/
  textbook.pdf                    Theory + Solved examples           (Learn)
  exercise-1.pdf … exercise-4.pdf Exercise questions                 (Practice)
  exercise-1-solutions.pdf …      Detailed solutions                 (Practice → Solution)
  exercise-1-solutions.json …     Where each question's solution sits in its PDF (for the solution card)
```

Classes: `class-11`, `class-12`. Subjects: `physics`, `chemistry`, `mathematics`. Chapter folders are numbered `NN-chapter-name`.
Some chapters have fewer than four exercises because the book does. Examples: Statistics and Mathematical Reasoning (2), Environment Chemistry (2), Magnetism and Matter (2), Chemistry in Everyday Life (2), Practical Organic Chemistry (3), Qualitative Analysis (2).

## Status (21 Dec 2026)
- All 83 chapters: textbook ✓, exercises ✓.
- Class XI: solutions ✓ for every exercise (166 files).
- Class XII: solutions ✓ for every exercise (153 files, added 21 Dec 2026). They don't have `exercise-N-solutions.json` or `solutionPages` yet, so the solution card opens at page 1 of the solutions PDF rather than at the question.

## Deploy to Vercel
1. Download all three parts (`TridaPro-Final-Part-1/2/3.zip`) and unzip them **into the same folder**. You should end up with one `tridapro` folder holding `index.html`, `chapters.json`, `vercel.json`, `README.md` and `content/`.
2. The site is about 980 MB, just under the **Vercel Pro** 1 GB limit, so moving `content/` to object storage (see below) is recommended before adding anything else. Upload through a GitHub repo connected to Vercel. Drag-and-drop is unreliable at this size.
   - GitHub rejects single files over 100 MB. The largest file here is about 25 MB, so that's fine.
   - Git LFS is not needed.
3. In Vercel, choose **Add New → Project**, import the repo and set Framework Preset to **Other**. Leave the build command empty and keep the output directory as `/`, then deploy.
4. To test locally from the `tridapro` folder, run `npx serve .` or `python3 -m http.server`. Opening `index.html` directly from disk won't work, because the app has to fetch `chapters.json`.

## Adding the Class XII solutions
For each chapter and exercise:
1. Put the file in the chapter's folder as `exercise-N-solutions.pdf`.
2. In `chapters.json`, under that chapter's exercise, replace `"solutions": null` with `"solutions": {"file": "/content/class-12/<subject>/<NN-chapter>/exercise-N-solutions.pdf"}`.
3. Optional but recommended: add `exercise-N-solutions.json` (solution regions) and `solutionPages`, so the Solution button opens a card showing just that question's solution. Without them, the card shows the page where the solution starts. Claude can generate these when you send the files.

**Size warning:** Class XII solutions will probably take the site past 1 GB. If they do, move `content/` to object storage such as Cloudflare R2 (it must allow CORS and HTTP Range requests). Then change the `/content/...` paths in `chapters.json` to full `https://…` URLs. Nothing else changes.

## Course data reference (chapters.json)
- `learn.file` is the chapter's textbook. `learn.sections` are the page numbers behind the Theory and Solved examples buttons.
- `exercises[]` holds `questions.file`, `solutions.file` (or `null`), and `questionCount`, the size of the question bar used for self-marking.
- `questionPages` and `solutionPages` give the page where each question starts (entry 1 = Q1). They power the jump to a question. They were generated from the PDF text, or from OCR for Work, Energy & Power Exercises 2–4, which are scanned.
- Page numbers count from 1 within each file.

## Where student data lives
Data is stored in each student's browser (IndexedDB): pen notes, question marks, pages read, bookmarks and streak. **Settings → Backup / Restore** moves it between devices.

## Keyboard shortcuts
P pen · H highlighter · E eraser · V scroll · Ctrl/Cmd+Z undo · Ctrl/Cmd+Shift+Z redo · + / − zoom · 1/2/3 mark solved / wrong / revisit · S open/close the solution card · ← / → previous/next question in the card · Esc close the card
