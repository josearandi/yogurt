# Plan: Dialpad Meetings in Chrome (record, transcribe, name speakers)

Status: **in progress** — 3.1 detection, 3.2 native gates, 3.3 reader and 3.4 wiring are implemented on `feat/dialpad-meetings` (macOS first; Linux/Windows gates done for consistency) · Target: `josearandi/yogurt` (fork of `FrigadeHQ/yogurt`, cloned at `/home/ubuntu/workspace/josearandi/yogurt`) — **fork only, personal use; nothing goes upstream**
Scope: Dialpad Meetings (web app, `meetings.dialpad.com`) in a Chromium browser — Chrome first, Edge/Brave/Arc free.

Landed on `feat/dialpad-meetings`: `detect.ts` `WEB_CALL` + tests · `call.rs` / `main.swift` browser-title gates + tests · `parse.ts` `readDialpad` + `DIALPAD_*` marks · `callNames/index.ts` kind, window and tab wiring · `readCall` dispatch and `summarize` marks · docs. Still open: the live AX-tree check (milestone 0, below — the user's macOS reading) and the manual test on a real call. The screen-share layout was captured and verified against the reader (`--small` cards keep every mark).

Verification (Linux VPS, 2026-12-18): `pnpm -C app typecheck` clean · full `vitest run` 5840 passed / 2 failed, both 5 s timeouts under parallel load (`echoDetect`, `i18n-tables`) that pass in isolation · `cargo test --locked` 26 passed · `cargo build --release` builds. The Swift helper is not compiled here (no Swift toolchain). The plan doc lives at `docs/dialpad-meetings-chrome.md`, not `docs/plans/`: the repo's `test/noPlanDocs.test.ts` rejects tracked plan paths.

---

## 1. What already works, and what blocks it

Yogurt is app-agnostic in the two places people usually expect app work:

| Part | Where | Dialpad today |
| --- | --- | --- |
| Recording both sides | `app/native/yogurt-audio*`, spawned by `app/src/main/capture.ts` | **Works.** Microphone + system loopback, nothing app-specific. Chrome's call audio lands on the `them` track like any other app. |
| Transcription | `app/src/main/asr/*` (whisper.cpp / Parakeet) | **Works.** Two tracks, per-track segments; no app knowledge. |
| Line → speaker | `app/src/main/callNames/*` | **Blocked.** Needs the call app's window read. |
| Call start / end | `app/src/main/detect.ts`, `watch.ts` | **Blocked** for the tab-title path; a calendar event that carries a Dialpad URL already offers the card. |
| Voice pass over the `them` track | `app/src/main/voices/*` | Only used to confirm Zoom's unmuted list; a call is never numbered. Dialpad would behave the same (optional, milestone 5). |

So this is not "add an app integration". It is one reader plus three small gates that currently hide a Dialpad tab from Yogurt. The gates, in the order they fail:

**Gate 1 — detection (`detect.ts:112`, used at `detect.ts:128`)**

```ts
const WEB_CALL = /\b(meet|teams|zoom)\b/i
...
if (app.browser && !event?.url && !(m.title && WEB_CALL.test(m.title))) continue
```

The tab title is `Dialpad Meetings - Meeting with Giorgi, Gabriel Gomes and 6 more`. Verified: `/\b(meet|teams|zoom)\b/i` is `false` on it (`Meetings` is not the word `meet`). With no calendar event carrying a URL, the offer card never appears and no meeting is created.

**Gate 2 — the native reader's window filter**

- Linux/Windows: `app/native/yogurt-system/src/call.rs:64-70` — `Kind::Meet => has_word(title, "meet")`, called from `calls.rs:108` and `wincalls.rs:181`.
- macOS: `app/native/yogurt-mac/main.swift:420` `isMeetTitle` (`\bMeet\b`), used at `:456` and `:460` in `callWindows`.

Verified: `has_word("Dialpad Meetings - …", "meet")` and `/\bMeet\b/` are both `false`. So even with a recording running, the accessibility watch returns `no-call-window` and no names ever arrive.

**Gate 3 — the parser kind (`callNames/index.ts:25-49`, `callNames/parse.ts:13`)**

Browsers map to `kind: 'meet'`; `readMeet` (`parse.ts:237-244`) additionally skips any window whose title doesn't say `Meet`. A Dialpad window would read as zero participants even if it reached the parser.

**Consequences today:** recording works only if the meeting is started by hand; the transcript is split into You/Them with no names; the "stop when the call ends" window check never fires; `app` is stored as `Chrome`.

### Signal evidence for the reader

I parsed both captured files (`…-dialpad-meeting-full-page-on-meeting.html`, `…-person-video-card.html`) and reproduced the call as seen in the screenshot: 9 tiles, 9 names, exactly one tile carrying both speaking marks (Tahira Brown — the `Host` badge in the same snapshot), and mute state present on all 9 (muted: Jose, Gabriel, Giorgi, Diego, Laercio — matching the red mic icons in the screenshot).

| What | DOM signal (from the captured page) | Notes |
| --- | --- | --- |
| tile | `div.dynamic-layout-card` | also carries `--active-speaker` while that person talks |
| name | `span.editable-card-display-name` (text) | the org line is a *different* class (`…__secondary-title`), so it is never a name |
| speaking | `.card-controls__mic-activity-button` / `.card-controls__active-speaker-icon` inside the tile, or the tile's own `dynamic-layout-card--active-speaker` | conditional render (the same div is empty on silent tiles); two independent signals agree on exactly one of 9 tiles |
| muted | `button.mute-mic-btn` with `btn--muted`, or an `.d-icon--mic-off` icon | unmuted = `.d-icon--mic`, no `btn--muted` |
| self | no marker | identified by matching `myNames` (Settings name + computer name) |
| window title | `Dialpad Meetings - Meeting with …` | `\bDialpad\b` is the reliable token |

These are BEM-style names (`dynamic-layout-card`, `card-controls__…`), not hashed build names like the Meet talking class (`v5h6Xc`), so they are expected to be far more stable. They are also language-independent, which matters because Dialpad is used in Spanish here.

**Two more shapes from the same macOS Chrome session (2026-12-17):**

- **Screen share.** The presented content takes the main area as a `main#bigscreen` (`.bigscreen__content`) and names its presenter in a `span.bigscreen__presenter-name` ("israel Bonetti's presentation") — not a tile and not an `editable-card-display-name`, so it is never read as a person. The captured share body (second capture) shows the people in a strip of `dynamic-layout-card dynamic-layout-card--small` tiles: the **same card component**, with `editable-card-display-name`, `mute-mic-btn`/`btn--muted`, and the talking tile (`israel Bonetti`, also badged `Presenter` in `d-badge--bulletin`) carrying `dynamic-layout-card--active-speaker` and `card-controls__mic-activity-button` — exactly what the grid exposes. Read verified from the capture: 5 tiles in the strip, one speaker, mute states matching the screenshot. A `conference-layout-dynamic__card--scroll-halfCard` modifier on the last card does not change the base class, and only the visible cards are read (the call's `most` guard covers a scrolled strip).
- **Join screen.** "Join Tahira's meeting room", a "Join meeting" button, no `dynamic-layout-card` at all → zero participants → the pre-join screen is no evidence either way, exactly like Meet's lobby. (Chrome may hold the mic for its preview, so the offer card can appear there; harmless and symmetric with Meet.)

---

## 2. Milestone 0 — spike the live accessibility tree (½ day, blocks everything)

The one thing the captured HTML cannot tell us is what Chromium actually exposes to the OS accessibility layer. Meet's reader already proves that DOM classes survive into the tree on all three platforms (`AXDOMClassList` on the Mac, the `class` attribute on AT-SPI, `ClassName` under UIA — `yogurt-system/src/atspi.rs:116`, `wincalls.rs:107`), but a plain `div` holding only an `<svg>` (`.card-controls__mic-activity-button`) may be pruned as a meaningless container, while the tile root and its `--active-speaker` class very likely survives.

Do this first:

1. Build the helper for the machine under test (`pnpm -C app native`, needs Rust + CMake; Linux also `libpulse-dev`, `pkg-config`, Vulkan SDK — see `docs/building.md`).
2. Join a real Dialpad call in Chrome with 3+ people, then dump readings directly, with no Yogurt UI:

   ```sh
   # Linux
   ./app/native/yogurt-system/target/release/yogurt-system call-watch 400 chrome | head -3
   # macOS
   ./app/resources/bin/yogurt-mac call-watch 400 com.google.Chrome | head -3
   ```

3. Capture one reading to a file and answer four questions:
   - Is the tile root present with `c` containing `dynamic-layout-card` (and `…--active-speaker` while someone talks)?
   - Is the name span present with `c` containing `editable-card-display-name`, and is the name in `t`/`v`?
   - Does `.card-controls__mic-activity-button` or `.card-controls__active-speaker-icon` appear at all? Is `btn--muted` / `d-icon--mic-off` visible?
   - How many nodes does the tree have versus the budget in `calls.rs:96` (4000, `max_depth` 40) and `main.swift:571` (4000/40)? If tiles are cut off, note the real number.

**Exit criteria:** a saved JSON reading from a live 3+ person call, and a one-paragraph verdict on which mark to trust as primary. If no speaking mark survives but mute state does, milestone 2 still ships (byMute + voice pass, see 3.4) and the tile-class mark becomes a follow-up. If nothing survives, stop and re-plan around the browser-content route in §6.

---

## 3. Implementation

Five edits, in dependency order. Each is small and independently testable.

### 3.1 Detection — `app/src/main/detect.ts`

```ts
const WEB_CALL = /\b(meet|teams|zoom|dialpad)\b/i
```

That is the whole change: `decide()` already requires a browser to be on the mic **and** a call-shaped title (or a calendar URL). `Dialpad Meetings - Meeting with … - Google Chrome` then offers the card, `meeting.app` is `Chrome`, and the existing end-of-call logic applies unchanged.

Tests (`app/test/detect.test.ts`, next to `browser tab titles` at :102):
- Chrome on the mic + `title: 'Dialpad Meetings - Meeting with Ana Ruiz and 2 more - Google Chrome'`, no event → prompt with `app: 'Chrome'`.
- `title: 'Dialpad – Business Communications'` (the marketing site) → `null`, so the home page never offers a card.
- A browser tab titled `Meeting notes - Google Chrome` → still `null` (no regression).

### 3.2 Browser window filter — native helpers

Make the browser gate accept a second kind of call, without teaching the native side about parsing:

- `yogurt-system/src/call.rs`: in `call_window`, `Kind::Meet => has_word(title, "meet") || has_word(title, "dialpad")`, and add the two asserts to `a_browser_window_is_a_call_only_with_the_word_meet` (`call.rs:136`).
- `yogurt-mac/main.swift:420`: `isMeetTitle` → `isWebCallTitle` — `\b(Meet|Dialpad)\b` — and update its two call sites (`:456`, `:460`) and the comment at `:576`.

Keep the enum at `Kind::Meet` for browsers: the kind only drives budget/depth/probe in `calls.rs`, and the real parser kind is decided in TypeScript from the title. Say so in a comment so the next reader doesn't re-add an enum.

Optional, same PR: for Dialpad it is cheap to require a call control (`is_call_tree`) the way Teams does, so a Dialpad home/room lobby tab is not read as a call. Decide from the spike (does the join screen show a `Leave` control? it shows `Join`).

### 3.3 Parser — `app/src/main/callNames/parse.ts`

Add `'dialpad'` to `CallKind` and dispatch it in `readCall`. The reader below is a working prototype I ran against trees shaped like the captured DOM (9 tiles → 9 names, one speaker, mute states and `me` all correct); port it as-is, then harden it with the fixtures in §4. Notes on the shape:

```ts
// ---- Dialpad Meetings (a tab: meetings.dialpad.com/room/…) ----
// Measured on a captured 9-person call: each video tile is a div.dynamic-layout-card holding the person's name in
// a span.editable-card-display-name; the microphone state sits on button.mute-mic-btn (class btn--muted, or the
// .d-icon--mic-off icon); and only while that person talks does the tile carry .dynamic-layout-card--active-speaker
// and a div.card-controls__mic-activity-button. Classes, not words, so the page's language doesn't matter.
const DIALPAD_TILE = 'dynamic-layout-card'
const DIALPAD_NAME = 'editable-card-display-name'
const DIALPAD_TALKING = ['card-controls__mic-activity-button', 'card-controls__active-speaker-icon']
const DIALPAD_TILE_TALKING = 'dynamic-layout-card--active-speaker'
const DIALPAD_MUTE_BTN = 'mute-mic-btn'
const DIALPAD_MUTED = 'btn--muted'
const DIALPAD_MIC_OFF = 'd-icon--mic-off'

const hasClass = (n: AxNode, c: string) => !!n.c?.includes(c)
const inTree = (n: AxNode, pred: (x: AxNode) => boolean) => { let hit = false; walk(n, (x) => { if (!hit && pred(x)) hit = true }); return hit }

function readDialpad(windows: AxWindow[], myNames: string[] = []): CallReading {
  const speaking: string[] = [], participants: string[] = [], unmuted: string[] = []
  let me: string | null = null
  for (const w of windows) {
    // another tab in front hides the call: only a Dialpad window is read, as Meet's reader does
    if (w.title && !/\bDialpad\b/.test(w.title)) continue
    const tiles = new Map<AxNode, string>()
    walk(w.tree, (n, up) => {
      if (!hasClass(n, DIALPAD_NAME)) return
      const name = speakerName((n.v ?? n.t ?? n.d ?? '').trim())
      if (!name) return
      const root = [...up].reverse().find((a) => hasClass(a, DIALPAD_TILE))
      if (root && !tiles.has(root)) tiles.set(root, name)
    })
    for (const [root, name] of tiles) {
      participants.push(name)
      if (hasClass(root, DIALPAD_TILE_TALKING) || inTree(root, (x) => DIALPAD_TALKING.some((c) => hasClass(x, c)))) speaking.push(name)
      const muted = inTree(root, (x) => hasClass(x, DIALPAD_MUTE_BTN) && hasClass(x, DIALPAD_MUTED)) || inTree(root, (x) => hasClass(x, DIALPAD_MIC_OFF))
      if (!muted && inTree(root, (x) => hasClass(x, DIALPAD_MUTE_BTN))) unmuted.push(name)
      if (myNames.some((m) => m && low(m) === low(name))) me = name
    }
  }
  return { speaking: uniq(speaking), participants: uniq(participants), me, ...(unmuted.length ? { unmuted: uniq(unmuted) } : {}) }
}
```

Then: `readCall` gets `kind === 'dialpad' ? readDialpad(windows, o.myNames) : …`, and `summarize`'s `MARKS` set (`parse.ts:581`) gains `DIALPAD_TILE_TALKING` so the log says where the marks sit — that is what makes milestone 0's dump readable and keeps future DOM changes diagnosable.

### 3.4 Kind by title + tab semantics — `app/src/main/callNames/index.ts`

- `kindFor` (`:45-49`): browsers arrive as `meet`; add the Dialpad branch next to the Teams one:

  ```ts
  if (kind === 'meet' && windows.some((w) => /\bDialpad\b/i.test(w.title ?? ''))) return 'dialpad'
  ```

- `onLine` (`:168`): `if (kind === 'zoom' || kind === 'teams' || kind === 'meet' || kind === 'dialpad')` — Dialpad's call window exists only in a call, same as Meet.
- `callWindow()` (`:312`): return `tab: true` for `dialpad` as for `meet`, so switching to another tab never ends the recording (`watch.ts:190-193`).

Nothing else: `nameFor`, the 0.5-second majority rule (`attribute.ts`), the call-of-two rule, the "most people seen in the last minute" guard, `recordingSpeakers` persistence and the deferred-transcript re-read are all kind-agnostic and get Dialpad for free.

### 3.5 Optional polish (only if the spike shows gaps)

- **byMute fallback (implemented in 3.3).** Dialpad reports mute state for every tile reliably, so the Zoom rule ("exactly one other person unmuted → the other side's sound is theirs") is applied when nobody is marked: at least two others, every one saying muted or unmuted, exactly one unmuted. The majority rule in `attribute.ts` keeps a byMute reading out of a stage that showed fewer people, so this stays safe.
- **Voice pass.** Hand `unmuted` to `voices/unmuted.ts` only if real calls show Dialpad misses marks for long stretches. The name-from-voice path is measured for Zoom only; treat it as unvalidated for Dialpad until a real call says otherwise.
- **Strip a trailing org.** `Laercio (Blaccspot Media)` is the display name as Dialpad shows it; leave it (speakerName accepts it) rather than guessing at what is a company.

### 3.6 Docs and housekeeping

- `docs/README.md:13` — "Speaker names come from the call window of Zoom, Teams or Meet" → add Dialpad.
- `README.md:17,43,208,216` (and the 12 translations, or English-only with a follow-up issue) — Dialpad in the app list and the FAQ.
- No i18n string lists app names, so `shared/locales/*` stay untouched.
- `CONTRIBUTING.md`'s PR requirements do not apply: **this stays in the fork, personal use only**, no upstream issue or PR. Keep one feature branch per step (`feat/dialpad-detection`, `feat/dialpad-reader`, …) off `main` on `josearandi/yogurt`, and add `FrigadeHQ/yogurt` as an `upstream` remote so future Yogurt releases can still be merged in (`git fetch upstream && git rebase upstream/main`). Expect the fork to diverge; prefer small commits on top of upstream-shaped files so rebases stay mechanical.
- Keep the log excerpts and screenshots anyway (§5): they are how a break gets diagnosed months later, when the DOM has moved on.

---

## 4. Tests

Unit tests are where this feature is cheap to keep honest, because the fixtures are already written for us: the captured HTML is a real 9-person call.

1. **`app/test/callParse.test.ts`** — new `describe('Dialpad')` block with a `dialpadWindow(names, opts)` helper that builds `AxWindow`s shaped like the captured DOM (tile root classes, name span with `editable-card-display-name`, `mute-mic-btn` + `btn--muted`, the activity-button div). Asserts:
   - 9 names in, 9 `participants` out; speaking = exactly the marked tile.
   - the tile class alone (`dynamic-layout-card--active-speaker`, no inner div) also marks a speaker — the primary signal must work alone.
   - `me` from `myNames` (`['Jose Arandi']`), and `null` when the names don't match.
   - `unmuted` lists exactly the four tiles that were unmuted in the capture.
   - a window titled `Inbox - Google Chrome` with a Dialpad-shaped tree → nothing (another tab).
   - badge text (`Host`) and the org subtitle are never names.
   - `nameFor` integration: a 2.4 s line of the other side that was fully inside one marked tile gets that name; a line that spans a change stays `null`.
2. **`app/test/detect.test.ts`** — the three cases in 3.1.
3. **`app/test/callNames.test.ts`** — one session test: a `WatchLine` with `app: 'com.google.Chrome'`, title `Dialpad Meetings - …` and a Dialpad tree puts the marked person's name on the `them` segment; `callWindow(id)` returns `{ goneMs: 0, tab: true }`, and `goneMs` grows once the window disappears.
4. **Rust** — `call.rs` title asserts; keep `has_word` cases (`Meeting notes` must stay `false`).
5. **e2e (only if it earns its keep)** — `callNames/fake.ts` gains a Dialpad fixture, so a fake-mode meeting shows a named line end-to-end. Cheap, and it is the only path that exercises the whole chain without a real call.

Gate: `pnpm -C app typecheck && pnpm -C app test` green, plus `cargo test` in `yogurt-system`.

---

## 5. Manual verification (keep the log excerpts — they are the only proof the reader worked)

On each platform claimed (`macOS`, `Windows`, `Linux` — start with whichever machine you can test a real call on):

1. **Offer.** Join a Dialpad room in Chrome with 2+ others. Expect the start card within one watch tick (`watchEveryMs` 3 s idle). Log: `CALL offer app=Chrome mic=com.google.Chrome`.
2. **Recording.** Click it: `me.m4a`/`them.m4a` in the meeting folder; both meters move; `wav`/transcript arrives.
3. **Names.** Two people alternate speaking: lines of the other side carry the right name; your own lines are You. Log (info level): `call names: reading com.google.Chrome (dialpad), its window in short: …` and `call names: dialpad talking 1 of 9`, then on stop `call names: N readings, N of M lines of the other side named, K people added`.
4. **Muted participant.** A muted person's tile shows `d-icon--mic-off`; their lines must never be attributed to someone else.
5. **Tab switch.** Switch to another tab for 30 s: recording must not stop, and no crash; lines during that window may be Them (documented behaviour, same as Meet).
6. **Leave.** Click Leave: with "Stop recording when the call ends" on, recording stops by itself (`CALL gone … via=window`); with it off, the stop card appears.
7. **Screenshots** before/after, kept with the branch (the reader has no UI, so the evidence is the transcript with names + the log lines).
8. **No regressions:** re-run steps 1–3 on a Meet call and a Zoom call (the title gates and `kindFor` are shared code paths).

---

## 6. Risks and how the plan absorbs them

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| Chromium prunes the tiny speaker-icon div from the AX tree | medium | The reader takes either mark — the tile class `dynamic-layout-card--active-speaker` or the inner `card-controls__mic-activity-button`/`active-speaker-icon` — so a pruned icon div does not break it. Milestone 0 still confirms which one the live tree carries. |
| Dialpad changes class names | low (BEM, and the repo already survives a hashed Meet class) | Failure mode is "Them", never a wrong name, by construction (`speakerName` + majority rule). `summarize`'s MARKS entry makes the next change diagnosable from a log. |
| A screen share swaps the grid for the `bigscreen` layout | closed (captured) | The sidebar strip uses the same card (`dynamic-layout-card--small`) with every mark; a dedicated test now covers it. Only visible cards are read during a share, covered by the call's `most` guard. |
| Page tree too large for the reader budget (`calls.rs:96`, `main.swift:571`) | medium (9 tiles + chat + toolbar) | Milestone 0 counts nodes; if needed, raise the browser budget once, with the measured number in the comment (the repo's style). |
| Dialpad's lobby/join screen reads as a call | low | Browser detection needs the mic + a call-shaped title; optionally require a `Leave` control (`is_call_tree`) for Dialpad as Teams does. |
| Names/verbatim strings in the log | none | Nothing new is logged: counts and `redact` already apply. |
| Linux never uses the call-window stop (`index.ts:908` wires `callWindow` on macOS/Windows only) | known, pre-existing | Dialpad on Linux stops by mic-idle + quiet minute. Note it in the PR; enabling it for Linux is a separate change with its own risk. |

Alternative if the accessibility route proves unusable: a small Chrome extension (content script on `meetings.dialpad.com`, `MutationObserver` on the tile classes, `postMessage` to a local websocket in Yogurt). It is strictly better data and strictly worse logistics (per-user install, store review, versioning). Keep it as the fallback, not the plan.

---

## 7. Sequencing and effort

| # | Step | Est. |
| --- | --- | --- |
| 0 | Milestone 0 spike on one platform, capture a real reading | ½ day |
| 1 | 3.1 detection + tests | 2 h |
| 2 | 3.2 native title gates + Rust tests | 2 h |
| 3 | 3.3 reader + fixtures from the captured call | ½ day |
| 4 | 3.4 kind/tab wiring + session test | 2 h |
| 5 | 3.5 polish (byMute) — decide from the spike | 2 h |
| 6 | Manual testing on macOS/Windows/Linux + screenshots | ½–1 day |
| 7 | Docs, commits on feature branches (fork only) | 1 h |

Total ≈ 2.5–3 days with a real call to test against, which is the only schedule item that can't be compressed.

Definition of done: a Dialpad call in Chrome offers a recording, records both sides, transcribes with the other side's lines named after whoever Dialpad shows talking (Them when it shows nobody), stops when the call ends, keeps Meet/Zoom/Teams behaviour unchanged, and the log excerpts and screenshots from §5 are kept with the branch.

---

## 8. Out of scope (say so in the issue)

- The Dialpad **desktop app** (Electron, `com.dialpad.dialpad` / `Dialpad.exe`) — same reader, extra id mapping; a follow-up once the browser path is proven.
- Reading Dialpad's own live transcript/recording instead of capturing audio (that would be server-side AI and breaks Yogurt's local-only promise).
- Dialpad's "AI notes"/summary API, hold music handling, large-meeting (>10) layouts, and SIP dial-in participants.
- Linux call-window stop (pre-existing gap, separate change).
