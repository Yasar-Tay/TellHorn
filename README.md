<p align="center">
  <img src="public/brand/tellhorn-logo.png" alt="TellHorn" width="320">
</p>

# TellHorn

**The William Tell of your finances.** A voice advisor that tells you what your money is doing.

TellHorn is a hackathon prototype of a bank app feature. Instead of a transaction list, a voice advisor walks a customer through their year while the screen acts as its whiteboard. You can interrupt it at any point, ask a question, and it picks up where it left off.

## What it does

- **Shows what happened.** About 500 transactions are reduced to a handful of decisions worth looking at.
- **Shows what is missing.** Payments that never happened (no pillar 3a, no savings, a skipped insurance month) are raised as questions, never as accusations.
- **Answers from your own data.** Ask by voice or text: "Why is September so high?", "What are my spending habits?", "Can I afford this?", "Help me save".
- **Can be interrupted.** A question pauses the presentation, the advisor answers from the current screen, and "OK, let's continue" resumes it.
- **Remembers your answers.** Open points are answered once by tap and stored, so the advisor does not ask again. "Forget my answers" clears them.
- **Never invents a number.** Every figure the advisor says is checked against facts computed from the transactions; a script with an unknown number is rejected.

### The visual language

Everything on screen is one living world of banknotes, and each note is CHF 100. Scenes rearrange the same notes instead of cutting to a new chart:

| Scene | Shows |
|---|---|
| `galaxy` | The year's income as a whole |
| `monthly` | Twelve columns of spending; a month can be opened into its categories |
| `pools` | Spending by how much choice there is: fixed, adjustable, flexible |
| `jars` | Where the money flows, with the Pillar 3a and Savings jars beside it |
| `level` | Month-end balance compared with 1 January |

## Getting started

Requires Node.js 22.13 or newer (the app uses the built-in `node:sqlite`).

```bash
npm install
cp .env.example .env.local   # then fill in the keys you have
npm run dev
```

Open http://localhost:3000.

### Environment variables

All keys stay on the server. Every one of them is optional; the app degrades instead of failing.

| Variable | Purpose |
|---|---|
| `ELEVENLABS_API_KEY` | Advisor voice and speech-to-text. Without it, speech falls back to the browser's voice or silent captions, and questions can be typed. |
| `ELEVENLABS_VOICE_ID`, `ELEVENLABS_SPEED`, `ELEVENLABS_STABILITY` | Voice and delivery tuning. |
| `ANTHROPIC_API_KEY`, `CLAUDE_MODEL` | Claude answers free-form questions (the "director"). |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | Alternative model provider. Takes precedence over Claude when set. |

Without a model key the prepared presentation and prepared answers still run; other questions get a fixed fallback line.

Add `?backup=1` to the URL to run without live text-to-speech.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` / `npm start` | Production build and server |
| `npm test` | Run the test suite |
| `npm run typecheck` | Type-check without emitting |
| `npm run db:seed` | Rebuild `data/finance.sqlite` from the CSV files |
| `npm run facts:export` | Recompute `public/facts.json` from the CSV files |
| `npm run pregen:voice` | Pre-generate audio for every prepared line into `public/voice` (`--dry-run` lists them) |

## How it works

```
data/*.csv ──► lib/ (import, facts, savings plan, affordability) ──► public/facts.json
                                   │
              app/api/director ◄───┘  facts + question ─► model ─► validated script
                                   │
client/conversation  state machine: present, interrupt, answer, resume
client/player        speaks a script line by line and fires cues on words
client/world         canvas engine and scenes that move the banknotes
components/          React shell: stage, transcript, open points, offer card
```

- **Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS, Canvas 2D, SQLite.
- **Scripts as data.** The advisor's output is a script: one sentence per beat, a scene to show, and cue words that trigger changes on screen as they are spoken. The prepared presentation lives in `content/scripts.ts`; the model produces the same shape for live answers.
- **Data.** `data/` holds the sample dataset: one customer, the year 2025, two accounts (a private account and a credit card).

`docs/IMPLEMENTATION_PLAN.md` is the original hackathon plan. The stack changed along the way, but the contracts and the conversation design it describes still apply.

## Status

A prototype built in a hackathon. It is a demo on sample data, not a product, and nothing it says is financial advice.
