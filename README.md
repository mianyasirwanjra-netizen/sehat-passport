# Sehat Passport

Mobile-first AI health companion for Pakistan (DevFest Pakistan 2026 Buildathon). Reads handwritten prescriptions and lab reports, checks Pakistani brand-to-generic salt duplicates, drug interactions, and lab reference ranges, and explains everything in everyday Urdu and English with voice playback.

> **Disclaimer:** This app does not replace a doctor. Please confirm with your doctor or pharmacist.

## Multi-Agent Pipeline

1. **Reader Agent** (`/lib/agents/reader.ts` → `POST /api/read`): Extracts patient info, medicines, dosages, confidence scores, and lab test values using Gemini Vision (auto-selecting the latest Gemini Flash model in your project).
2. **Safety Agent** (`/lib/agents/safety.ts` → `POST /api/safety`): Maps Pakistani medicine brands (`/data/interactions.json`) to generic salts, flags duplicate active ingredients across different brands, checks key drug-drug interactions, flags unusual dose/duration or unclear handwriting, and evaluates lab values against `/data/lab_ranges.json`.
3. **Explainer Agent** (`/lib/agents/explainer.ts` → `POST /api/explain`): Generates warm, everyday spoken Pakistani Urdu + English guidance, Morning/Afternoon/Night schedule slots, Urdu voice script (`ur-PK` / `hi-IN` Web Speech API with `0.8x` slow mode), and questions to ask the doctor.
4. **Summary Agent** (`/lib/agents/summary.ts` → `POST /api/summary`): Compiles a one-page printable **Doctor Visit Sheet** for the active family profile (`Self`, `Ammi`, `Abbu`, or custom members).

## Key Routes

- `/` — Home / Scan screen with **اردو / English** RTL toggle, Family Profile Switcher, live 3-Agent Pipeline Stepper, and two 1-click **Judge Demo Samples**
- `/review` — Result & Review screen with Safety Banner, **Listen in Urdu (سنیں)** player, Morning/Afternoon/Night schedule, generic salt pills, yellow `needs_confirmation` edit/confirm cards, and lab cards
- `/timeline` — Per-member scan history saved in browser `localStorage` (plus optional Firestore sync)
- `/reminders` — Daily Morning/Afternoon/Night medicine tracker
- `/doctor-sheet` — One-page printable Doctor Visit Summary (`Print / Save PDF`)

## Local Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` from `.env.example` and add your server-side Gemini API key:

   ```bash
   cp .env.example .env.local
   ```

   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key
   ```

   Optional environment variables:
   - `GEMINI_MODEL` — Pin a specific Gemini Flash model instead of auto-detection.
   - `NEXT_PUBLIC_FIREBASE_API_KEY` & `NEXT_PUBLIC_FIREBASE_PROJECT_ID` — Optional Firestore sync for Timeline records (falls back cleanly to `localStorage` if omitted).

3. Run locally:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) and click either **Judge Demo Sample** or scan/upload an image from `/public/samples/`.
