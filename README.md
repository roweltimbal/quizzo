# Quizzo

**Turn any book chapter into a quiz. Play it solo or live with friends, and get AI grading with page-referenced feedback.**

**Live:** https://quizzo.app.space

Upload a PDF, pick a chapter, and Quizzo generates five multiple-choice questions and one short-answer question from that chapter. Submit your answers and you get a score, the correct answers with explanations, and AI feedback on your short answer that points back to the page it came from. In live mode, a host opens a room, friends join with a 4-letter code, and everyone plays the same quiz with a live leaderboard.

Built on [DeepSpace](https://deep.space) (auth, file storage, real-time records, permissions, server actions, background jobs and an AI proxy), with Claude Code as the coding agent.

![Quizzo](docs/assets/slides/quizzo_slide1.png)

<details>
<summary>More screenshots</summary>

![](docs/assets/slides/quizzo_slide2.png)
![](docs/assets/slides/quizzo_slide3.png)
![](docs/assets/slides/quizzo_slide4.png)
![](docs/assets/slides/quizzo_slide5.png)
![](docs/assets/slides/quizzo_slide6.png)

</details>

---

## How it works

```
Sign in (Google) → Home: My books
  Upload book → PDF checked and stored, outline read in the browser
  Tap a book → Pick a chapter (or a page range)
    → Play solo  → Generating → Quiz → Grading → Result
    → Host room  → Generating → Lobby → Live quiz → Live result + leaderboard
  Join room (code or /join/CODE link) → Lobby → Live quiz → Live result
```

1. **Upload.** The browser checks the file with pdf.js before uploading it: PDFs only, 20 MB max, and it must have selectable text, so scanned PDFs are rejected. The PDF goes to DeepSpace file storage and a `books` record saves the outline and page count.
2. **Pick a chapter.** Chapters come from the PDF's bookmarks, with junk entries filtered out. If a book has no usable outline, you type a page range instead. Each quiz covers 40 pages at most.
3. **Generate.** The browser extracts the chapter text, tags it with page numbers (`[p.87] …`) and sends it to the `generateQuiz` server action, capped at about 60k characters. The server asks Claude for JSON, validates it with Zod, shuffles the answer choices and saves the quiz. The answers stay on the server.
4. **Play and grade.** Multiple choice is graded in code. The short answer is graded by Claude against the chapter text, and the grade comes back as a score from 0 to 1, feedback and a page number.

## Key engineering decisions

Full write-ups are in [`docs/LOG.md`](docs/LOG.md) under Decisions.

**PDF text is extracted in the browser.** pdf.js reads the outline, the page count and the chapter text on the client. Only the chapter text reaches the server. This avoids parsing PDFs on Cloudflare Workers, and the server never handles the full file. The trade-off is that chapters come only from PDF bookmarks, so books without them fall back to a page range. Auto-detecting chapters from text isn't reliable, because some chapter titles are images.

**Multiple choice is graded in code, not by AI.** Grading is deterministic, free and instant. The correct answers never reach the browser before Submit: `generateQuiz` returns the questions without `answerIndex`, `expectedAnswer` or `explanation`.

**Short answers are graded against the chapter.** The grader gets the question, the expected answer, the student's answer (wrapped in `<student_answer>` tags) and the chapter's `sourceText`. It returns `{ score, feedback, page }`, which Zod validates with one retry. A score of 0.5 or more counts as correct. If the AI fails twice, the multiple-choice results still come back and the short answer shows as ungraded.

**AI output is checked, not trusted.** Generation output is validated with Zod: question count, 4 options, one correct answer, and a source page inside the chapter. If validation fails, the errors are sent back to the model for one retry. Early tests showed the model put the correct answer in slot B too often, so the choices are shuffled on the server and the prompt asks for distractors of similar length.

**No quiz review step.** The person who generates a quiz usually takes it, so a review screen would spoil the answers. Quality control comes from the validation above, a source page on every question, and the correct answers and explanations shown after play.

**Database permissions protect books, answers and scores.**

| Collection | Who can read | Who can write |
| --- | --- | --- |
| `books` | Owner only | Owner only |
| `quizzes` (answers + source text) | No client | Server actions only |
| `rooms` | Host and players | Server actions only (host-checked) |
| `answers` | Own rows only | Server actions only |

Server actions run with record permissions off, so each one checks ownership itself (for example, `generateQuiz` confirms the caller owns the book). Tested with a second account: reading or deleting another user's book or PDF is refused.

**Live rooms are built on records, not a game-state Durable Object.** DeepSpace's partypack example broadcasts one game state to every connection, so the answers would be on the wire during a question. Quizzo builds rooms on `rooms`, `players` and `answers` records with per-record permissions, written only through server actions (`hostRoom`, `joinRoom`, `submitAnswer`, `advanceRoom`). An answer is graded when the host closes the question, not when it's submitted, so no correct/incorrect data exists anywhere while a question is open. The trade-off is a few hundred ms per action instead of a ~50 ms game tick, which doesn't matter for a quiz.

**Live room rules.**
- Only the host advances.
- The host must answer before moving on.
- Next waits for every player. A confirmed "Move on anyway" lets the host continue without someone who left, and that player gets 0.
- After results are published, short answers are graded by a background job (up to 3 attempts, already-graded rows skipped). If the job can't be queued, they're graded inline.
- Room codes are 4 letters with no I or O, unique among open rooms.

**The app owner pays for the AI, not the player.** Claude is called only from the worker, through `createDeepSpaceAI(env, 'anthropic')` with no auth token. There are no provider SDKs or API keys in the repo.

## Tech stack

- **Frontend:** React 19, Vite, React Router (file-based routes via generouted), Tailwind CSS v4, Base UI
- **Backend:** DeepSpace on Cloudflare Workers / Durable Objects: Google sign-in, R2 file storage, records with real-time sync, server actions, background jobs
- **AI:** Claude via the DeepSpace proxy and the Vercel AI SDK (`generateText`)
- **PDF:** pdfjs-dist
- **Validation:** Zod
- **Tests:** Vitest (unit tests for quiz parsing, outlines, rooms, leaderboard and actions), Playwright (smoke, API and collaboration tests)

## Project structure

```
src/
  actions/      Server actions: generate-quiz, grade-quiz, host-room, join-room, submit-answer, advance-room
  lib/          pdf.ts, outline.ts, quiz.ts, grade-short-answer.ts, room.ts, leaderboard.ts
  schemas/      Record collections and their permissions
  pages/        Routes: home, upload, books/[bookId], generate, join, rooms/[roomId]
  components/   Quiz screens (SoloQuiz, LiveQuiz, QuizResult, LiveResult) and UI
  jobs.ts       Background job for live-room short-answer grading
docs/
  SPEC.md       Screen-by-screen spec (written before building)
  LOG.md        Build log: what the agent did, what I verified, what I changed + decisions
  DESIGN.md     Design tokens
```

## Running locally

Requires Node 22+ and a DeepSpace developer account.

```bash
npm install
npm run login        # deepspace auth login
npm run dev          # local dev server
npm run validate     # type-check + unit tests
npm run test         # DeepSpace test runner (smoke / api / e2e)
npm run deploy       # deploy to DeepSpace
```

## How I built it with an AI agent

I wrote the spec first ([`docs/SPEC.md`](docs/SPEC.md)), pointed the agent at it through `AGENTS.md`, and built one screen at a time. I deployed at the end of every day and tested on the live URL, including a second account and a second device. [`docs/LOG.md`](docs/LOG.md) records what the agent did, what I verified and what I changed. Some examples:

- The agent's outline filter dropped every chapter if a single junk entry existed. I changed the rule: remove junk entries, then require at least 2 chapters.
- B was the correct answer in 3 of 5 questions. I added a shuffle on the server and a prompt rule for distractors of similar length.
- The agent said reloading the page wouldn't regenerate a quiz. It did, because React Router kept the request in history. I fixed it with a one-time ID and confirmed in the Network tab that no new request is made.
- A two-account test showed the host could skip their own question and push everyone else forward. Now the host must answer first, enforced on the server.

## Not built yet / next

- Quiz history and best scores
- Question timer, late joiners, players leaving mid-game
- OCR for scanned PDFs; chapter detection without bookmarks
- Per-game record scopes instead of one app-wide scope
- Share results
