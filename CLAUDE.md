CLAUDE.md

Context for Claude Code working in this repo. Read this first, every session.

What this is

A mobile-first web app for making short, personal video greeting cards. The user picks an occasion, a theme, and 4–10 scenes; drops in photos, text, and a voice note; and gets a rendered MP4 with a share link. When that link is sent in iMessage, the MP4 autoplays in the bubble.

This is not a video editor. Every editing surface is a constrained picker over a predetermined slot. There is no timeline, no trimming, no freeform positioning. If a feature requires a timeline, it is out of scope — say so instead of building it.

The one rule that governs everything

A card is JSON. Card (see src/types/card.ts) is the single source of truth.

The editor is a form that mutates a Card.
The player is a pure function of a Card.
The renderer is the same pure function, run headless.

Anything that breaks this — editor state the player can't see, render-only branches, scene components reading from context instead of props — is a bug, not a shortcut. Flag it rather than working around it.

Architecture
Editor UI (React)  ──writes──▶  Card JSON  ──reads──▶  Player (@remotion/player)
                                    │
                                    └──reads──▶  Renderer (Remotion Lambda → MP4)

Preview and final output run identical component code. This is the entire reason Remotion was chosen. Do not introduce a separate preview path.

Layers, and what may depend on what
Layer	Location	May import from
Types	src/types	nothing
Themes	src/themes	types
Scenes	src/scenes	types, themes
Player	src/player	types, themes, scenes
Editor	src/editor	types, themes, scenes (registry metadata only)
Storage	src/store	types
API	src/server	types

The editor imports scene manifests (metadata: slots, durations, labels) to build its forms. It must never import scene components. If the editor needs to know how a scene looks, it renders it through the Player.

Conventions
TypeScript strict. No any. Discriminated unions over optional-field soup.
Scene components take { scene, theme, card } plus resolved media URLs as props. Nothing else. No hooks that reach outside, no data fetching, no Date.now(), no Math.random() without a seed. Renders must be deterministic — same JSON in, same pixels out, every time.
All motion derives from theme.motion. A scene must never hardcode an easing curve or a duration constant. If a scene needs a curve the theme doesn't expose, add it to the token type — don't inline it.
All color derives from theme.color. Same rule.
Units: durations in milliseconds in the schema, converted to frames at the Remotion boundary. FPS = 30. Canvas is 1080 × 1920.
Ids are nanoid, generated client-side. Never sequential.
Storage in Stage 1

There is no real backend until Step 9b. Cards and media go through two interfaces, CardStore and MediaStore, with local IndexedDB implementations and a fixture implementation for the golden card. Scenes and the editor never touch storage directly — they receive resolved URLs. Do not add a database, auth, or upload endpoint before the plan asks for one.

Working from the plan

BUILD_PLAN.md is numbered in run order. Do one step per session, stop at its gate, and report against each checkbox. Read NOTES.md at the start of a session and update it at the end: what was built, what was stubbed, what was uncertain. If a step is ambiguous, ask before building. Never change src/types without the owner's approval — propose the change and wait.

Adding a scene type
Add the variant to SceneType in src/types/scene.ts.
Write the manifest in src/scenes/<name>/manifest.ts — slots, sound slots, durations.
Write the component in src/scenes/<name>/index.tsx.
Register it in src/scenes/registry.ts.
Add it to src/fixtures/golden-card.ts.

Steps 4 and 5 are not optional. The registry is what the editor enumerates; the golden card is what the visual test suite renders.

The golden card

src/fixtures/golden-card.ts is a hand-built Card that exercises every scene type and every slot kind. It is the fixture for every test and the first thing to check after a change. When you add a scene type, extend it. When something looks wrong, render it first.

What is deliberately absent

Do not add these unless the current step in BUILD_PLAN.md says so:

Music / soundtrack selection. Sound effects only, from the bundled library.
Payments, accounts, scheduling, reminders, push, contacts.
Group card contribution flow (Stage 2.8). The schema has hooks (Scene.authorId, Card.contributionToken) — leave them nullable and unused.
MP4 rendering before Step 9. Cloud services of any kind before Step 9b.
Voice transcription (Stage 2). VoiceRef.transcript stays null.
A fourth theme.
Any dependency on the user's photo library beyond <input type="file">.
Privacy constraints that are architectural, not policy
Never request camera or photo-library permission. File input only.
Strip all EXIF on ingest after reading orientation. No GPS ever touches the database.
Original uploads are transient. Resize client-side to 2400px longest edge, JPEG q82, before the bytes are stored or leave the device.
No logging of file names, image contents, or card text. Log ids and counts only.