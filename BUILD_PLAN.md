# Build plan

Revision 2. Steps are numbered in the order they run. Do them in order; do not
start a step until the previous step's gate is met.

Two stages. Stage 1 is the product working end to end for one person on one
device with no money changing hands. Stage 2 is everything that turns that into
a business. Nothing in Stage 2 helps answer "is this thing good," so none of it
starts early.

**Stage 1 exit:** hand someone an unlocked phone; they build a card for their
mother in under four minutes without help, watch the rendered MP4, and want to
send it. No payment, no account, no share link.

---

## How to run a step

One step per Claude Code session, fresh context each time. Kickoff prompt:

```
Read CLAUDE.md, BUILD_PLAN.md, and NOTES.md (if it exists).
Implement Step <N> only. Stop at the gate and report against each checkbox.
Do not start the next step. If anything in the step is ambiguous, ask before
building. At the end, update NOTES.md: what you built, what you stubbed, what
you were unsure about.
```

Models: Opus for Steps 1, 2, 3, 5, 9 and any debugging with an unknown cause.
Sonnet for Steps 6, 7, 8.

After every step: run the standing checks (bottom of this file), then commit.

---

## Human prerequisites

Things only the owner can do. Each is tagged with the step that needs it.

- [ ] **Before Step 1:** read `src/types` top to bottom. Everything is built on it.
- [ ] **Before Step 3:** 10 real iPhone photos in `test/fixtures/photos/` — HEIC,
      portrait, landscape, one 26MP, one screenshot, one old low-res. Used as
      golden-card imagery from Step 3 and as the ingest corpus in Step 6.
- [ ] **Before Step 6:** a way to open the dev build on a physical iPhone over
      **HTTPS** (preview deploy or tunnel). Microphone access does not work over
      plain HTTP on a LAN address.
- [ ] **Before Step 7:** sound effects. Placeholder files are fine for the build;
      the real set is bought once with a perpetual embedding licence. File names
      must match the ids in `src/themes/*`.
- [ ] **Before Step 9b:** AWS account (Remotion Lambda) and object storage (R2 or S3).
- [ ] **Running from day one, outside the repo:** copy library (Track C).

---

## Stage 1 — the card itself

### Stage 1 infrastructure rules

Stage 1 runs with no real backend. Everything that will later be a server call
sits behind an interface with a local implementation:

- `CardStore` — load/save/list cards. Stage 1: IndexedDB.
- `MediaStore` — put/get photos and voice, resolve a `MediaRef` id to a URL.
  Stage 1: IndexedDB blobs → object URLs. A fixture implementation resolves the
  golden card's ids to files in `test/fixtures/photos/`.

Scenes and the editor never touch storage directly; they get resolved URLs.
Step 9b adds the remote implementations. Nothing else should need to change.

---

### Step 1 — Contracts

- [ ] Next.js + TypeScript (strict) + Remotion + pnpm project, compiles clean
- [ ] `src/types` unchanged, or every change explained in NOTES.md
- [ ] Zod validators for `Card` and `SceneInstance`, including scene count 4–10,
      duration within manifest bounds, slot kinds matching the manifest
- [ ] `clampDuration`, `cardDurationMs`, `cardDurationFrames` unit tested
- [ ] `GOLDEN_CARD` validates against the schema in a test
- [ ] Lint rule: hex colour literals and bezier arrays fail inside `src/scenes`
- [ ] `CardStore` and `MediaStore` interfaces defined (no implementations yet)

**Gate:** `pnpm typecheck && pnpm test && pnpm lint` green. No scenes, no UI.

### Step 2 — Frame-dump script

The highest-leverage infrastructure in the repo. It lets Claude Code render,
look at the result, and iterate without a human on every pass.

- [ ] `pnpm frames --card golden --at 0.15,0.5,0.85 --themes all` renders stills
      to `/tmp/frames/<theme>-<scene>-<pos>.png` (via `remotion still`)
- [ ] `pnpm frames:baseline` commits snapshots to `test/baselines`
- [ ] `pnpm frames:check` diffs against baselines and fails on drift
- [ ] Fixture `MediaStore` resolving golden-card ids to `test/fixtures/photos/`
- [ ] Placeholder scenes (a coloured box with the scene type) are enough

**Gate:** the command produces one PNG per theme × scene × position.

### Step 3 — Vertical slice: one theme, four scenes

The riskiest step in the project. Prove the pipeline, not the library.

Scenes: `title-card`, `photo-full`, `kinetic-text`, `closing`. Theme: `ivory`.

- [ ] Scene props are exactly `{ scene, theme, card }` plus resolved media
- [ ] Every colour, curve, and duration reads from a theme token
- [ ] Deterministic — no `Date.now()`, no unseeded `Math.random()`
- [ ] Fonts loaded through the theme's `type` tokens. (Check: "Archivo Expanded"
      in `neon-tape` is likely Archivo's width axis, not a separate family.)
- [ ] **Composition layer**, shared by all scenes, not reimplemented per scene:
      scene-to-scene transitions from `theme.motion.transition`, texture overlays
      from `theme.texture` (procedural, no image assets), photo treatment from
      `theme.color.photoTreatment`
- [ ] Test: composition length in frames equals `cardDurationFrames(card)`.
      Transitions must not silently shorten or lengthen the card.
- [ ] Each scene registered in `registry.ts`
- [ ] Golden card (four-scene subset) plays in `@remotion/player` in a mobile
      browser and scrubs

**Gate:** plays on a phone; hex/bezier lint is clean; `pnpm frames` output
reviewed by the owner. Rough motion is acceptable here.

### Step 4 — Motion pass (owner, in Cursor — not a Claude Code step)

Player on one side, one scene file on the other. Tune entrance timing, stagger,
how the title lands, photo drift. Changes go into **theme tokens**, not scene
literals.

**Gate:** owner approves all four scenes at `ivory`; `pnpm frames:baseline`.

### Step 5 — Prove generalisation

- [ ] Render the four scenes at `neon-tape` and `midnight`; view every PNG
- [ ] **Report what breaks and stop.** No fixes in the first pass.
- [ ] Owner decides each fix: a changed token value, or a new token in the type.
      Never a conditional on `theme.id`.
- [ ] Implement the approved fixes; re-baseline

**Gate:** four scenes correct in three themes; `grep -r "theme.id" src/scenes`
returns nothing. Past this gate the rest of Stage 1 is mostly volume.

### Step 6 — Media ingest

Done before the remaining scenes and the editor because this is where the
silent failures live.

- [ ] `<input type="file" accept="image/*" multiple>` — no permission prompt anywhere
- [ ] Client-side resize to 2400px longest edge, JPEG q82
- [ ] EXIF: read orientation, apply it, discard all metadata including GPS
- [ ] HEIC: when the browser hands over undecodable HEIC, convert through a
      local API route (`sharp` + libheif). Bytes are not persisted server-side.
- [ ] Face detection sets `PhotoRef.focus`; must work in iOS Safari; falls back
      to `{ x: 0.5, y: 0.4 }`. Manual reposition handle overrides it.
- [ ] Voice: MediaRecorder, 20s cap, waveform peaks, re-record without losing
      the rest of the card, graceful handling of backgrounding.
      `transcript` stays `null` in Stage 1.
- [ ] IndexedDB `MediaStore` implementation
- [ ] Every file in `test/fixtures/photos/` round-trips in an automated test

**Gate:** owner tests on a physical iPhone, over cellular, including
backgrounding mid-selection and mid-recording.

### Step 7 — Remaining scenes and sound

Scenes: `photo-grid`, `big-number`, `quote`, `voice-note`.

- [ ] Four scenes built against their manifests, registered, in all three themes
- [ ] Sound layer in the composition: plays each scene's `sounds` at the
      manifest's fixed `at` position; sound registry keyed by pack
- [ ] No effects layered over a voice note
- [ ] Owner motion pass per scene in Cursor, then re-baseline

**Gate:** full golden card (eight scenes, ~30s) plays end to end with sound in
all three themes; `pnpm frames:check` green.

### Step 8 — Editor

A form over `Card`. `src/editor/app-shell.reference.jsx` is the interaction
spec — build in TypeScript against the real types; do not port it.

- [ ] First screen is occasion → relationship, name, tone. No theme before that.
- [ ] Theme picker; changing theme later keeps all content
- [ ] Scene list: add, remove, reorder; 4–10 enforced; non-repeatable scenes
      offered once
- [ ] Slot forms generated from `SlotDef` — no hand-written form per scene type
- [ ] Duration slider clamped to the manifest
- [ ] Sound picker per fixed slot, theme's pack only, pre-filled from
      `theme.sound.defaults`. A silent card cannot be made by accident.
- [ ] Autosave to `CardStore` (IndexedDB); drafts resume
- [ ] Preview is the real `@remotion/player`
- [ ] Editor imports manifests only, never scene components
- [ ] App chrome: quiet and neutral, 56px minimum tap targets

**Gate:** a complete card can be built from a phone with no code changes.

### Step 9 — Render

**9a — local render (no cloud accounts needed)**

- [ ] `pnpm render --card <id>` produces a 1080×1920 MP4 from the same
      composition the player uses
- [ ] Teaser variant: ~6s, silent, low bitrate

**Gate 9a:** golden card MP4 watched on a phone, with sound, start to finish.

**9b — cloud render**

- [ ] Remote `MediaStore` (R2/S3) — stable, unsigned, public URLs for outputs
- [ ] Remotion Lambda render, queue, progress UI, retry
- [ ] Original uploads deleted by bucket lifecycle rule, not application code

**Gate 9b = Stage 1 exit** (top of this file).

---

### Track C — Copy library (parallel, outside the repo)

Longest lead time, and the asset a competitor can't clone in a weekend.

- [ ] Schema on four axes: occasion × relationship × tone × length
- [ ] Entries are **arcs** — a set of lines paced across 4–10 scenes with a
      setup, a turn, and a landing — not single lines
- [ ] Slot syntax: `{recipientName}`, `{age}`, filled from answers already given
- [ ] ~40 arcs for launch: birthday × (mom, dad, friend, partner, coworker) ×
      (funny, warm, sentimental)
- [ ] Written fresh. The conventions of greeting-card copy are fair game;
      existing cards' actual text is not — no scraping, no close paraphrase.
- [ ] Ingested as JSON; the editor offers arcs after the occasion step.
      Wiring it in is a short Claude Code session after Step 8.

---

## Stage 2 — everything else

Ordered by what unblocks the next thing.

- **2.1 Delivery.** Public share page; `og:video` pointing at the direct MP4;
  `og:image` matching its aspect ratio; tap-to-play poster for iOS Safari.
  Test in real iMessage on a real device.
- **2.2 Accounts and payments.** Magic link for creators, never an account for
  recipients. Stripe Checkout: single card, credit pack, subscription.
- **2.3 Voice transcription** for captions.
- **2.4 Retention.** Saved birthdays, reminders, scheduled send.
- **2.5 Reaction loop.** "Ray watched your card."
- **2.6 Breadth.** Themes 4–10.
- **2.7 Native iOS.** Shared renderer in `WKWebView`, SwiftUI chrome,
  `PHPickerViewController` for photos.
- **2.8 Group cards.** `Scene.authorId` and `Card.contributionToken` already exist.
- **2.9 Trending copy.** Editorial only.

---

## Standing checks (run after every step)

```
pnpm typecheck && pnpm test && pnpm lint
grep -rE "#[0-9a-fA-F]{3,8}\b" src/scenes      # must be empty
grep -r "theme.id" src/scenes                   # must be empty
pnpm frames:check                               # from Step 4 onward
```

## Standing rules

- Never build a fourth theme before the editor exists.
- Never add a scene without registering it and extending the golden card.
- Never let a scene read a colour, curve, or duration that isn't a theme token.
- Never change `src/types` without the owner's approval.
- HEIC, cellular upload, microphone, and iMessage previews are tested on
  physical hardware. All of them work in a simulator and fail in the world.