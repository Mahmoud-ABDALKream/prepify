<p align="center">
  <img src="public/logo.png" alt="Prepify logo" width="96" height="96" />
</p>

<h1 align="center">Prepify</h1>

<p align="center">
  <strong>A focused exam-revision platform for IT students at Borg El Arab Technological University: 773 questions, instant feedback, zero sign-up.</strong>
</p>

<p align="center">
  Used by more than 1,000 students.
</p>

<p align="center">
  <a href="https://prepify-batu.vercel.app/"><strong>Live site: prepify-batu.vercel.app</strong></a>
</p>

<p align="center">
  <a href="https://github.com/Mahmoud-ABDALKream/prepify/actions/workflows/ci.yml"><img src="https://github.com/Mahmoud-ABDALKream/prepify/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" /></a>
</p>

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" alt="Prepify home page" width="800" />
</p>

<p align="center">
  <img src="docs/screenshots/home-subjects.png" alt="Subject selection" width="800" />
</p>

<p align="center">
  <img src="docs/screenshots/quiz.png" alt="C Programming quiz page" width="800" />
</p>

## Features

**For students**
- **Five subjects, 773 questions** in eight question types: MCQ, true/false, code, code tracing, fill-in, definitions, word arrangement and translation.
- **Instant answer checking** with the model answer and an explanation for every question.
- **AI grading** for written answers. It judges meaning instead of exact wording and tells you which key concepts are missing.
- **Starred and wrong-answer review**: star questions, or revisit the ones you got wrong on a dedicated Review page.
- **Optional timer** (15 to 120 minutes) and a live progress bar per section.
- **Progress is saved locally** in the browser, so you can close the tab and continue later.
- **Leaderboard** across all quizzes and per subject.

**For the maintainer**
- **Admin dashboard** with 14 tabs: overview, students, subjects, question types, behaviour, at-risk students, readiness, predictions, trends, findings, question analytics, AI grading, feedback and a question-bank editor.
- **Question bank in Supabase**: edits made in the admin appear live. If the database is empty or unreachable, the app falls back to the questions bundled in `src/data`.
- **CSV export** of analytics data.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript 5 |
| UI | Tailwind CSS 4, shadcn/ui (Radix UI), Framer Motion, Lucide, Recharts |
| Data | Supabase (PostgreSQL), Prisma 7 with the `pg` adapter |
| Hosting and tooling | Vercel (hosting and analytics), GitHub Actions (CI), Dependabot |

## Run it locally

**Requirements:** Node.js 20 or newer, npm, and a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/Mahmoud-ABDALKream/prepify.git
cd prepify
npm ci

cp .env.example .env     # then fill in your Supabase values (see below)

npx prisma db push       # create the analytics tables
npm run dev              # http://localhost:3000
```

Environment variables you must set in `.env`:

| Variable | Where to find it |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase, Settings, API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase, Settings, API |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase, Settings, API (server only, never expose it) |
| `DATABASE_URL` | Supabase, Settings, Database (transaction pooler) |
| `DIRECT_URL` | Supabase, Settings, Database (direct connection) |
| `ADMIN_SECRET` | Any strong secret you choose; protects the admin API |

To manage questions from the admin dashboard, run the SQL files in `supabase/migrations/` in the Supabase SQL editor, then seed the bank with `npx tsx scripts/seed-questions.ts`.

The quizzes work without the question tables. Without a database, scores, the leaderboard and the admin dashboard are unavailable.

Useful scripts:

```bash
npm run build           # prisma generate + production build
npm run lint            # ESLint
npx tsc --noEmit        # type check
```

## By the numbers

Content figures are counted directly from the question files in `src/data` and from the repository.

| | |
|---|---|
| Students using Prepify | 1,000+ |
| Subjects | 5 |
| Sections | 37 |
| Questions | **773** |
| Total marks | 1,100 |
| Question types | 8 |
| API routes | 24 |
| Admin dashboard tabs | 14 |
| Database migrations | 3 |

| Subject | Questions | Sections | Marks |
|---|---:|---:|---:|
| Internet of Things | 225 | 8 | 225 |
| Technical English 2 | 199 | 5 | 450 |
| Microsoft Office | 149 | 9 | 175 |
| Cyber Security 2 | 110 | 9 | 133 |
| C Programming | 90 | 6 | 117 |

Questions by type: MCQ 464, definition 98, true/false 81, code 50, translation 34, code tracing 27, arrange 15, fill-in 4.

## Contributing

Contributions are welcome, especially corrections to questions and answers, bug fixes and accessibility improvements. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow. In short: open an issue for anything big, keep pull requests small, and make sure `npx tsc --noEmit` and `npm run build` pass. CI runs lint, type check and build on every pull request.

## License

[MIT](LICENSE) © Mahmoud ABD ELKream
