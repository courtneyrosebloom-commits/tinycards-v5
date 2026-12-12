# Project memory

## Product intent & audience

- Vite + React flashcard PWA (offline-first) with two Netflix-style multi-user profiles: "CB" and "Guest".
- Core loop: study decks built from Google Sheets CSV, track progress locally (IndexedDB), sync to Supabase.
- Feature work organized in batches; Batch 4 delivered fresh-device cloud hydration, difficulty tiers, dynamic rings, and session flow polish. Additive-only constraint: never remove or break existing features.

## Brand personality & voice

- Motivating, game-like tone: Duolingo-inspired "Learning Path" tier roadmap; celebratory micro-interactions (+XP, streak flames, gold shimmer).
- UI copy is user-facing and friendly; labels seen in-app: "Learning path", "All open", "Next Session", "Back to Decks".

## Visual design & UX direction

- Home screen decks use circular mastery rings colored by completion: red `#EF4444` (0–34%), orange `#F97316` (35–69%), green `#22C55E` (70–99%), gold `#EAB308` with sparkle glow at 100%.
- Tier roadmap: collapsible section in deck view with nodes per tier showing accuracy %, lock/check status, and per-tier practice buttons (or "All open" for unlocked tiers).
- Session end: Session Complete summary card (accuracy, cards reviewed, XP, streak) with primary "Next Session" (restarts immediately) and secondary "Back to Decks".
- Micro-interactions: smooth card transitions, wrong-answer shake, floating +XP / 🔥 Streak badges, mobile haptics via `navigator.vibrate` with safe fallback, keyboard shortcuts (1–6 choose, Enter submit/advance, Space flip in Browse mode).

## Decisions, constraints & rationale

- Architecture: offline PWA + IndexedDB local storage; Google Sheets CSV sync via `/api/sheets` preserving progress; Supabase `public.user_progress` cloud sync with a hardcoded fallback URL/anon key (kept in code, per existing pattern).
- Fresh-device hydration: on empty local storage or profile switch/selection, pull the profile's Supabase row FIRST (`sheets_csv_url`, `cards`, `cards_state`, `stats`, `xp`, `streak`, `last_study_date`) before treating profile as new or pushing blank state; merge non-destructively; card definitions now travel with cloud sync so new devices have cards without CSV cache.
- CSV supports optional `difficulty` (aliases `level`/`tier`) column; defaults to tier 1 when blank/missing; numeric tiers (1, 2, 3…).
- Tier unlock rule: next tier unlocks when current tier reaches ≥90% accuracy with a minimum of ~4 answered cards (prevents premature unlock); sessions prioritize unlocked tiers only; "All Unlocked Tiers" mode available; tiers settable manually in the card editor.
- Implementation notes: most Batch 4 items (rings, session flow, haptics, shortcuts, pull-before-push) pre-existed; the tier system was the main new build — difficulty wired through CSV parsing, cloud sync normalizer, card creation paths, and card editor.
- Build (`vite build`) and type check verified; some pre-existing lint errors in untouched files were intentionally left.

## Open questions & assumptions

- Tier roadmap layout not visually verified in a live browser; needs a quick check on a deck with multi-tier cards.
- Assumed Supabase `user_progress` schema accommodates card definitions + difficulty in the payload (extended sync both ways); confirm no row-size limits with large decks.
- Minimum-answer threshold for unlock set to ~4; may need tuning after real usage.
- Behavior when a CSV's tier values are non-numeric or sparse beyond defaults is untested.