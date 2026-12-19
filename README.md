# TridaPro: student web app (MVP)

The student app for TridaPro, a static site with no build step:

```
index.html        The whole student app (Home, Learn, Practice, Revise, Test)
chapters.json     All content: classes → subjects → chapters → exercises → PDFs
vercel.json       Caching, security headers, SPA rewrites
pdfs/             PDF files (Class 11 Mathematics for now)
```

## Deploy to Vercel
1. Push this folder to a GitHub repo.
2. In Vercel, choose **Add New → Project**, import the repo and set Framework Preset to **Other**. Leave the build command empty and keep the output directory as `/`.
3. Deploy. To test locally, run `npx serve .` or `python3 -m http.server`. Opening `index.html` directly from disk won't work, because the app has to fetch `chapters.json`.

## Adding or replacing content (JSON only, no code changes)
Each PDF reference is a **source**, written in one of two forms:

```jsonc
{ "file": "/pdfs/mathematics/class-11/quadratic-equations/ex1-questions.pdf" }   // a standalone PDF
{ "volume": "m11-v1", "from": 6, "to": 24 }                                         // a page range in a volume
```

Page numbers are **PDF page numbers**, starting at 1. They are not the numbers printed on the page: in the three Class 11 volumes, printed number = PDF page + 2.

- **Replace a PDF:** overwrite the file at the same path.
- **Give a chapter separate question and solution PDFs:** upload them and set the exercise's `questions` / `solutions` to `{ "file": ... }`. Until you do, an exercise reads its questions from the volume and shows the volume's answer key instead of solutions.
- **Make a chapter live:** set `"status": "live"`, then add `learn` (volume, from, to, sections) and `exercises`. Chapters marked `coming-soon` are listed but locked.
- **New class or subject:** add it to `classes`. The class switcher and subject menu build themselves from this list.
- `questionCount` sets the size of the question strip used for self-marking. Leave it `null` to hide the strip.

**Current status:** all 13 Class 11 Maths chapters and all 9 Class 12 Maths chapters are live, and every exercise has its own question PDF under `pdfs/mathematics/class-XX/<chapter>/exN-questions.pdf`. Quadratic Equations also has separate solution PDFs. The other Class 11 chapters show the volume's answer key and read theory from Volumes 1–3. Class 12 chapters have questions only for now: no theory (Learn shows them as coming soon) and no solutions or answer key yet.

## Where student data lives
Data is kept in the student's browser (IndexedDB): ink strokes per page, question marks, pages read, bookmarks, rough-work pages and streak days. **Settings → Backup / Restore** moves it between devices. Phase 2 swaps this storage layer (the `Store` object in `index.html`) for Supabase.

## Keyboard shortcuts
P pen · H highlighter · E eraser · V scroll · Ctrl/Cmd+Z undo · Ctrl/Cmd+Shift+Z redo · + / − zoom · 1/2/3 mark solved/wrong/revisit

## Before scaling past Class 11 Maths
The PDFs add up to about 75 MB, which is fine for now. Before adding all subjects, move `/pdfs` to object storage (Supabase Storage, Cloudflare R2 or S3) and change the paths in `chapters.json` to full URLs. Remote storage must allow CORS and HTTP Range requests so PDF.js can stream large volumes.
