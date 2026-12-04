# Spelling Quest

A child-friendly, audio-visual spelling and phonics practice web app built with **TanStack Start**, **React 19**, **TypeScript**, and **Tailwind CSS v4** — live at [spellb.therama.dev](https://spellb.therama.dev).

**Look. Listen. Spell!** — Players see a picture clue, hear the word spoken aloud, and type it letter-by-letter without seeing the answer beforehand.

## Features

- **7 Practice Stages**:
  - **Stages 1–5**: 500 unique words (100 per stage) strictly organized by word length from 3 to 7 letters across everyday categories (animals, nature, food, home, school, vehicles, and more).
  - **Stage 6 (Famous Animals)**: 100 animal-themed spelling challenges.
  - **Stage 7 (Surprise)**: A single random word drawn from the full word bank.
- **Interactive Phonics Board (`/phonics`)**: 68 letter sounds, blends, digraphs, and r-controlled vowels with IPA notation, example words, picture clues, and pre-recorded pure-sound audio clips.
- **Multi-Engine Voice Playback**:
  - Pre-recorded studio Indian English voice clips (`indian-female` / `indian-male`)
  - On-device offline AI voices via Piper WASM (`@jtsage/piper-tts-web`)
  - Browser Web Speech API fallback with selectable US, UK, and Indian device voices
- **3-Attempt Learning Loop & Star Scoring**:
  - Spoken letter feedback as you type, gentle shake + retry on mistakes, and up to 3 attempts per word (3 / 2 / 1 stars).
  - After 3 incorrect attempts, a comparison dialog reveals what was typed alongside the correct spelling.
- **Non-Revealing Hints**: Offline clue tips (`WORD_TIPS`) plus server-side AI picture hints via Vercel AI SDK (`requestSpellingHint`) that never leak letters of the target word.

## Tech Stack

- **Framework**: [TanStack Start](https://tanstack.com/start) + [TanStack Router](https://tanstack.com/router) + [Vite](https://vite.dev) + [Nitro](https://nitro.build)
- **UI**: React 19, TypeScript, Tailwind CSS v4, Radix UI / shadcn/ui, Lucide icons
- **Audio / TTS**: Pre-recorded MP3s, `@jtsage/piper-tts-web` (on-device WASM TTS), Web Speech API
- **AI Hints**: Vercel AI SDK (`ai`, `@ai-sdk/openai`) via server functions

## Getting Started

### Prerequisites

- Node.js (or [Bun](https://bun.sh))

### Install & Run

```sh
npm install
npm run dev
```

Or with Bun:

```sh
bun install
bun run dev
```

### Environment Variables

- `VITE_ASSET_BASE`: Optional base URL for media assets (defaults to `https://cdn.therama.dev/spellb`). Set `VITE_ASSET_BASE=""` to load local files from `public/`.
- `LOVABLE_API_KEY`: Optional server-side API key enabling AI picture hints when offline `WORD_TIPS` are exhausted.

## Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Build for production
- `npm run preview` — Preview the production build
- `npm run lint` — Run ESLint
- `npm run format` — Format files with Prettier

## Project Structure

- `src/routes/index.tsx` — Stage selector, core spelling gameplay, scoring, and correction/completion views
- `src/routes/phonics.tsx` — Interactive Phonics Board (`/phonics`)
- `src/data/` — Word banks (`words.ts`, `famous-animals.ts`), phonics definitions (`phonics.ts`), and offline hints (`word-tips.ts`)
- `src/lib/speech.ts` — Studio audio, Piper WASM TTS, and Web Speech synthesis engine
- `src/lib/hint.functions.ts` — Server-side AI hint generation and safety filtering
- `public/` — Local fallback word illustrations and phonics/voice audio assets
