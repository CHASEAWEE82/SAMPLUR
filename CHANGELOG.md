# SAMPLUR — Development Changelog

This file is Claude's persistent paper trail for how SAMPLUR was built. It replaces the practice of
writing narrative history into code comments (which used to leak into "View Page Source" for anyone
visiting samplur.io). The deployed `index.html` now ships with all `//`, `/* */`, and `<!-- -->`
comments stripped out — this file is where that history lives instead.

**How this file is maintained:** every session, new work gets a dated entry appended to the bottom
under "Recent Changes." Older entries below are a condensed reconstruction of the full project
history (600+ tracked rounds) at the time this file was created, September 2026.

---

## Open Issues

- **Continuous audio cutout / stutter** (in progress — task #637): what started as an "FX tab
  scroll cutout" turned out to be a general audio-engine issue, not a rendering/paint bug. Chase
  confirmed the glitch happens with zero scrolling and zero interaction (just letting the sequencer
  play while sitting on the FX tab), and also happens — more mildly — on every other tab too. Root
  cause traced via DevTools + direct empirical benchmarking to `retriggerFX`: it built a brand-new
  `Tone.Player` + `Tone.AmplitudeEnvelope` (plus Tone.js's internal option-parsing and graph
  cycle-detection overhead) for every single note played, then disposed them a moment later. Measured
  in an isolated benchmark: reusing pooled voice objects instead of constructing fresh ones is ~122x
  faster per note (2.9µs vs 358µs). Real voice pooling has now been implemented and deployed (see
  "September 2026" below) — **awaiting Chase's retest on samplur.io** to confirm the cutouts are
  gone before this task is marked complete. Separately flagged but not yet fixed: `buildAudioChain()`
  — which tears down and rebuilds a track's entire filter/EQ/pan/volume/envelope signal chain from
  scratch, including a brand-new `Tone.Player` — is called on *every single tick* of the Sample
  Controls EQ, filter, saturation, envelope (ADSR), and pitch sliders while dragging, not just on
  release. That's a second, likely significant source of the "glitches everywhere, worse when
  interacting" pattern Chase described, but it's a separate, larger change (would need the same
  update-live-instead-of-rebuild treatment `liveSetVolume`/`liveSetPan` already get) and hasn't been
  touched — need to check in with Chase before taking it on.

---

## Major Development Phases

### 1. Console/Hardware Visual Redesign
The entire UI was reworked from flat/generic web UI into a "premium hardware console" aesthetic:
bevel-and-glow push buttons for Mute/Solo/Steps/transport, sunken-ditch slider tracks for
Mixer/Sample Controls faders, console-style segmented switchers (TRIGGER/QUANTIZE/MODE), wired
FX pill connectors, glass-covered digital patch-selector panel, and unified caret/close-X styling
app-wide. Iterated over many rounds to tune glow intensity, bevel depth, and selection-stroke
crispness (settled on a plain 1px green stroke with no glow).

### 2. Effects (FX) System
Started with a broken Reverb (rebuilt) and grew into a full modular FX chain: drag-to-reorder pills
with wire connectors, per-effect settings gear icons, and new effect types added over time — Glitch,
Tremolo, Chorus, Bitcrusher, Ring Modulator, Stutter/Reverse-chop, and a mastering EQ. The FX picker
was redesigned multiple times (clean neutral list → digital hardware-screen style → category
grouping) and the chain was verified to actually affect the real audio signal path, not just the UI.
FX tab layout went through several structural passes: side-by-side columns → vertical stacking per
track → horizontal effect chains wired together within each row.

### 3. Mobile Redesign (extensive, multi-month effort)
Mobile started as a rough adaptation and was rebuilt almost entirely: a unified bottom bar
(Browser/Patterns/Controls), floating Play/Pause/Stop, a slide-open popup keyboard (after several
failed attempts to find the real root cause of invisible piano keys), full-screen hamburger menu,
drawer-based Sample Browser and Sample Controls (push-content vs. pure-overlay, tuned per panel),
touch drag-to-reorder tracks, long-press context menus, and a full Mixer redesign for narrow screens
(vertical rotated labels, no-scroll fit). Many rounds were spent fixing audio crackling/dropouts and
wake-lock/fullscreen re-entry specific to mobile Safari/Chrome.

### 4. Guided Tutorial System
A full onboarding tutorial was built step-by-step (17 steps covering keyboard, Sample Browser,
Sample Controls, Mixer, FX, Patterns, Steps, Notes, Chords, Velocity, Transport, Loop, Record, Play)
with a highlight-ring/fog system that had to be made scroll-aware, viewport-clamped, and mobile/
desktop-aware independently. Went through 85+ rounds of positioning fixes (info cards covering
controls, wrong tabs lighting up, highlight rings drifting off-screen, fogging bugs).

### 5. Export System
Rebuilt from a small dropdown into a full render pipeline: format/folder picker, real progress bar
(fixed a stuck-at-92% bug and a false-timeout bug on long multi-pattern renders), abort support,
premium visual redesign, and — as a distinctive touch — a small playable retro shoot-em-up mini-game
shown during render waits (complete with score, lives, explosions, and music).

### 6. Patterns System
Added a full multi-pattern data model: per-pattern step counts, clone/delete with undo, drag-reorder,
right-click/long-press context menus, per-pattern colors (carried over on clone), and Pattern Mode
(assign a keyboard key to trigger a pattern) including Mute Pattern and double-tap-Stop-returns-to-P1
behavior.

### 7. Audio Engine / Performance
Multiple deep investigations into audio crackling, cutouts, and stutter — root causes found and fixed
included: unthrottled visual rAF loops competing with Tone.js scheduling, WaveShaper nodes running
even at zero saturation, tab-focus-correlated main-thread jank, and pattern-switch playhead
jump-back/repeat bugs. A Performance Mode setting was added to let users trade visual fidelity for
audio stability. The most recent open item (FX tab stutter) is a continuation of this line of work —
see "Open Issues" above.

### 8. Settings Panel
Rebuilt multiple times: tabbed layout with fixed-height panels, premium metallic/blurred background,
full-bleed width, Performance Mode + Background Visual toggles, MIDI/USB controller connect button,
and a dedication section for Karyn Jeanne with a donate button (custom ribbon icon, confetti
celebration animation on click).

### 9. Save/Load/Export-file Infrastructure
Real folder-based project switching, first-time-save location prompts, auto-save on repeat saves,
protection against ever silently overwriting the built-in demo project, and an unsaved-changes
indicator dot.

### 10. Misc. Quality-of-life
QWERTY typing-piano mode with record-to-pattern, keyboard shortcuts surfaced in context menus and
Settings, chord generator reflecting the currently selected step's chord, sample drag-and-drop to
replace an existing track's sound, and a cube-roll logo entrance animation with a new premium
app-wide font.

---

## Recent Changes

### September 2026
- Diagnosed and fixed the FX-tab stutter's most likely root cause: throttled the previously-unthrottled
  header live-waveform `requestAnimationFrame` loop to ~30fps (matching the existing background-blob
  throttle pattern) and additionally paused its canvas draw while the FX tab is active. Awaiting
  Chase's confirmation this resolves the issue.
- Stripped all internal narrative comments (`//`, `/* */`, and `<!-- -->` inside generated HTML
  strings) from the deployed `index.html` after Chase discovered our conversation history was
  readable via View Page Source. Built a hand-written recursive-descent JS tokenizer to do this
  safely (regex-based stripping is unsafe around strings/template literals/regex literals) — caught
  and fixed a real bug in the first version where nested braces inside `${...}` template
  interpolations could desync the parser and cause it to silently skip some comments. Verified via
  syntax check, structural token-count comparison (function/getElementById/addEventListener/classList
  counts against the original), and an idempotency re-run. File size dropped from ~1.75MB to ~713KB.
  This CHANGELOG.md was created as the replacement "paper trail," per Chase's request, so the shipped
  code no longer needs to carry that history.
- Chase confirmed the general FX-tab stutter stopped, but reported a new, more specific symptom:
  audio cuts out while actively scrolling the FX tab, and recovers the instant scrolling stops. No JS
  scroll listener exists for that tab, so the cause is almost certainly paint cost: each FX chain row
  stacks several box-shadows/gradients plus an SVG wire overlay, none of which were promoted to their
  own GPU compositor layer, so the browser was re-painting all of that on every scroll frame — main-
  thread work competing with Tone.Transport's JS-driven note scheduling for the same frame budget.
  Fix: added `will-change:transform; transform:translateZ(0)` to `.fx-row` so each row's shadows/
  gradients get rasterized once into their own layer and scrolling just repositions that layer instead
  of repainting it. (Considered `content-visibility:auto` first but reverted it — it would skip layout
  for off-screen rows, which breaks the one-time wire-connector geometry measurement that runs right
  after render for any row below the fold.)
- That per-row layer-promotion fix did not resolve it — Chase reported the same ~2 second cutout while
  scrolling. Asked for one more short, tightly-scoped Performance recording (record, switch to FX,
  scroll for a few seconds, stop), which gave much clearer data than the earlier long recording.
  Findings: "Commit" (452ms self) and "Layerize" (110ms self) were the single largest costs in the
  whole recording — almost certainly caused by the previous fix itself: promoting every FX row to its
  own GPU compositor layer (instead of one layer for the whole scrollable panel) meant Chrome had to
  manage and composite many separate layers during scroll, which is more expensive than not promoting
  anything at all. Reverted the per-row promotion and moved `will-change:transform` to the single
  `.fx-view` scroll container instead (the standard one-layer-per-scroller approach). Separately, the
  profile also showed real, structural cost in Tone.js's own node-construction internals (deepMerge,
  createGain, connect/disconnect) driven by our own `retriggerFX` function, which builds a brand-new
  Tone.Player + Tone.AmplitudeEnvelope for every single note played rather than reusing pooled voices —
  this is likely eating into the CPU headroom at baseline, making the tab lower-margin for any
  additional main-thread cost (like scroll) to tip into an audible glitch. Flagged as a larger,
  separate follow-up (voice pooling) rather than attempting it blindly — too risky to change the live
  audio engine's voice allocation without dedicated testing.
- Chase retested: the scroll-cutout is still happening — the single-layer `.fx-view` fix did NOT
  resolve it (initial "no it stopped" was a miscommunication, corrected immediately after). This means
  two different CSS/layer-based theories in a row (per-row promotion, then single-container promotion)
  have both failed to fix the actual audible glitch, which is a strong signal the paint/compositing
  theory is likely wrong, or at least not the dominant cause. Tried to reproduce it directly by driving
  samplur.io in the in-app browser pane myself (loaded the demo project, played it, switched to FX,
  scrolled) so Chase could just listen instead of using DevTools again — this didn't work well in
  practice: synthetic mouse/scroll input requires the panel to be visibly on Chase's screen, which
  conflicts with him listening/working elsewhere, and a programmatic `scrollTop` simulation (used when
  the panel was hidden) only produced a single 69ms long-task — nothing like the real ~2s glitch — so
  it isn't a reliable stand-in for genuine user-driven scroll. Also caused real confusion: closing the
  in-app browser panel wasn't obvious, and audio kept playing from it after Chase had already closed
  his actual Chrome, worried he had no way to stop it. Panel is now closed. Lesson: don't drive
  Chase's browser for audio-reliant debugging again without a clear, tested way to stop it, and prefer
  having Chase test in his own real Chrome tab (samplur.io as normal) with plain yes/no confirmations
  rather than trying to reproduce this myself. Next step: another short, tightly-scoped Performance
  recording from Chase on the CURRENT (reverted) code, since the previous recording's "Commit/Layerize"
  finding was likely an artifact of the per-row promotion fix that was live at the time, not a
  finding that necessarily still applies now that it's been reverted.
- Chase provided a fresh recording on the reverted code. "Commit" (241.5ms) and "Layerize" (104.1ms)
  were both still present at similar magnitude to before, confirming they were NOT an artifact of the
  reverted fix — they're just baseline scroll cost, and neither layer theory was ever the real cause.
  New finding this round: "Recalculate style" (103.2ms), "Hit test" (97.9ms), and "Event: pointerover"
  (19.8ms self / 175.3ms total) all showed up prominently — these point to CSS `:hover` recalculation,
  not compositing. When scrolling with a mouse/trackpad, the cursor stays still while content moves
  underneath it, so the browser continuously re-evaluates which element is "hovered" as different FX
  pills and rows slide past a fixed cursor position. `.fx-row:hover` and `.fx-slot:hover` both change
  background gradients and box-shadows (and `.fx-slot:hover` also does `transform:translateY(-1px)`),
  so every pill the cursor passes over during a scroll triggers a real style recalc + repaint — on a
  dense chain of pills, that's a lot of them in quick succession. This is a genuinely different theory
  from the two failed layer/compositing attempts. Fix: added a `scroll` listener (capture-phase on
  `document`, filtered to `.fx-view` targets — scroll events don't bubble but capture-phase listeners
  on ancestors still see them) that adds an `is-scrolling` class to the scrolling `.fx-view` and a
  matching CSS rule (`.fx-view.is-scrolling .fx-row, .fx-view.is-scrolling .fx-slot{pointer-events:
  none;}`) so rows/pills can't register hover at all while actively scrolling — removed via a 150ms
  debounced timeout after scrolling stops. This helped, but Chase reported the cutout kept happening
  even with zero scrolling — and, once asked directly, confirmed it also happens (more mildly) on
  every other tab, not just FX. That ruled out scroll/paint/hover as the real cause and reframed this
  as a general audio-engine problem. Confirmed via DevTools recordings that `retriggerFX` — which
  builds a fresh `Tone.Player` + `Tone.AmplitudeEnvelope` for every note and disposes them ~a second
  later — was the dominant, consistent cost across every recording, scrolling or not.
  Before touching the live audio engine, tested two theories empirically in an isolated benchmark
  (Tone.js loaded standalone on a blank page, not samplur.io itself, specifically to avoid a repeat of
  the earlier in-app-browser audio-confusion incident): (1) constructing `Tone.AmplitudeEnvelope` with
  positional args instead of an options object, to skip Tone's `deepMerge`/`optionsFromArguments`
  overhead — measured *slower* (487µs vs 419µs/call), so this was NOT deployed; (2) reusing one pooled
  envelope via `.set()` instead of constructing+disposing fresh each time — measured ~122x faster per
  note (2.9µs vs 358µs, N=3000). Reported both findings honestly to Chase (including that the first
  idea he'd approved didn't pan out) and, with his explicit go-ahead, implemented real voice pooling:
  - Each track now lazily grows a small pool of `{player, env}` voices (`track.voicePool`) instead of
    constructing a new pair per note. `checkoutTrackVoice()` reuses a free slot if one exists, or
    builds a new one (still just once per concurrent voice ever needed, not once per note) and
    connects it to `track.chain.eq`. `releaseTrackVoice()` just flips a `busy` flag back to false
    instead of disposing anything.
  - `retriggerFX()` rewritten to check out a slot, reset the player's reverse/playbackRate and the
    envelope's ADSR via `.set()` (both cheap parameter writes, no construction), and release the slot
    back to the pool on its existing cleanup timer instead of calling `.dispose()`. All existing
    polyphony/voice-management logic — `MAX_VOICES`/`registerVoice`/`unregisterVoice` stealing,
    MONO-mode voice-stealing, choke groups, ping-pong reverse — was left completely untouched, since
    those all just hold references to the same `{player, env}` objects and don't care whether the
    objects are pooled or fresh.
  - Because pooled voices persist for the life of a track instead of self-disposing after each note,
    added `disposeTrackVoicePool()` and wired it into every place a track's chain gets torn down or a
    track goes away, so nothing leaks: `buildAudioChain()` (covers sample replacement and every
    EQ/filter/envelope/pitch edit, which already fully rebuilds the chain those voices connect to),
    `deleteTrackFlow()` (track removed), and `applyPatchData()` (project load, which wipes
    `state.tracks` wholesale).
  - Verified with `node --check` on the extracted script, then a standalone functional test (fake
    Player/Envelope stand-ins, since this needs no real audio) asserting: sequential notes reuse the
    same slot with no new construction; overlapping notes get distinct slots instead of colliding;
    `disposeTrackVoicePool` empties the pool and disposes every voice; a fresh checkout after disposal
    connects to the current `chain.eq`; and releasing an already-disposed/detached slot never throws.
    All assertions passed.
  - Chase retested: pooling did NOT fix it — cutouts still happening on both the FX tab and the
    Patterns tab. Asked for one more fresh Performance recording now that pooling was live, to see
    what's actually dominant now that the per-note construction cost is gone. This paid off: the
    Bottom-Up view showed one single call frame — the document-level `mousemove` listener that drives
    step-tile paint-dragging in the Patterns grid (`document.addEventListener('mousemove', ...)` around
    line 6785) — accounting for 494ms self / 4,081ms total, which is 68.9% of the ENTIRE recording's
    main-thread time. That handler is supposed to early-return instantly when the user isn't actively
    dragging a step tile (`if(!paintGesture) return;`), so a total time 8x higher than its self time
    meant it was running its full body (a synchronous `document.elementFromPoint()` hit-test plus DOM
    traversal, on every single pixel of mouse movement) far more often than it should. Root cause: the
    drag-state flag (`paintGesture`) is only cleared by a `document` `mouseup` listener — if a
    click-drag on a step tile ends with the mouse button released outside the browser window (over
    another app, a taskbar, anywhere off-page), `mouseup` never fires inside the page, and
    `paintGesture` stays stuck non-null for the rest of the session. From that point on, every mouse
    movement anywhere on the page, on any tab, forces a synchronous layout hit-test — exactly matching
    "cuts out for a few seconds, comes back" (whenever the mouse moves) and "happens on every tab, worse
    on some" (however much you happen to move the mouse there). The exact same pattern existed
    verbatim for the STEPS mini-keyboard's note-painting drag (`notePaintGesture`, ~line 6853). Fixed
    both: added a check in each `mousemove` handler that clears the stuck gesture the instant it sees
    the mouse button is no longer actually held (`(e.buttons&1)===0`), refactored the cleanup logic
    into named `endPaintGesture()`/`endNotePaintGesture()` functions (still fires the same undo-history
    recording as a normal mouseup, so no data loss), and additionally wired both to `window`'s `blur`
    event as a second safety net (covers alt-tab/cmd-tab away mid-drag). Checked other drag-state flows
    for the same pattern — the FX-chain reorder drag (`fxDragState`) uses native HTML5
    `dragstart`/`dragend`, which the browser guarantees fires exactly once regardless of where the drag
    ends, so it isn't vulnerable to this. Verified with `node --check` on the extracted script.
    Chase retested: still glitching on both FX and Patterns tabs. Asked him to zoom the DevTools
    timeline into one of the visible CPU spikes and screenshot the expanded call stack for just that
    moment (rather than the whole-recording aggregate, which was averaging real spikes out against long
    quiet stretches). That flame graph showed, right at the glitch: a Major GC event, immediately
    followed by a Tone.Transport tick (`On message` → `_tick` → `retriggerFX`) with THREE native
    `constructor` calls nested under each `retriggerFX`/`start`. Confirmed this native construction is
    NOT something JS-side pooling can remove — a native `AudioBufferSourceNode` can only ever be
    started once by Web Audio API design, so Tone.Player has to build a fresh one internally on every
    `.start()` call no matter how much the wrapper object is reused. That part is an accepted, fixed
    cost. What IS fixable: the app runs three separate `requestAnimationFrame` visual loops (header
    live-waveform, background "blobs," and a background spectrum canvas) — but only the header one had
    ever been throttled back (in an earlier round, when it was found running unthrottled at 60fps and
    eating ~66% of main-thread time). The background spectrum loop (`initBgSpectrum`, canvas showing
    animated bars/waves reacting to the mix) was still running fully unthrottled at native frame rate,
    on every tab, forever, polling every track's `Tone.Meter.getValue()` every single frame — each call
    allocates internally, so this was a steady, continuous source of garbage collection pressure
    exactly the kind that produces the Major GC seen in the flame graph. Fixed: added the same
    skip-every-other-frame throttle (`bgSpecFrameParity`) already used by the other two loops, cutting
    its frame rate and meter-polling rate roughly in half — same technique, same visual result (already
    smoothed with a lerp, so a frame of extra latency is imperceptible), consistent with the header fix
    from before. Verified with `node --check`.
    While investigating, also discovered `initBgVisual()` (the original music-reactive "blobs" system —
    colored gradient DOM elements meant to pulse/scale with the beat) is dead code: the function is
    fully defined, including its own already-throttled draw loop, but is never called anywhere in the
    file. Its blob `<div>` elements are still created every render via `syncBgBlobCount()`, and the base
    CSS sets their opacity to 0 by default — only the dead `initBgVisual()` code would ever raise it —
    so they've been sitting in the DOM fully invisible. What actually renders as "the background
    animation" today is the separate spectrum canvas (`initBgSpectrum`), added later, which apparently
    replaced the blobs without the old system being removed. Flagged to Chase as a possible cleanup
    (not touched — out of scope for the audio-glitch fix, no measurable performance cost since it's
    dead code that never runs).
    Chase retested after the spectrum throttle: still glitching, though possibly slightly less intense
    (not certain, could be a fluke). Took three zoomed-in screenshots of live CPU spikes. One showed a
    single `draw()`/`Animation frame fired` call taking ~90ms — while the app is only budgeted ~16-33ms
    per frame. Another showed the real breakthrough: an internal Tone.js frame ("_drawLoop", not our
    code — grepped the file, doesn't exist here, this is Tone.js's own private per-frame callback
    processor) firing SIX-PLUS times back to back within a single animation frame, each one triggering
    a full `refreshTracksForPatternSwitch()` (rebuilds the entire step ruler + every track's step-cell
    DOM) and/or `paintPlayhead()`/`paintPlayingKeys()` (scan every `.step-grid`/`.mini-keys`/keyboard
    element in the document). Root cause: `startSequence()`'s per-step callback schedules all three of
    these via `Tone.Draw.schedule(fn, time)` on literally every sequencer step. Tone.Draw is designed to
    guarantee every scheduled visual callback eventually fires, synced to its audio time — so if the
    main thread falls behind by even a few steps (from anything: a GC pause, a heavy render, even the
    background-visual cost fixed a moment ago), Tone.Draw catches up by firing ALL the backlogged
    callbacks synchronously in one burst on the next frame. Since each of those callbacks does real,
    non-trivial DOM work, the catch-up burst itself takes long enough to make the NEXT frame fall
    behind too — a compounding cascade that would keep re-triggering for a few seconds before clearing,
    matching Chase's own description ("comes and goes randomly, lasts a few seconds") almost exactly.
    Important: none of this ever affected when notes actually play — `retriggerFX` is scheduled and
    driven directly by `Tone.Transport`, completely separate from this visual-callback path. Fixed with
    a coalescing/"latest wins" pattern: each of the three draw calls now captures a token counter at
    schedule time and only actually runs if it's still the most recently scheduled one by the time
    Tone.Draw gets around to firing it — so a backlog only ever paints its final, current state once,
    instead of replaying every stale intermediate step. Verified the coalescing logic in an isolated
    Node simulation (backlog-burst case: 5 scheduled paints → only the last one fires; normal
    non-backlogged case: all paints still fire individually, unchanged) before deploying, plus the
    standard `node --check` syntax pass.
    Chase retested: the Draw-coalescing fix did NOT resolve it either — same symptom, no improvement.
    At this point three real, verified, independently-correct fixes (voice pooling, spectrum throttle,
    Draw coalescing) had all shipped without eliminating the reported glitch, which meant none of them
    were the true dominant cause. Chase then supplied the key piece of testimony that reframed the whole
    investigation: "sounds fine when I'm not on the samplur chrome tab. As soon as I'm back it's
    glitching." Asked him for a specifically-targeted recording: hit record, play, switch to another tab
    for 5-10s, switch back, stop right after hearing the glitch. He delivered exactly that, and the
    result was unambiguous — the Frames row showed a single **15,107.2ms (15+ second)** gap flagged red,
    lining up exactly with the tab switch. Immediately after it, the flame graph showed Tone.js's
    internal `forEachTickBetween`/`_iterate`/`toSeconds`/`getTicksAtTime`-style scheduling-clock code
    running a large, dense burst of time-conversion work.
    Root cause: `Tone.Transport`'s scheduling clock runs on a Web Worker specifically so it's immune to
    the throttling Chrome applies to a backgrounded tab's main thread — which is exactly why the audio
    itself never actually stopped or drifted while Chase was on another tab. But the *main thread's*
    handling of the Worker's tick messages IS throttled while hidden, so a backlog of unprocessed ticks
    piles up for the whole time the tab is hidden. The instant the tab is refocused, the main thread
    processes that entire backlog in one shot — and because our `Tone.Sequence` callback (in
    `startSequence()`, ~line 9517) calls `retriggerFX()` directly and synchronously for every step, every
    single step that was "due" during those 15 backgrounded seconds fired its notes back-to-back in a
    compressed burst the moment focus returned. That's the actual "crash"/cutout Chase was hearing — not
    a performance stutter, but dozens of notes intended to play across 15 real seconds all firing at
    once. Confirmed this theory with Chase before building anything, and asked specifically whether
    background audio should keep playing accurately (matching real elapsed time, silently skipping what
    was missed) or pause entirely while hidden — he chose the former: keep playing accurately in the
    background, and make the return-to-tab moment resync cleanly instead of crashing through the
    backlog.
    Fix: added a staleness guard inside the `Tone.Sequence` callback. Tone.js passes each callback
    invocation the exact `time` (AudioContext time) that step was scheduled to play at — under normal
    healthy playback this is always slightly *ahead* of `Tone.now()` (that's how Web Audio scheduling
    avoids jitter: everything is scheduled a little into the future). During a catch-up burst, by
    contrast, `time` is *behind* `Tone.now()`, because the step's real moment has already passed while
    the main thread was frozen. Added `const isStaleCatchUpStep = (Tone.now() - time) > 0.25;` at the top
    of the callback, and gated the actual `retriggerFX()` calls behind `!isStaleCatchUpStep` (the
    `pat[stepIdx] && !track.muted && (!anySolo||track.solo)` shouldPlay check now also requires
    `!isStaleCatchUpStep`). Cursor/pattern-switch/loop-mode state still advances normally every step
    regardless of staleness, so the sequencer's position stays correct — only the *audible* note-trigger
    is skipped for backlog steps, since the user wasn't listening during the gap anyway. This also
    incidentally shrinks the catch-up burst's CPU cost, since `retriggerFX` (voice checkout, player
    start, envelope scheduling) is real work and skipping it for every stale step means the burst has far
    less to do — likely helps with the stall itself, not just the audible crash.
    Verified with `node --check` on the extracted script. Not yet verified via isolated simulation (the
    fix is a single boolean guard on an existing, already-tested code path, low-risk enough that the
    standard reproduction retest — play, switch tabs away 5-10s, switch back, listen — is the right
    verification here).
    Chase retested: still glitching, mostly on the FX tab, a little on Patterns — but he reported a huge
    clue: turning on Performance Mode AND setting Background Visual to OFF together eliminated the
    cutouts entirely, especially on the FX tab. Since Performance Mode already fully short-circuits the
    background-spectrum loop on its own (returns at the very top of `draw()`, line ~11896) and Visual OFF
    does too (returns right after the canvas clear, before any meter polling, line ~11904), that alone
    explained an overall improvement but not why FX specifically benefited more than other tabs — so
    audited every other rAF loop in the file for anything FX-specific that wasn't already covered by
    Performance Mode or the standard throttle pattern. Found one: the live level meter inside the FX
    effect settings popover (opened via an effect's gear icon — `openFxSettingsPopover`, meter loop at
    ~line 8911) was the one animation loop in the entire app that had neither the ~30fps
    skip-every-other-frame throttle every other loop uses, nor any `perfModeEnabled` check at all. While
    that popover is open it called `Tone.Meter.getValue()` (an allocating call, per the earlier
    background-spectrum investigation) and wrote to two DOM properties, unconditionally, on literally
    every single animation frame. Since this only exists on the FX tab (it's the per-effect settings
    popup), it's a plausible real contributor to "FX tab is worse" whenever that popover is open. Fixed
    to match the pattern used everywhere else: added `fxMeterFrameParity` skip-every-other-frame
    throttling and a `perfModeEnabled` early-return, so it now behaves consistently with every other
    meter loop in the app and actually respects Performance Mode. Verified with `node --check`.
    Flagged honestly to Chase: this explains a real, previously-unguarded cost specifically on the FX
    tab, but since it only runs while a settings popover is open, it may not fully explain a "constant"
    glitch with no popover open — **next diagnostic step if this doesn't fully resolve it** is a fresh
    zoomed Performance recording taken specifically on the FX tab with no popover open and Performance
    Mode OFF, to see what's left once this loop is no longer a variable.
    Chase retested: no change ("everything is still running glitchy"). He supplied a new zoomed
    recording, this time of a click on the Play button itself, and it showed something new and
    concrete: inside a single "Event: click" task, TWO full "startPlayback -> startSequence ->
    constructor" chains ran back-to-back, each one fully disposing and reconstructing the entire
    256-step `Tone.Sequence`. Root cause: the Play button's click handler is `async` (`await
    Tone.start()`), and `playing` isn't set to `true` until `startPlayback()` runs *after* that await
    resolves — so a fast double-click (or any duplicate click landing before the first one's await
    finishes) has both invocations see `playing===false` and both proceed to call `startPlayback()` ->
    `startSequence()`, doing the same expensive construction twice in a row synchronously. This is a
    genuinely different bug from every prior theory this session (background-spectrum throttle, Draw
    coalescing, tab-visibility catch-up, FX-popover meter loop) — none of those explain two full sequence
    rebuilds stacking inside one click. Fixed with a re-entrancy guard: a `playClickInFlight` flag set the
    instant the handler starts and cleared in a `finally` block, so any click landing while a previous one
    is still awaiting `Tone.start()` is ignored instead of racing through to a second `startPlayback()`
    call. This protects every path that triggers a click on the Play button (mouse click, the Space-bar
    shortcut, the mobile FAB's synthetic `.click()`), since they all funnel through this one handler.
    Verified with `node --check`.
    **Awaiting Chase's real-world retest** before task #637 is marked complete.
    Breakthrough: Chase noticed the glitch does not happen on the built-in demo project, only on his
    own in-progress song. This decisively narrows the cause to something specific to that project file
    (scale, a heavy/legacy field, an unusually large pattern/track/FX count, or similar) rather than a
    general engine bug — every fix attempted so far (voice pooling, spectrum throttle, Draw coalescing,
    tab-visibility stale-step guard, FX-popover meter throttle, play-click race guard) would apply
    equally to the demo project, so their failure to resolve the symptom is now explained: none of them
    were ever the actual cause for this specific file. Also worth noting: Chase observed the glitch
    seems milder with DevTools open, which is consistent with Chrome sometimes reducing throttling on an
    actively-inspected tab — meaning DevTools recordings may have been *masking* the real severity this
    whole time rather than reliably capturing it. **Next step**: examine Chase's actual project save
    file directly (not just DevTools recordings) to find what's structurally different/heavier about it
    versus the demo — likely track count, FX-per-track count, pattern count/step counts, or a stale/
    oversized field left over from months of format changes.
    Chase uploaded his actual project file (demo2.sam, 2.68MB). Parsed it directly with Python instead
    of guessing from screenshots:
    - Confirmed the file embeds full audio for every track (an "audio" field, 50KB-420KB of encoded
      data per track, ~2.15MB total) with sampleName/handleId both null -- meaning this file predates
      or fell through the "reference sample files instead of embedding" feature (task #47) and can't
      relink to disk. Flagged as a separate, real issue worth fixing on its own (bigger/slower to save
      and load than it should be), even though it doesn't look like the direct cause of the runtime
      glitch.
    - Confirmed the song is genuinely dense: 10 tracks, 33 patterns, chords used throughout (up to
      6 simultaneous notes per chord), 8 of 10 tracks running their own FX (reverb/delay/compressor/
      distortion/stutter) plus a 3-effect master bus. Computed actual simultaneous-note counts per step
      across every pattern: several patterns (P1, P21, P14, P20, P19, P13, P16, P18) all peak at exactly
      step 13, with P1 and P21 hitting 15 simultaneous note-triggers on that one step alone -- each of
      which requires the browser to construct a fresh native Web Audio node (the same unavoidable
      per-note cost established earlier this session). Proposed this as the likely explanation and asked
      Chase to isolate-loop pattern P1 to test whether the glitch reliably landed on that recurring beat.
    - Chase tested it: confirmed the glitch reproduces fast/reliably on the busy pattern (matching the
      density theory), but is not rhythmically locked to one exact beat -- it feels random from loop
      to loop. This refines rather than disproves the theory: pattern P1 isn't just spiky at step 13,
      it's busy nearly every step (16/16 active steps, ~4.5 notes/step average) -- so there are many
      candidate moments where the note-construction cost is elevated, and whichever one happens to
      coincide with some other small incidental cost (GC, a paint cycle, anything) is the one that tips
      over into an audible glitch. That naturally looks random even though the underlying mechanism is
      consistent.
    - Chase's fresh P1-loop recording showed a genuinely new, real, fixable finding: a full
      Recalculate style -> Pre-paint -> Paint -> Layerize -> Commit cycle happening on/around the
      same ticks as the note-trigger bursts, with the Paint step showing many individual small paint
      regions. Traced this to paintPlayhead() (~line 9714): it's called once per sequencer step, for
      the entire time playback is running, and was calling document.querySelectorAll('.step-grid')
      and .querySelectorAll('.mini-keys') -- a full-document element search -- fresh, every single
      step, forever. That cost scales directly with total track count and DOM size: a small demo
      barely notices it, but a 10-track project pays a real, continuous, avoidable tax on every ~150ms
      tick for as long as it's playing.
    - Fixed: added _stepGridCache/_miniKeysCache, queried once and reused by paintPlayhead() instead
      of re-querying the DOM every step. Verified refreshTracksForPatternSwitch() (pattern switches)
      and the stepsOpen/minimize toggles all route through renderTracks() for any structural DOM
      change -- renderTracks() is the only place .step-grid/.mini-keys elements are ever actually
      rebuilt (wrap.innerHTML=''), so invalidating the cache at the top of renderTracks() is sufficient
      and safe; a plain pattern switch reuses the same grid containers and never needs to invalidate.
      Verified with node --check.
    Overall picture now: this song is simply more demanding than the demo (10 tracks, dense chords, 8
    active FX chains + master bus), and multiple real, structural per-step costs -- native audio node
    construction (unavoidable) and this DOM re-query cost (now fixed) -- scale with that density. No
    single "smoking gun bug" fully explains it; it's cumulative load from a genuinely bigger project.
    Awaiting Chase's retest, especially on the isolated-P1-loop reproduction case, to see whether the
    DOM caching fix meaningfully reduces frequency/severity even though the native-node-construction
    cost itself remains an inherent, unavoidable Web Audio cost that scales with the song's polyphony.
- Chase retested the caching fix on the isolated P1 loop: "kinda feels the same," with a fresh
  recording. That recording showed something new and important: multiple consecutive dropped frames
  (not one isolated spike) with heavy, clustered GC activity right in the same window -- one "Major GC"
  plus roughly five separate "C++ GC" entries all within under 100ms, landing right alongside the
  retriggerFX/note-construction burst. That's a much stronger, more direct signal than anything seen
  before: this is GC-pressure-driven, not just a DOM-query or paint-cost issue (both already fixed, and
  real, but evidently not dominant for this file).
  Went back into retriggerFX() (~line 3378, the single hottest function in the whole app -- called for
  every note of every chord on every step) looking specifically for avoidable per-note allocations, and
  found one: `env.set({attack:..., decay:..., sustain:..., release:...})` was building a brand-new
  plain object literal on every single note trigger, then handing it to Tone.js's generic `.set()`
  method -- built to handle arbitrary nested option shapes for any Tone.js class, so it does real
  type-checking/merging work internally on every call even though this object's shape never changes.
  `attack`/`decay`/`sustain`/`release` are plain settable properties on `Tone.Envelope` (not
  AudioParams), so direct property assignment (`env.attack = ...`, etc.) is exactly equivalent and
  skips both the object allocation and that generic merge machinery. Replaced the one `.set()` call with
  four direct assignments. On a dense song like Chase's (up to 15 simultaneous note triggers on a single
  step), this removes one allocation + one round of generic option-parsing per note, which could add up
  meaningfully given how much this path gets exercised. Verified with `node --check`.
  Being honest in this log the way Chase asked: this is a real, well-targeted fix, not a guess, but I
  don't know yet whether it's enough on its own -- native audio node construction itself (unavoidable,
  confirmed earlier) is still the floor cost per note, and this song asks for a lot of notes at once.
  **Awaiting Chase's retest.**

### Task #637 -- new lead: raw sample truncation clicks (not main-thread jank)

Chase retested the `env.attack=...` fix and reported it "maybe worse" -- and described the glitch
differently this time: not silence/dropout, but fast, random-sounding **crackling**, reproduced
reliably by looping the dense P1 pattern. He also sent fresh DevTools Performance recordings, this
time showing the Frames row landing close to a normal ~16-17ms cadence (not badly blocked) with a
"Profiling overhead" row visible in the trace -- i.e. some of what's showing up as "Event: mousemove"
activity in these recordings may partly be the DevTools profiler's own instrumentation cost, not
real production cost. Chase had already suspected this himself ("devtools open makes it run slightly
better"). Rather than chase a 6th main-thread-performance theory off another screenshot, went back to
the actual audio-signal code path this time.

Traced retriggerFX (the function that fires for every note of every chord on every step) end to end.
All 10 of Chase's tracks in his real project use ONE SHOT mode. In that mode, `p.start(time,
startOffset, dur)` passes a native `duration` argument straight to the underlying
AudioBufferSourceNode, which makes the browser hard-cut the raw sample waveform the instant that
duration elapses -- a native, sample-accurate truncation. If the sample's waveform isn't at (or very
near) a zero-crossing at that exact cutoff point -- true for the overwhelming majority of real
recorded audio -- that cut is an audible click (a "pop"), completely independent of whatever the
downstream Tone.AmplitudeEnvelope's attack/decay/sustain/release is doing, because the envelope only
shapes gain riding on top of a signal that's already been chopped upstream. Same risk exists on the
leading edge if the start offset itself isn't at a zero crossing. With up to 15 simultaneous notes
per step in Chase's file (per the earlier demo2.sam analysis), you get up to 15 of these clicks
landing within the same fraction of a second -- which is exactly what "fast, random-sounding
crackling, worse on dense patterns" sounds like, and it would have been completely unaffected by
every main-thread-performance fix done so far (voice pooling, spectrum throttle, Draw coalescing,
stale-catch-up-step guard, FX-meter throttle, click race guard, playhead DOM caching, env direct
assignment) -- which is consistent with none of those five-plus fixes having audibly helped.

Checked for the standard fix and found it was never applied: Tone.Player has built-in `fadeIn`/
`fadeOut` properties specifically designed to prevent this exact class of click, by applying a short
internal gain ramp at the real start/stop boundary -- including the native duration-driven auto-stop
-- independent of the user-facing ADSR envelope. Grepped the whole file: neither property was set
anywhere.

Fix: set `player.fadeIn = 0.003` (3ms) and `player.fadeOut = 0.012` (12ms) on every Tone.Player
instance in the live playback path --
- `checkoutTrackVoice()` (~line 3379-3380): the pooled per-note voices retriggerFX actually plays
  through, on creation.
- `buildAudioChain()` (~line 3336-3337): `track.player`, used for full-buffer/preview playback.

12ms is short enough to be inaudible as a "fade" on a one-shot hit but long enough to smooth a hard
discontinuity. Verified with `node --check` and by grepping both call sites.

Being honest in this log the way Chase asked: this is a different *category* of fix than everything
tried so far on this task -- it targets an actual signal-level discontinuity in the audio graph
itself, not main-thread scheduling/GC/DOM cost, and it lines up well with the change in his symptom
description (dropout -> crackling) and with the P1-density correlation. But it's still unverified by
ear. **Awaiting Chase's retest** -- specifically whether the crackling character/frequency has
changed on the same P1-loop reproduction.

### Task #637 -- fadeIn/fadeOut retest result + a second, much bigger bug found

Chase retested the fadeIn/fadeOut fix on the P1 loop: still crackling, small pops here and there.
Not nothing, but not the fix either -- being honest about that.

He also did something very useful on his own: soloed tracks one at a time to isolate it. Crackle
reliably starts once 4 or more tracks are unmuted together, not before. Separately, he noticed that
side-scrolling the step grid while P1 plays makes the crackling/popping dramatically worse, and it
recedes back to baseline the moment he stops scrolling. Both are real, reproducible, user-driven A/B
results, not screenshot interpretation -- much stronger evidence than anything gathered so far.

Went looking for anything that would explain a hard-CPU-ceiling-style threshold (crackle only past a
certain simultaneous track count, worsens under any extra main-thread load) rather than another
per-note signal glitch, and audited every call site of `buildAudioChain()` -- the function that fully
disposes and reconstructs a track's entire live audio chain (filter, EQ, panner, volume, meter, the
whole FX chain, AND the entire note voice pool). Found it wired directly into the 'input'/mousemove
callbacks of the Sample Controls sliders and the pitch knob:

```
bindSlider(el,'eqMid', v=>{t.eq.mid=v; buildAudioChain(t);});
...
bindKnob(el.querySelector('#knobPitch'), v=>{ t.pitch = Math.round(v); buildAudioChain(t); ... });
```

A range `<input>`'s 'input' event and a dragged knob's mousemove both fire continuously -- many
times per second while dragging, not once on release. So dragging any EQ/filter/envelope slider or
the pitch knob while a pattern was playing was tearing down and rebuilding the ENTIRE native audio
graph for that track, repeatedly, mid-playback -- and because that rebuild disposes the voice pool,
it hard-kills (no fade, instant disconnect) any note that happens to be sounding on that track at
that instant, every single time it fires. This is a real, severe, previously-undetected bug, and
given this task's original name was "FX tab audio stutter" -- and the FX/Sample Controls tab is
exactly where a user would be turning knobs while listening -- this is a strong candidate for what
this task was originally about, independent of whatever is causing the P1-loop crackle specifically.

Checked the FX tab's own per-effect knobs (reverb decay, delay time, etc., in the FX settings
popover) for the same pattern -- they already use a proper `live.update(key,val)` path that patches
the existing live node instead of rebuilding, so that path was already correct. The bug was
isolated to the Sample Controls panel's EQ/filter/envelope/pitch controls only.

Fix: added `liveSetEq`, `liveSetFilterCutoff`, `liveSetFilterResonance`, `liveSetSaturation`,
`liveSetPitch` (~line 8360-8368) following the same already-correct pattern `liveSetVolume`/
`liveSetPan` used -- write directly to the existing live AudioParam on the current chain, no
teardown/rebuild, falling back to a full `buildAudioChain()` only when the chain doesn't exist yet,
or (saturation only) when the WaveShaper node needs to be inserted into the graph for the first
time. envAttack/envDecay/envSustain/envRelease don't touch any live node at all now -- retriggerFX
already reads track.env.* fresh on every note trigger (from the earlier direct-assignment fix), so
a plain value write is everything a new note needs; removed the buildAudioChain call from those
four entirely. Verified with `node --check` and by grepping every updated call site.

Being straight about where this leaves things: this fix is unambiguously correct and worth having
regardless of outcome, but I have NOT yet confirmed it explains the specific 4-track-threshold /
side-scroll-makes-it-worse pattern Chase found -- that still points toward some kind of standing
CPU-budget ceiling (more tracks = more permanently-connected native DSP nodes processing 24/7,
whether or not they're currently making sound) that I haven't pinned down yet. That's the next
thing to dig into if this doesn't move the needle. **Awaiting Chase's retest** on both: (1) the same
P1-loop/solo-4-tracks/side-scroll reproduction, and (2) whether dragging a knob/slider during
playback feels different now.

### Task #637 -- both recent fixes retested negative; new fix targets note-construction timing directly

Chase retested both recent changes: (1) fadeIn/fadeOut -- "still crackles the same," (2) EQ/filter/
envelope/pitch controls no longer rebuilding the chain per-tick -- "didn't notice much change."
Recording both honestly: neither fix is confirmed to help. Both were real, legitimate bugs worth
having fixed regardless, but neither is the dominant cause of what Chase is hearing on the P1 loop.

He sent a fresh batch of DevTools recordings alongside that result. The standout difference from
every previous recording: the Frames row is red/long (i.e. over-budget) across almost the ENTIRE
7.2-second capture, back to back, not just at isolated spikes like before -- the main thread is
running close to saturated for the whole clip. Zoomed into several of the repeating chunks: each one
is "On message" (the Tone.Transport Worker-clock tick landing on the main thread) -> ... ->
retriggerFX -> several parallel "start"/"_start"/"constructor" chains, and multiple of those chains
still show a real "constructor" call -- meaning checkoutTrackVoice() is still creating brand new
Player+Envelope pairs live, mid-playback, on a meaningful fraction of note triggers, not just
reusing pooled ones.

This directly explains the two behavioral facts from Chase's own testing: crackle appears once 4+
tracks are unmuted (more simultaneous notes per tick -> more chances the pool doesn't have a free
voice yet -> more live construction) and gets much worse while side-scrolling (extra paint/style
work stacking on top of a main thread that's already close to its per-frame budget from voice
construction). It also explains why nothing tried so far worked -- none of it touched *when* voice
construction happens, only auxiliary costs around it.

Root cause: `checkoutTrackVoice()` only builds a new pooled voice when there's no free slot, so the
pool naturally grows to its needed size DURING real playback, live, exactly when construction cost
is most expensive to pay. Added `trackMaxSimultaneousVoices()` (~line 3412) which scans a track's
`chordPatterns` across every one of its patterns (cheap -- just array-length checks) to find the
most simultaneous notes that track could ever need, and `prewarmTrackVoicePool()` /
`prewarmAllVoicePools()` (~line 3421-3432) which construct that many pooled voices up front and
release them straight back to the free pool -- no live node construction left to do once notes
start firing. Wired into `startPlayback()` (~line 9746), right before `Tone.Transport.start()`, so
every track's pool is already at its real ceiling before the clock ever ticks.

Known gap, said plainly: this covers the common case (press Play, pool built fresh before playback
starts). It does NOT cover editing a denser chord into a pattern while playback is already running
without stopping/restarting -- that could still trigger live construction. Didn't chase that edge
case yet since it's not what Chase has been testing. Verified with `node --check` and by grepping
every new function/call site.

Being honest about where this leaves the task: this is the most direct, mechanism-level fix so far
-- it targets the exact "constructor calls happening live during retriggerFX" pattern visible in
Chase's own newest recordings, not an inference from theory. But given two fixes in a row retested
negative, not claiming victory here either. **Awaiting Chase's retest** on the same P1-loop/
solo-4-tracks/scroll reproduction.

### Full-app deep audit begins (Chase asked for a no-limit pass, audio or not)

Chase confirmed: the voice-pool prewarm helped the baseline crackle during plain playback. The
knob-live-update fix (matching the slider fix) is untested yet on its own, but he reported
scrolling, hovering long enough to trigger a native tooltip, and dragging knobs/sliders in general
still crackle it. Rather than guess again, he asked for a full, unhurried audit of the whole app --
performance and correctness both, audio-related or not, "no matter how long it takes."

Set up a tracked task list (#642-#647) and started working through it systematically, mixing direct
investigation with Explore subagents to cover ground without blowing the working context budget on
an ~12,150-line single file. Findings and fixes so far:

**Event listener leak (bindKnob) -- fixed.** `bindKnob()` was attaching a PERMANENT
`window.addEventListener('mousemove'/'mouseup', ...)` pair every single time it ran, gated only by
an internal `dragging` boolean instead of ever actually being removed. It's called fresh on every
`renderSampleControls()` / `openFxSettingsPopover()` call, which fires on nearly every track switch,
slider change, and FX popover open -- so every one of those re-renders left the OLD knob's window
listeners behind forever (the DOM node gets garbage collected; a listener on `window` itself never
does). Over a real editing session this is an ever-growing pile of permanently-live mousemove
handlers, each running its cheap `if(!dragging) return` check on literally every mouse pixel moved
anywhere in the tab -- compounding on top of everything else competing for main-thread time.
Rewrote `bindKnob` (~line 9549) to match the same safe pattern every OTHER drag handler in this file
already used: attach mousemove/mouseup only for the duration of an actual drag, on the specific
mousedown that started it, remove both the instant it ends. No behavior change, just no more
permanent leak.

**FX settings popover stale-close leak -- fixed.** `openFxSettingsPopover()` (~line 8930) removed
the previous popover's DOM node directly instead of calling its real `close()` (which cancels its
meter's requestAnimationFrame loop, disposes its Tone.Meter, and removes its own document
mousedown/keydown listeners). Clicking straight from one effect's gear icon to another's skipped
that real close() entirely -- one leaked meter + rAF loop + listener pair per direct
effect-to-effect switch in the FX tab. Now calls the stored `openFxSettingsPopoverClose()` first.

**Track delete/clone-undo audio chain leak -- fixed, the biggest one found so far.** Confirmed via
targeted Explore-agent audit of every `new Tone.` / `buildFxLiveNode()` call site in the file (FX
effect dispose methods, `connectFxChain`/`rebuildMasterFx`, offline export bus builders -- all
independently confirmed clean). But `deleteTrackFlow()`'s delete action only called
`disposeTrackVoicePool(track)` -- never disposed `track.chain` (filter/EQ/panner/volume/meter/
fxIn), its FX chain, or `track.player`. Since that whole chain terminates at `masterVol` (the real
master bus), deleting a track and NOT undoing -- the ordinary case -- left its entire audio chain
permanently connected and processing with nothing left in JS that could ever dispose it. Same bug,
same shape, in the delete-flow's own redo-of-delete closure, and in `showCloneModal()`'s
undo-a-clone closure (clone a track, undo it, keep working without redoing -- leaks one full chain
per clone-undo). Added a shared `disposeTrackAudioChain()` helper (~line 3335, mirroring exactly
what `buildAudioChain()` itself already did at its own top) and wired it into all three leak sites
(~line 3343, ~7636, ~7641, ~7688).

**CSS: step-tile custom SVG cursor -- simplified (hypothesis-driven, not confirmed).**
`.step-cell:hover` (2 rules, ~line 696-697) used inline SVG data-URIs as custom pencil/eraser
cursors. This is the ONLY `:hover` rule in the whole stylesheet that applies to a potentially huge
number of elements at once (every step tile in the grid -- can be hundreds on a big song), versus
every other `:hover` rule in the file which only ever touches a handful of buttons/knobs/rows.
Swapping a decoded custom cursor image in and out as the pointer crosses from one tiny tile to the
next -- which also happens when the GRID scrolls under a stationary pointer, and matches Chase's
"scrolling makes it worse" report -- is a real, if unconfirmed, browser-level cost. Simplified to
plain `crosshair`/`cell` keywords. Cheap, safe, rules it out either way.

**CSS: box-shadow transition on the playhead highlight -- fixed, higher confidence.**
`.step-cell{...transition:background .1s ease,box-shadow .1s ease,border-color .1s ease;}` --
`.step-cell.playing` gets toggled on/off by `paintPlayhead()` on every single Transport step across
every visible track, continuously for the entire duration of playback, independent of anything the
user does with the mouse. With box-shadow in the transition list, every one of those toggles kicked
off a real ~100ms animated repaint on every affected cell instead of an instant style swap -- a
continuous, playback-linked cost, stacking directly on top of whatever else (note construction,
mouse activity) is competing for the same main thread at the same moment. This one runs the whole
time playback is happening, not just when the mouse moves, so it's a stronger candidate for the
baseline crackle specifically. Removed box-shadow from the transition list; background/border-color
(ordinary click/hover feedback, not a fast repeating loop) are untouched.

Remaining on the list: audit other drag controls for the same per-tick full-rebuild bug pattern
already found twice (mixer faders, waveform trim markers, FX effect knobs), then a broader
non-audio correctness pass (save/load, export, undo/redo, mobile, tutorial edge cases). Verified
everything above with `node --check` and manual grep confirmation of every call site touched.
Still in progress -- **not stopping here.**

## 2026-09-06 -- Full app audit (continued): 3 more per-tick full-rebuild bugs fixed

Continuing the full-app audit Chase authorized ("deeply investigate everything... no matter
how long it takes" -> "Full app audit -- everything, audio or not"). Task #645 (audit
rendering hot paths for other per-tick full-rebuild bugs) turned up 3 more instances of the
same bug pattern already found and fixed elsewhere this session (EQ/filter/envelope/pitch
sliders, VOL/PAN/PITCH knobs): an expensive full-panel DOM rebuild (`renderSampleControls()`)
was being called on EVERY continuous drag/input tick instead of once when the drag settles.
All three found and fixed:

1. **Mixer strip VOL fader** -- `setFromY()` (called on every `mousemove` tick during the
   fader drag) was calling `renderSampleControls()` on every tick. Moved that call out of
   `setFromY` and into `onUp()`, so it now fires once per drag, on release, same as the
   Sample Controls VOL knob fix earlier this session.

2. **Mixer strip PAN input** -- the native `<input type="range">` `'input'` listener (fires
   on every drag tick) was calling `renderSampleControls()` every tick. Split into two
   listeners: `'input'` now only does the cheap live updates (liveSetPan, readout text,
   fill-percent CSS var), and a new `'change'` listener (fires once, on release) does the
   full rebuild. This matches the exact pattern the existing `bindSlider()` helper already
   uses elsewhere in the file.

3. **Sample Controls Velocity Sensitivity slider** -- this one was never routed through
   `bindSlider()` at all, so it independently re-triggered a full panel rebuild on every
   `'input' ` tick. Rewired to the same `'input'` (live update) / `'change'` (full rebuild)
   split as everything else.

All three follow the same root cause identified earlier in this audit: this codebase has a
correct, already-proven pattern (seen in `liveSetVolume`/`liveSetPan` and the FX effect
knobs) of updating the live AudioParam/DOM directly on every tick and only doing the
expensive full rebuild once on settle -- but several controls, added at different times,
didn't follow it. This closes out the last known instances of that specific bug pattern
found by this audit.

Verified: extracted the main inline `<script>` and ran `node --check` (passed clean), plus
`grep` confirmation that all 3 edit sites landed as intended.

Not yet confirmed by Chase via retest -- these were flagged by static audit, not reproduced
firsthand, so like the other fixes this session they're logged as "fixed and verified
syntactically correct," not "confirmed resolves the crackle." Full audit continues into
task #647 (non-audio correctness pass) before circling back for a consolidated retest.

## 2026-09-06 -- Full app audit (continued): non-audio correctness pass, 8 bugs fixed

Chase authorized a full-app audit ("full app audit -- everything, audio or not"). Dispatched
6 parallel research passes over save/load, export/render, undo/redo, mobile interactions,
the tutorial system, and general correctness -- read-only, no edits during investigation.
Findings below are what got fixed; a shorter list of confirmed-but-not-yet-fixed issues
(bigger scope/higher regression risk) is called out at the end for Chase to prioritize.

**Fixed:**

1. **Load/New Project leaked every existing track's full audio chain.** `applyPatchData`
   (project load) only disposed each old track's voice pool, not its filter/eq/panner/vol/
   meter/fxIn/FX-chain nodes -- those stayed permanently connected to masterVol with nothing
   left to dispose them. `doStartNewPatch` ("New Project") didn't dispose anything at all.
   Both now call the shared `disposeTrackAudioChain()` helper (same one used for track
   delete/clone this session) on every outgoing track.

2. **Stale undo/redo stack could corrupt a newly loaded project.** Undo/redo closures hold
   direct references to specific track objects and array indices from whatever project was
   open when they were pushed. Neither load nor New Project cleared `undoStack`/`redoStack`,
   so pressing Ctrl+Z after loading a different project could re-insert a track from the
   PREVIOUS project into the new one at a stale index. Both now clear `undoStack`, `redoStack`,
   and `chokeVoices` (a similar stale-reference risk for choke-group voice stealing).

3. **Offline export dropped the master volume fader entirely.** `buildOfflineMasterBus`
   hardcoded `Tone.Gain(1)` (unity gain) instead of reading the live master fader
   (`masterVol`, defaults to -9dB, user-adjustable and saved per-project). Any project with
   the fader off 0dB exported at the wrong loudness -- and since the wrong level also hit the
   master compressor/limiter, the export was audibly more/less squashed than what was heard
   during live playback, not just louder or quieter. Now reads `masterVol.volume.value`.

4. **"Loop All" export included muted patterns; MIDI export ignored mute/solo entirely.**
   Live playback in ALL mode skips muted patterns when advancing. The audio export
   (`renderAllToBuffer`) and the size/duration estimate (`exportScopeInfo`) didn't -- a export
   was longer than the actual arrangement and contained audio for patterns the user muted.
   MIDI export (`encodeMidi`) was worse: it ignored `mutedPatterns` AND `track.muted`/`solo`
   entirely, unlike the audio render paths which already gated correctly. All three now match
   live playback's mute/solo behavior.

5. **Mobile Sample Browser: long-press "armed" highlight could get stuck on permanently.**
   Long-pressing a sample added a green `.mobile-armed` highlight; only the real-drag cleanup
   path removed it. Lifting the finger after the long-press menu WITHOUT dragging (tapping a
   menu option, or tapping elsewhere to dismiss) left that row highlighted forever. Fixed to
   clear the class on that path too.

6. **Mobile track-rename long-press had no `touchcancel` handler.** Every other long-press
   timer in this file (pattern drag, track reorder, sample-browser drag) clears its hold timer
   on `touchcancel` as well as `touchend` -- this one didn't. An OS-interrupted touch mid-hold
   (incoming call, notification swipe, edge-gesture back) could leave the timer running, so a
   context menu could pop up seconds later at stale coordinates after the finger had already
   left the screen. Added the missing `touchcancel` listener.

7. **Chord GENERATE button could silently read/write an off-screen step.** Switching to a
   pattern with fewer steps never clamped `selectedStepIndex` (only track-switch and
   individual step clicks did). A step selected in a longer pattern stayed selected -- invisibly,
   since render loops only draw up to the new, shorter step count -- and GENERATE would still
   act on that now-hidden index, appearing to do nothing. Clamped in both `setCurrentPattern`
   (the normal UI path) and `switchPattern` (the playback-time pattern-advance path, which sets
   `state.currentPattern` directly and needed its own copy of the fix).

8. **Typing Piano Mode silently disabled unrelated shortcuts.** `handleTypingPianoKeydown`
   called `preventDefault()` and swallowed (returned `true` for) every key that wasn't an
   arrow/Enter, not just the keys it actually maps to something. While typing-piano mode was
   on, M (mute), S (solo), C (clear), N (new pattern), D (duplicate), R (reset controls), and
   +/- (keyboard octave view) all became silent no-ops. Now only intercepts keys it actually
   handles (Z/X octave shift, 1-9 octave select, or a mapped note key); everything else falls
   through to the normal shortcut handling below it. (Digits 1-9 remain reserved for octave
   select while typing-piano mode is on -- that's this mode's own intentional use of those
   keys, not a bug, so pattern-switch-by-digit stays unavailable only while this mode is
   active, same as before.)

Verified: extracted the main inline `<script>` and ran `node --check` after every edit
(all passed clean), plus `grep`/`Read` confirmation of each edit site.

**Found but NOT fixed yet (flagging for Chase to prioritize -- larger scope or higher
regression risk than the fixes above):**

- FX chain edits (add/remove/reorder/bypass/param changes) never push to the undo stack at
  all -- Ctrl+Z after an FX edit undoes whatever the last non-FX action was instead. This is a
  real feature gap, not a quick fix -- would need pushUndo wired into ~4 different FX call
  sites.
- The global Escape-key handler isn't tutorial-aware and always deselects the current track
  regardless of what's focused (including canceling a track-rename), and local popups that
  also close on Escape don't stopPropagation, so Escape can do two things at once. Restructuring
  this touches a lot of surface area (every popup's Escape handling) so it's riskier to change
  quickly.
- Tutorial "Transport" step unfogs the entire header, so Settings/Export/New opened during
  that step render visually behind the tutorial's fog overlay (z-index ordering) -- functional
  but effectively invisible/unclickable until the tutorial ends or is skipped.
- A step-velocity drag's undo can become a no-op if Clear Tiles or Paste Tiles happens on the
  same track/pattern afterward (the undo closure holds a reference to an array that gets
  replaced, not mutated, by those two actions).
- Single-key `C` (no modifier) wipes the current pattern's steps for the selected track with
  no confirmation dialog (Shift+C, which wipes ALL patterns, has the same lack of confirm).
  Undoable, but an easy accidental keystroke away from a full pattern wipe -- more a UX
  judgment call than a correctness bug.

None of the above are fixed in this pass -- listing them here so they don't get lost, and so
Chase can say whether any are worth doing next or can be skipped.

## 2026-09-06 -- Full app audit (continued): the 4 bigger items, all fixed

Chase asked to keep going on the 4 higher-scope/higher-risk items flagged at the end of the
previous entry, instead of stopping there. All 4 are now done:

1. **FX chain edits now support undo/redo.** Every FX chain mutation -- add effect, remove
   effect (both the pill's × button and the settings popover's "Remove effect" button),
   drag-drop reorder, the bypass toggle, and per-effect parameter knobs -- now pushes to the
   undo stack, matching every other editable surface in the app. The parameter knobs needed
   special handling: the knob's own callback fires on every drag tick (not just on release),
   so pushing undo directly from it would've flooded the stack with one entry per pixel
   dragged. Instead, the value at drag-start is captured and exactly one undo entry is pushed
   when the drag settles on mouseup -- same "settle, don't spam" pattern already used for the
   Mixer VOL fader and Sample Controls knobs fixed earlier this session.

2. **Escape key no longer clobbers track selection when something else already handled it.**
   The global Escape handler ran its "deselect current track + close things" fallback
   unconditionally, even while a text input had its own Escape handling (e.g. canceling a
   track rename) and even during the tutorial (which manages track selection itself, per
   step). Now skips that fallback while typing or while the tutorial is active. Also added
   `stopPropagation()` to all 8 of this file's local popup/modal Escape-close handlers (FX
   picker, FX settings, context menus, app modals, etc.) so dismissing one of those with
   Escape no longer also lets the same keystroke reach the window-level handler and deselect
   the track as an unrelated side effect.

3. **Tutorial's Transport step no longer traps dialogs behind its fog.** During that step the
   entire header (Settings/Export/New) becomes clickable, but Settings/Export/New dialogs had
   a lower z-index (200/600) than the tutorial overlay (620), so opening one during that step
   rendered it invisible/unclickable behind the fog. Raised `.settings-popup`,
   `.app-modal-backdrop`, `.desktop-export-dialog`, and `.mobile-export-dialog` to z-index 650
   so real app dialogs always render above the tutorial, not just during that one step.

4. **Single-key C (and Shift+C) now confirm before wiping steps.** Plain C wipes the current
   pattern's steps/chords for the selected track; Shift+C wipes ALL patterns for that track.
   Both were one keystroke with zero confirmation (undoable, but a stray keystroke could erase
   a lot of programmed work with no warning). Both now show a confirm dialog first -- but only
   when there's actually something on the pattern(s) to lose, so clearing an already-empty
   pattern still doesn't interrupt with a pointless prompt.

Verified: extracted the main inline `<script>` and ran `node --check` after every edit (all
passed clean), CSS brace-balance check after the z-index edits (1601 open = 1601 close), plus
`grep` confirmation of all 6 FX-undo call sites and all 8 Escape-handler sites.

This closes out the full non-audio correctness pass (task #647). Everything found by the
6-way research sweep (save/load, export/render, undo/redo, mobile, tutorial, general) has now
either been fixed (this entry + the previous one) or was a lower-confidence "suspected, not
confirmed" item not worth acting on without more evidence. Audio-side work (the original FX
tab stutter / scroll-triggered crackle, tasks #637/#642) is still open and awaiting Chase's
retest -- nothing in this entry touches audio code.

## 2026-09-06 -- Restored original step-tile cursors (found real backup, not a guess)

Chase asked for the custom pencil/eraser hover cursors on step tiles back, since simplifying
them to plain crosshair/cell keywords (earlier this session, as a hypothesis for the audio
crackle) didn't fix his crackle anyway. First attempt at this was a from-scratch recreation
since there's no git history for this file -- but then found `old versions/index1.html`, a
backup that predates this session's cursor change, and pulled the exact original SVG cursor
code from it instead. `.step-cell:not(.active):hover` and `.step-cell.active:hover` are now
byte-for-byte back to what they were before, not an approximation.

Verified: CSS brace-balance check (1601 open = 1601 close) passed clean.

Also confirmed via Chase's retest: the crackle is still present, and now happening across
every trigger he's tried (scrolling, dragging knobs/sliders, hovering/tooltips, AND plain
playback with 4+ tracks and no mouse activity at all). That last one is the important signal
-- it means none of the many fixes this session (voice-pool prewarm, per-tick rebuild fixes,
audio-chain leak fixes, this cursor change, the CSS transition fix) have resolved the core
issue. Before continuing further JS-level investigation, need to confirm with Chase whether
he's testing against samplur.io (which would need a deploy step to reflect any of this
session's changes) or opening this local file directly -- if it's the former and the file
hasn't been redeployed, none of this session's fixes have actually been tested yet.

## Crackle investigation, round 2 (background visualizer + dirty-dot loop)

Chase retested on samplur.io with the latest deployed code -- crackle is still present
after all prior fixes (voice pool prewarm, per-tick rebuild fixes, leak fixes, CSS
hover/transition fixes, cursor revert). Confirmed via his answers that it happens on
EVERY tested trigger, including plain playback with 4+ tracks and zero interaction --
the most important new data point, since it rules out any interaction-specific cause
(dragging, hovering, scrolling) as the sole trigger.

New theory: Tone.Transport's clock runs on a Worker, but note-scheduling lookahead calls
happen in JS on the MAIN thread. So main-thread jank -- from animation or layout work --
can delay/glitch audio scheduling even though sample playback itself runs on a separate
audio thread. Dispatched a subagent to audit every requestAnimationFrame loop in the file
for unthrottled/expensive per-frame work. Found two:

1. **patchDirtyDotWatchLoop** (markProjectDirty/clearProjectDirty) -- was a bare
   `requestAnimationFrame` loop with NO perfModeEnabled check and no frame-parity skip
   (the convention every other rAF loop in this file follows), running
   `positionPatchDirtyDot()` (getComputedStyle + ctx.measureText + a forced layout read
   of clientWidth) 60 times a second for the entire time a project has unsaved changes --
   which is most of any real session, since markProjectDirty() fires on nearly every edit.
   Converted to a 400ms setInterval (dot's position only needs to update when patch name
   text or input geometry changes -- already has a direct call on the input listener,
   this interval just catches anything that misses, like resize/font swaps/programmatic
   rename). Lower priority than #2 below, but a real, unconditional main-thread cost.

2. **initBgSpectrum** (background per-track spectrum visualizer, drawBgWaves/drawBgBars)
   -- THE strongest lead. This is a full-viewport, DPR-scaled (Retina-resolution) canvas
   that's always active (unless perf mode or viz mode is off), redrawing at ~30fps.
   Its cost scales directly with track count: one `meter.getValue()` call (forces Web
   Audio graph computation) plus a full redraw with `ctx.shadowBlur` -- one of the most
   expensive Canvas2D operations that exists -- PER TRACK, per active frame. In bars mode
   it's worse: shadowBlur is paid per bar, not just per track. This uniquely matches BOTH
   Chase's original bug report ("4 or more tracks is when it starts") AND the newly
   confirmed "just playback, 4+ tracks, zero interaction" trigger -- nothing else audited
   so far lines up with both.

   Fix (unconfirmed until Chase retests):
   - Disabled `ctx.shadowBlur` entirely in both drawBgWaves and drawBgBars once
     tracks.length >= 4 (matches Chase's reported threshold exactly).
   - Scaled the visualizer's redraw rate down as track count rises: every-2nd frame
     (~30fps) under 4 tracks, every-3rd frame (~20fps) at 4+, every-4th frame (~15fps)
     at 8+. Previously it was a flat every-2nd frame regardless of track count.

   This does NOT touch the per-frame `meter.getValue()` call itself (still one per track
   per drawn frame) -- if the crackle persists after this, that's the next thing to look
   at, along with disabling the visualizer's glow/redraw more aggressively or moving it
   off canvas entirely.

Both changes verified: node --check on extracted JS passes, CSS brace balance unchanged
(1601=1601). NOT yet confirmed to fix the crackle -- Chase needs to deploy and retest on
samplur.io. Task #637/#642 remains in_progress until he confirms.


## Crackle investigation, round 3 (real DevTools traces from Chase -- actual root cause found)

Round 2 (background visualizer shadowBlur/redraw throttling) did NOT fix it -- Chase still
heard crackling/pops after deploying. But this time he sent real Chrome DevTools Performance
recordings from samplur.io, not just a description, and they contain the actual smoking gun.

The traces show, repeatedly, over a multi-second recording during plain playback: inside
Tone.Transport's own tick handler (_tick > _seqCallback > retriggerFX), calls into
checkoutTrackVoice() that hit MULTIPLE "constructor" calls -- i.e. new Tone.Player /
Tone.AmplitudeEnvelope objects are still being constructed live, mid-song, on the audio
scheduling path itself. One zoomed frame shows a single "invoke" (Tone's TransportEvent) at
26.68ms and a "_seqCallback" at 15.19ms -- both enormous for a scheduling callback that should
be sub-millisecond, and both consistent with synchronous node construction happening inside
that call.

This matters more than the background-visualizer theory because it's not main-thread
contention *near* the audio scheduling code -- it's expensive synchronous work *inside* the
scheduling callback itself, which is about as direct a cause of audible glitches as this app
could have.

Root cause: this codebase already had a voice-pool prewarm fix (trackMaxSimultaneousVoices /
prewarmAllVoicePools, called from startPlayback() before Transport.start()) from an earlier
round, meant to construct all needed Player+Envelope pairs up front so checkoutTrackVoice()
never has to construct one live. But trackMaxSimultaneousVoices() only sized the pool off
"largest chord across all patterns" -- e.g. a 3-note chord means it prewarmed 3 voices. That
undercounts real polyphony: a voice isn't returned to the pool until its FULL
attack+decay+release finishes (see cleanupMs in retriggerFX), so on a fast pattern with a slow
release, several past notes are still "busy" (mid-release-tail) at the exact moment a new note
needs a voice. That's concurrent polyphony from note-to-note overlap, which chord size alone
never captures -- explaining why this shows up continuously during ordinary playback with no
interaction, and why more tracks (more notes needing voices at any given moment) makes it worse,
matching Chase's original report exactly.

Fix: trackMaxSimultaneousVoices() now estimates how many step-slots a single note's release
tail can span (release time / one step's duration, via subdivisionSeconds()) and scales the
chord-size estimate by that overlap factor, clamped to [4, 32]. This over-provisions a handful
of extra Player/Envelope pairs once at play-start (cheap, one-time, before Transport ever
starts) instead of risking live construction mid-song (expensive, happens on the actual
scheduling path, exactly what the traces show).

Verified: node --check passes, CSS brace balance unchanged (1601=1601). UNCONFIRMED until
Chase deploys and retests -- this is the first fix this task has had with a matching, hard
DevTools trace behind it (not just a plausible theory), so confidence is meaningfully higher
than rounds 1-2, but "higher confidence" is not "confirmed." Task #637/#642 stays in_progress.


## Crackle investigation, round 4 (isolated to FX tab specifically)

Round 3 (voice pool sizing fix) unconfirmed status still pending -- Chase re-tested movement-
triggered crackle separately and sent more DevTools recordings. New, very useful signal: the
crackle is now clearly tied to MOUSE MOVEMENT itself, not clicking or tooltips -- bad while
moving the mouse around fast, much better/mostly fine once the mouse stops. Chrome's own
profiler labeled the long blocking stretches "Event: mousemove."

Checked every mousemove listener in the file (grep for all addEventListener('mousemove', ...)
and onmousemove) -- the only three that stay permanently attached (not added/removed around a
drag) all early-return in sub-millisecond time when nothing is actively being dragged or
painted. So it's not a JS handler doing real per-event work -- more likely native browser cost
(style/hit-test/paint) tied purely to cursor position.

Asked Chase to isolate further: is it everywhere, or specific to one area? Answer: barely
happens over the mixer, and is CATASTROPHIC over the FX tab specifically -- "the noise was so
bad and frequent there was no longer any audio." That's a strong, specific new data point --
rules out the step grid and mixer as primary suspects, points squarely at the FX tab.

Top suspect going in: the two custom pencil/eraser SVG data-URI cursors on the step grid
(re-added earlier this session per Chase's request) -- inline SVG cursors have known decode/
rasterize cost when swapped rapidly. But the FX-tab-specific severity makes this an unlikely
primary cause (the step grid isn't in the FX tab at all) -- still swapped them out to plain
`cursor:crosshair` / `cursor:cell` per Chase's go-ahead, both to remove the variable and because
it's cheap regardless of outcome. Original SVGs are preserved in the code comment and in "old
versions/index1.html" if we want them back.

Audited FX tab CSS for anything mousemove-adjacent (hover box-shadow/filter stacks, the
.fx-wire-svg gradient-path connectors between effect pills, will-change:transform on .fx-view)
-- nothing jumped out as an obvious smoking gun the way the voice-pool constructor calls did in
round 3. Rather than guess-edit a third time in a row, asked Chase for the Bottom-Up/self-time
breakdown from a DevTools recording specifically while hovering fast over the FX tab -- that's
the single most direct way to get an exact function/file attribution instead of more theorizing.

Verified: node --check passes, CSS brace balance unchanged (1601=1601). Task #637/#642 remains
in_progress -- multiple hypotheses tested and ruled out this session, real root cause still
being triangulated with Chase's help via live trace data.


## Background visuals removed entirely + app now fills the full screen

Round 4's DevTools traces led Chase to a clean A/B test: Performance Mode + visuals off ==
crackle basically gone; visuals on == crackle back, worst in the FX tab. That confirmed what
round 2 partially fixed and round 4 investigated further -- there were actually TWO separate
always-on rendering systems, not one:

1. `initBgSpectrum` (the wave/bar canvas behind the app) -- throttled in round 2, but still
   running.
2. `initBgVisual` (the floating colored "blob" clouds) -- never touched until now. This one
   created its own `Tone.Analyser('waveform')` and `Tone.Analyser('fft')` tapped straight off
   `Tone.Destination`, and pulled a live 256-sample waveform read + 64-bin FFT read + a
   `meter.getValue()` per blob's track, every other frame -- all on the main thread, all
   competing directly with Tone.js's own scheduling. Both systems were gated only by
   Performance Mode, which is exactly why that one toggle silenced both at once.

Chase's call: rather than keep tuning throttles on decorative code that's now proven to cost
real audio performance, remove both systems entirely, and use the freed screen space to make
SAMPLUR fill the full viewport (previously a fixed 1100x700 card centered in open black space
on any monitor bigger than that, with the visuals showing through the margins -- full-viewport
sizing already existed for mobile/touch, just not for desktop).

Removed: `#bgVisual` div + 9 `.bg-blob` children, `#bgSpectrum` canvas, all their CSS (including
duplicate display:none rules in two mobile media queries), and all their JS --
`initBgVisual`, `syncBgBlobCount`, `BG_BLOB_PALETTE`/`BG_BLOB_ANCHORS`, `initBgSpectrum`,
`drawBgWaves`/`drawBgBars`, `bgVizBoost`, `bgVizMode`/`BG_VIZ_KEY`/`setBgVizMode`/
`renderBgVizToggle`, plus the Settings panel's "BACKGROUND VISUAL" row and its click listener.
Updated the Performance Mode tooltips to drop the now-nonexistent "background visual" mention.

Changed `.app`/`.stage` base CSS from a fixed `1100px x 700px` centered card to
`100vw x 100vh` (100dvh for mobile viewport units), no border/border-radius -- matching what
the mobile touch media queries already did, now applied universally. Also fixed `fitStage()`,
which used to apply a `scale()` transform to fit that old fixed-size card into the viewport
(scaling up to 1.35x on big monitors, down on small ones) -- that logic would have actively
broken the new full-viewport layout (pushing it off-screen or leaving gaps), so it's now a
no-op that always sets `transform: none`.

Verified: node --check passes, CSS brace balance holds (1579=1579, down from 1601 -- expected,
since real rules were deleted), grep confirms zero leftover references to any removed
identifier (bgVisual, bgSpectrum, bg-blob, bgVizMode, and all associated function/const names).

This removes the entire class of bug this multi-round investigation was chasing -- not a
throttle, an actual deletion of the code that was competing with audio scheduling. Task
#637/#642 stays in_progress until Chase confirms on a real deploy, but this is the strongest
change yet given it eliminates the mechanism outright rather than tuning it.


## Full-screen UI looked too small -- restored scale-up transform

Chase's first retest of the full-screen build: crackle noticeably better, but "the new design
looks so small everywhere" and the keyboard didn't span the width. Root cause: `.app` was set
to 100vw/100vh directly in the last round, but all the internal UI (buttons, knobs, piano keys,
fonts) is sized in fixed px against the app's original 1100x700 design canvas. Stretching the
*container* to fill the screen did nothing for elements that don't fill by percentage --  they
just sat at their original size in a much bigger box, with extra empty space (like the gap past
the keyboard) instead of getting bigger.

Fix: reverted `.app` to its fixed 1100x700 design-canvas size (mobile media queries still
override this to real 100vw/100vh, since mobile has its own fluid layout, not a scaled canvas).
Restored `fitStage()`'s scale-up transform, which now computes against the full viewport with
the old 1.35x cap raised to 2.6x, so desktop actually uses the screen space freed up by removing
the visuals instead of the app staying small in the middle. `.stage`'s background now matches
`.app`'s so any small aspect-ratio letterbox gap is invisible instead of looking like a gutter.

Verified: node --check passes, CSS brace balance holds (1579=1579, unchanged from prior round),
and the two popup positioning call sites that read `appScale` (~lines 9210, 11805) correctly
pick up the real computed scale again instead of the temporary no-op 1.

Not yet confirmed by Chase -- next deploy should show a visibly bigger UI and keyboard that
reaches further across the screen.


## Full-screen layout round 3: extend side panels, keyboard, and bar backgrounds to true screen edges

Chase liked the new scale-up sizing but noticed a letterbox gap on the left/right of the screen
-- Sample Browser and Sample Controls stopped short of the real edges, the keyboard didn't
reach across, and (though it wasn't obviously visible since .stage/.app share a background
color) the header/transport bar backgrounds technically did too.

Root cause: `.app`'s canvas was a fixed 1100px wide, uniformly scaled up to fit the screen
height. On any monitor wider than the 1100:700 design ratio, height became the limiting
factor, so scale stopped growing width-wise before it reached the real edges -- the classic
letterboxing you'd see fitting a 4:3 image into a 16:9 frame.

Fix: `fitStage()` now computes how much extra horizontal space exists at the chosen scale
(`extraCanvasPx = viewportWidth/scale - 1100`) and grows `.app`'s actual width by that amount
via inline style, instead of just scaling the fixed 1100px canvas. Since `.col-seq` (the
Patterns/Mixer/FX center column) is the only `flex:1` child in the browser/seq/controls row,
it automatically absorbs all of that extra width -- which pushes Sample Browser (leftmost) and
Sample Controls (rightmost) out to the real screen edges with zero extra layout code, and the
header/transportRow/kb-wrap backgrounds (all flex:1-column children of .app, stretch by
default) fill in behind them too.

The keyboard needed one more piece: `.kb-wrap` was hardcoded to `width:1100px`, so simply
growing `.app` left it as dead background space to the right of the last key. Rather than
stretch individual key widths (which would visually distort them), added `fitKeyboardWidth()`:
it computes how many *additional whole octaves* fit in the freed width and widens the visible
keyboard window (`kbVisibleOctaves`, was hardcoded to 4 everywhere) to show more of the real
piano at the same key size. `KB_VIEW_MAX` (how far the OCTAVE VIEW strip can pan) shrinks to
match so it can never scroll past the actual A0-C8 range. Mobile is untouched -- it keeps its
own fixed 4-octave popup keyboard, gated by `isMobileTouch()`.

Changed: `.kb-wrap{width:1100px}` -> `width:100%`. `KB_VIEW_MAX` from `const` to `let` (now
recomputed live). `kbOctaves()` generalized from a hardcoded `[v,v+1,v+2,v+3]` to
`kbVisibleOctaves`-driven. `totalSpan`/`fillFrac` in the OCTAVE VIEW range indicator now use
`kbVisibleOctaves` instead of a bare `4`.

Verified: node --check passes, CSS brace balance holds (1579=1579, unchanged -- this round only
edited existing property values, not brace structure).

Not yet confirmed by Chase -- next deploy should show Sample Browser/Sample Controls flush with
the screen edges, a keyboard that visibly reaches further across on wide monitors, and no more
letterbox bands.


## Keyboard still wasn't reaching the edges -- fixed the leftover-octave gap

Round 3's octave-count widening (kbVisibleOctaves) only added whole octaves via Math.floor, so
on most window sizes there was a leftover fractional-octave sliver of empty dark background on
the right of the keyboard -- it wasn't literally edge-to-edge, and because the gap was all on
one side, it also read as "not centered" per Chase's report.

Fix: `fitKeyboardWidth()` (called from `fitStage()` on resize, desktop only) now also computes
a tiny key-width stretch (`kbWhiteW`/`kbBlackW`, both `let`s defaulting to the original 38/22px)
via the existing `buildKeyGeometry()` helper (already used for the mobile popup keyboard's
custom sizing) so that however many whole octaves are chosen exactly fill the container width
-- zero leftover, so there's nothing left to be off-center. The stretch needed is always small
(under a pixel per key in every case checked, from a 1100px-wide window up to a 2200px one) so
it doesn't visibly change the key proportions Chase already approved.

Changed: base (non-mobile-scoped) `.kb-key.white`/`.kb-key.black` CSS now reads width from
`var(--kb-white-w,38px)`/`var(--kb-black-w,22px)` instead of a hardcoded px value (mobile's
existing var-based override, which sets the same variable names, is unaffected).
`renderKeyboard()` now always builds its key geometry through `buildKeyGeometry(kbWhiteW,
kbBlackW)` on desktop too (previously only mobile used that helper; verified
`buildKeyGeometry(38,22)` reproduces the original hardcoded WHITE_OFFSETS/BLACK_OFFSETS/
OCTAVE_STRIDE constants exactly, so this is a no-op at the default size).

Verified: node --check passes, CSS brace balance holds (1579=1579), and a standalone
reproduction of the fill math confirms whole-octave-count * key-stride lands within a pixel of
the target container width across several window sizes (1100/1400/1920/2200px).

Not yet confirmed by Chase -- next deploy should show the keyboard flush with both edges, no
visible gap on either side.


## Four polish fixes: settings scrollbar, FX picker close-X, FX pill colors, mini-keyboard separators

1) Settings panel phantom scrollbar: measured it live on samplur.io -- `.settings-popup-inner`
   was exactly 8px taller (scrollHeight 708) than its box (clientHeight 700), just from the sum
   of every row's margin-top/height. Trimmed `.settings-hero`'s margin-top 24px->16px and
   `.settings-toprow`'s 30px->28px (10px of slack, more than the 8px needed) so the content
   fits with room to spare and the scrollbar goes away.

2) FX add-effect picker close button: the × glyph was set via `textContent`, so it inherited
   the button's own flex-centering, but the character's font metrics sit visually low within
   its line box. Wrapped it in a `.fx-picker-close-glyph` span and nudged it `translateY(-3px)`
   per Chase's exact ask.

3) FX pills looking dull: confirmed live -- `.fx-slot`'s background was a flat neutral glass
   gradient with zero relation to the effect's color; only the 1.5px border and icon carried
   any color. Added a second background layer that washes each pill in its own accent color
   (`color-mix` with the existing `--fxc` variable, same technique already used for the FX
   picker's icon swatches), so pills now read as colored instead of gray-with-a-colored-outline.
   Hover state gets a slightly stronger wash to match.

4) Vertical mini-keyboard (STEPS panel, one column per step) key separator lines: the 1px gaps
   between keys reveal `.mini-key-col`'s own background color as the separator. Darkened it from
   rgba(0,0,0,.4) to rgba(0,0,0,.55) -- a smidge darker, more separation between keys, no other
   changes (mobile inherits the same rule, only width/height are overridden there).

Verified: node --check passes, CSS brace balance holds (1580=1580).


## Round: FX picker + BPM polish
- Reverted FX chain pills (.fx-slot) back to their original neutral-glass background — Chase confirmed these were fine before and the color-wash from the last round was a misread of his feedback.
- Brightened the FX add-effect picker's option icons (.fx-picker-opt .fx-icon) from a dull 22-38% color-mix into a vivid glossy "console jewel" gradient (bright top highlight -> full saturation -> darker base), with white icon glyphs and a colored glow/border, so the picker menu buttons read as premium hardware controls instead of muted swatches. Applies to both desktop and mobile picker layouts (mobile inherits the same inline-styled gradient).
- Restyled the BPM input/stepper in the transport bar (.bpmbox, .bpmstepper) with the same console-button bevel/gradient language used elsewhere in the transport bar (sunken dark readout well, glowing green digit text, mini beveled up/down buttons) instead of the old flat box.

## Round: Performance Mode -- keep boot animation + spectrum visual
- Performance Mode's blanket "kill all transitions/animations" CSS rule now exempts the launch boot-in sequence (header/transport/browser/seq/controls/keyboard sliding into place, logo letter-roll + spin) so it still plays with Performance Mode on. It's a one-time ~2.6s cost at launch, not a per-frame drain, so it was never part of why the mode helped with crackle.
- The transport bar's live spectrum/waveform visual (Bars/VU/Scope) no longer stops drawing under Performance Mode -- it keeps animating (still throttled to ~30fps as before).
- Left everything else Performance Mode disables untouched: the Mixer level meters, minimized-track mini spectrum, and FX effect settings popover's live meter all still stop polling Tone.Meter.getValue() under Performance Mode -- that audio-analysis polling is the actual expensive work the mode exists to cut, not CSS animation.

## Round: fix Patterns ruler bleeding into FX tab
- Fixed refreshTracksForPatternSwitch() (runs when playback crosses a pattern boundary, e.g. Loop ALL advancing P1->P2) missing an fxViewActive check. It only bailed to a full renderTracks() when on the Mixer tab, so a pattern switch that happened to fire while the FX tab was open would rebuild and show the Patterns timeline ruler on top of the FX view. Now bails correctly for FX too.

## Round: fix FX chain wires blinking during playback
- Root cause: the previous round's ruler fix routed FX-tab pattern-boundary switches (Loop ALL advancing P1->P2 etc.) through a full renderTracks()/renderFxView() rebuild to keep the ruler hidden. That correctly hid the ruler but had a side effect -- it rebuilds the whole FX view's DOM every pattern loop, and since the wire connector SVGs between FX pills are appended one requestAnimationFrame after the rest of the view, each rebuild made them flicker out and back in.
- Real fix: FX chains don't depend on state.currentPattern at all (they're per-track/master, not per-pattern), so refreshTracksForPatternSwitch() now just does nothing when the FX tab is open -- no rebuild needed, which also keeps the ruler correctly hidden without the flicker.

## Round: remove Performance Mode entirely
- Removed the Performance Mode setting completely (Settings row, the perfModeEnabled variable/localStorage key, setPerfMode/renderPerfModeToggle, and the html.perf-mode CSS rule that froze every transition/animation app-wide). Every animation the app has -- splash, boot-in section snap-together, logo, hover/popup/toast/confetti/tutorial animations, all of it -- now always runs, with no on/off setting.
- The audio-analysis meter-polling loops (Mixer level meters, minimized-track mini-viz, FX settings popover live meter) are no longer gated behind the removed toggle -- they just run whenever their tab/popover is visible (already-existing behavior), throttled to ~30fps like every other loop in the app.
- Cleaned up two leftover renderPerfModeToggle() calls in openSettingsPopup() that would have thrown a ReferenceError now that the function is gone, plus a dead #settingsPerfModeRow CSS rule.
- New, separate feature: the transport bar's live spectrum/waveform visual now has its own explicit Off option in its existing right-click menu (Waveform/Spectrum/Level Meter/Off), independent of anything else -- persists via localStorage.

## Crackle investigation, round 5: box-shadow transitions on FX pills (real fix, built on round 4's evidence)

Picked up exactly where round 4 left off. That round's DevTools traces pinned the crackle as
movement-triggered (worse the faster the mouse moves, near-silent once it stops), CATASTROPHIC
specifically over the FX tab vs. barely-there over the Mixer, and its CSS audit named "hover
box-shadow/filter stacks" on the FX tab as the top suspect -- but a Bottom-Up self-time trace
was requested from Chase to confirm it and never came back, so that lead was never acted on.

Picked it back up with static analysis instead of more live tracing (a synthetic scroll+layout
benchmark in the live browser this round measured 0.4ms average/1.3ms max for 60 simulated
scroll ticks -- cheap, ruling scroll's own layout cost out on its own). Re-examined the FX tab's
CSS directly: `.fx-row` and `.fx-slot` (the effect pill boxes -- FX tab is the only view with
this many densely packed, individually-hoverable elements; Mixer has far fewer, larger strips)
both had `box-shadow` inside their hover `transition`. box-shadow is one of the few CSS
properties that cannot be GPU-composited -- animating it forces a full synchronous main-thread
repaint on every frame of the transition, not just once. On a screen with many small pills
packed together, fast mouse movement (or content sliding under a stationary cursor while
scrolling) fires a rapid sequence of real mouseenter/mouseleave events across pill after pill,
each kicking off a ~120ms chain of forced repaints -- landing squarely on the main thread at the
same time Tone.Transport needs it free for note scheduling. That's a direct, mechanical
explanation matching every piece of evidence gathered across rounds 3-4: FX-tab-specific
severity (density of hoverable pills), worse with faster movement (more hover-boundary crossings
per second), worse while scrolling (pills sliding past a still cursor), and why it read as
"catastrophic" rather than a mild stutter (many pills, many overlapping repaint chains at once).

Fix: removed `box-shadow` from the `transition` property list on `.fx-row` and `.fx-slot`
(~lines 1143, 1177). The box-shadow value still changes on hover -- it just snaps instantly
instead of animating over 120ms, so there's one paint per real hover-state change instead of a
~7-frame forced-repaint chain per change. `background`/`transform`/`border-color` (all cheap,
compositable) keep their smooth transitions, so the hover feel is barely different visually.
The existing `.fx-view.is-scrolling` mechanism (pointer-events:none on rows/pills while
actively scrolling, already in place from an earlier round) independently covers the
scroll-itself case by preventing hover from re-matching mid-scroll at all.

Verified: node --check passes, CSS brace balance holds (1580=1580, unchanged -- only edited
existing transition property lists, no structural changes).

Per standing instruction: NOT marking task #637/#642/#666/#667/#681 complete. This is the first
FX-tab-specific fix with a concrete mechanical explanation tying directly into round 4's own
named suspect, but it needs Chase's own hands-on retest (mouse moving fast over the FX tab
while playing, and scrolling the FX panel while playing) before it can be called confirmed.

## Crackle investigation, round 6: real DevTools trace from Chase's Mac (not another CSS guess)

Chase sent a real Chrome Performance recording (Trace-20260907T174125.json.gz) from his Mac --
the one machine that actually glitches (crackle-free on his gaming PC, worse on his tablet) --
captured while moving the mouse fast over the FX tab and scrolling it during playback. Analyzed
it directly (decompressed the 84MB/275k-event trace, isolated the main thread, aggregated by
event name and by JS stack trace where available). This is the hard evidence rounds 3-4 asked
for and never got.

What it actually showed, honestly:
- Round 5's box-shadow fix was NOT the dominant cost -- confirmed, not just assumed. Total
  Paint time across the whole 25s recording was 509ms over 4098 paints (~0.12ms average) and
  Layout was 82ms over 84 calls. Genuinely cheap. That fix may still help marginally but isn't
  the main story.
- FX-tab-specific rendering (measureFxWireGeometry, fxSlotEl, paintFxWireSvg) barely executed
  during the recording -- confirms the earlier ruler-bleed/wire-blink fix (refreshTracksForPatternSwitch
  no-oping for the FX tab) is holding and isn't contributing meaningful cost.
- Isolating just the RunTasks that contained a real mousemove/wheel/scroll event (excluding one
  unrelated spike from Chase loading his project at the start of the recording, a genuine but
  separate 265ms freeze from applyPatchData/renderAll worth a future fix on its own) topped out
  around 30ms -- present, but not catastrophic on its own.
- The consistent, repeating cost across the whole recording: Tone.js's own worker-driven clock
  posts a message back to the main thread every ~75ms with clockwork regularity, and handling
  that message (running the actual due-note scheduling) cost up to ~23ms each time -- 858ms
  total across the recording. This is Tone.js's own internal scheduling overhead, not something
  in SAMPLUR's own render code to trim further.

Conclusion: no single dominant smoking-gun function the way round 3's voice-pool bug was. What
this trace actually supports is the same story Chase's own cross-device testing already told --
real, moderate, unavoidable-ish overhead (Tone's ~23ms/75ms scheduling tax, plus real but modest
scroll/mousemove cost) that a gaming PC has huge headroom to absorb and a Mac apparently doesn't
quite have enough of, with a tablet having even less.

Fix (mechanical, not a guess): `Tone.context.lookAhead` -- the safety buffer Tone.js schedules
audio ahead of real-time by, so a late main-thread callback doesn't turn into an audible glitch
-- was 0.15s desktop / 0.28s mobile. Raised to 0.25s desktop / 0.35s mobile. This doesn't remove
any of the real work the trace found; it buys more margin for that ~23ms scheduling tick and
~30ms scroll burst to land late without an underrun, at the cost of a bit more latency (a wash
for sequenced playback since nothing about a pattern is user-timed; a little more noticeable,
but still small, for live typing-piano input).

Verified: node --check passes, CSS brace balance unchanged (1580=1580, no CSS touched this
round). NOT marking task #637/#642/#666/#667/#681 complete -- per standing instruction, needs
Chase's own retest on the Mac specifically (the crackle-scroll test) before this counts as
confirmed. Flagging the 265ms project-load freeze separately as a real, now-proven bug worth
its own fix later, distinct from the scroll-crackle Chase is chasing here.

## Regression fix: playhead skipping patterns after lookAhead increase

Chase deployed round 6's lookAhead change and reported real progress ("audio quality seems to
not have as much crackles") -- but a new bug: the playhead moved sluggishly, visually skipping
every other pattern, even though every pattern's notes actually played.

Root cause, found by tracing the exact mechanism (not guessed): paintPlayhead/paintPlayingKeys/
refreshTracksForPatternSwitch were coalesced via a shared incrementing counter -- each sequencer
step captured "my token" when its Tone.Sequence callback ran, and its Tone.Draw-scheduled visual
update would no-op unless that token was still the latest one by the time Draw actually fired it.
This was built to collapse a genuine backlog (tab backgrounded, GC pause) down to just the
current state. It broke the moment Tone.context.lookAhead grew past the real-world duration of
one sequencer step: Tone.Sequence's JS callback for a step runs `lookAhead` seconds *before*
that step's actual audio time, so with lookAhead=0.25s and a typical step around ~125ms apart,
2+ future steps' callbacks (and their token increments) fire on the JS side before Draw ever
gets to invoke an earlier step's still perfectly on-time closure -- so it silently dropped, not
because anything was actually stale, just because later steps got scheduled ahead of it (which
is lookAhead's entire job, not a backlog).

Fix: replaced the token comparison with a check on how far real audio time has drifted past the
closure's own scheduled `time` at the moment Draw actually fires it (`Tone.now() - time`, skip
only if > 0.1s). In healthy playback Draw always fires within a frame or two of `time` arriving
regardless of how far ahead lookAhead let the JS scheduling run, so this is never close to
tripping -- it only fires during an actual backlog, which was the original intent. Removed the
now-dead playheadDrawToken/playingKeysDrawToken/patternSwitchDrawToken counters entirely (grep
confirms zero remaining references).

Verified: node --check passes, CSS brace balance holds (1580=1580, JS-only change). Task
#637/#642/#681 still open -- this fixes the regression the last round introduced, not yet
confirmed the crackle improvement itself holds on a clean retest.

## Crackle investigation, round 7: second real trace (quiet vs. active, same recording)

Chase sent a second trace, this time deliberately structured: play, sit still for a while, then
move the mouse/scroll across every tab. That structure let me isolate a clean "quiet" window
(24.1s, zero mouse movement) against an "active" window (22.8s, mouse/scroll) from the SAME
recording and diff them directly, instead of guessing at what changed.

Result, straight: main-thread cost genuinely only rose modestly -- total busy time went from
11.6% of wall time (quiet) to 17.1% (active). Paint/Layout/style-recalc/hit-testing all increased
(expected, real UI work now happening), but summed to under a second out of 22.8s. The single
worst individual event in the whole active window was 47ms -- nowhere near the 250ms lookAhead
budget raised two rounds ago. GC load was statistically flat between the two windows (534ms vs.
568ms). None of this supports "main-thread CPU contention" as the explanation for what Chase is
describing now: audio that's completely clean at rest and reliably, immediately degrades the
instant the mouse moves or the page scrolls, in any tab -- not a probabilistic worse-under-load
pattern, a hard on/off switch tied to input itself.

That mismatch matters: it means the remaining crackle likely isn't the same class of bug the
last three rounds fixed (voice pool construction, background visualizers, lookAhead margin) --
those all showed up as measurable, load-correlated main-thread cost, and are confirmed fixed by
this same trace-diffing method now. What's left doesn't show up as CPU cost at all in Chrome's
own instrumentation, which is consistent with (though not proof of) a GPU-compositor-level
interaction rather than a JS-level one -- e.g. macOS's Core Audio and Chrome's Metal-based
compositor sharing thread/driver resources, so a repaint that's computationally cheap for Blink
can still momentarily contend with the audio device at the OS level. That mechanism wouldn't
show up anywhere in a page-level Performance trace, which is exactly what's happening here: the
trace is clean, the crackle isn't.

Action taken, aimed squarely at that hypothesis rather than more CPU-side tuning: broadened the
box-shadow-transition fix from round 5 (which only touched the two FX-tab-specific classes,
.fx-row/.fx-slot) to every hoverable control in the app -- .btn-hw, .btn-play, .btn-stop,
.stepbtn, .seg button, .knob, .customsteps, .hdr-btn, .gen-btn, .zoomrow button, .kb-seg button,
and 57 transition declarations total, found and fixed mechanically (regex over every <style>
block's `transition:` list, stripping just the box-shadow entry, verified none used
cubic-bezier() that a naive split could have broken). This matches Chase's own broadened
description this round ("as soon as I move the mouse over anything") far better than an
FX-tab-only fix would -- round 5 only touched 2 of the ~40 classes with this same pattern.

Verified: node --check passes, CSS brace balance holds (1580=1580), CSS paren balance holds
(2217=2217, confirming no cubic-bezier()/color-mix() calls were mangled by the transition-list
regex), grep confirms zero remaining `transition:` declarations mention box-shadow anywhere in
the file.

Separately suggested to Chase (not something I can test myself): toggle Chrome's hardware
acceleration off (chrome://settings -> System) and retest, as the single most direct way to
confirm or rule out the GPU-compositor hypothesis without needing another trace.

Task #637/#642/#681 remains open. This round's CPU numbers being clean is itself useful
information (rules out a whole class of explanation with real evidence, not a guess), but the
box-shadow broadening is still a hypothesis pending Chase's retest, not a confirmed fix.

### Crackle investigation, round 8: confirmed root cause + background visuals restored

Chase ran the two most direct tests possible and reported both results directly:

1. **Chrome hardware acceleration off -> no crackle at all**, even with active mouse
   movement/scrolling, which had been the 100%-reliable trigger since round 7. This confirms
   the GPU-compositor-contention hypothesis from round 7 rather than just being consistent
   with it.
2. His `chrome://gpu` dump showed a second, more specific fact: his Mac has two GPUs (Intel
   UHD Graphics 630 integrated + AMD Radeon Pro 5500M discrete) -- a switchable-graphics
   MacBook Pro, a model line only Intel-based Macs ever shipped with (nothing on Apple
   Silicon works this way). Automatic GPU switching on that class of hardware is a separately
   documented source of exactly this kind of audio hitch.

Bottom line: the crackle is a macOS/Chrome/GPU-driver-level interaction specific to Chase's
older, switchable-graphics Intel Mac -- not a bug in SAMPLUR's own JS/CSS. Confirmed
work-arounds exist on his end (hardware acceleration off; possibly disabling automatic
graphics switching in System Settings -> Battery -> Options as a more targeted alternative,
untested). Task #637/#642/#681 is being left open/tracked but not chased further at the code
level -- there's nothing left in the app's own rendering path that a trace or further CSS
audit would find, per rounds 6-7's clean CPU numbers.

Given that, and given the shrinking, aging population of Macs this specific mechanism applies
to (switchable-graphics Intel MacBook Pros, none sold since Nov 2020), Chase decided the
round-6/7/8 investigation was sufficient to ship as-is, and asked to bring back the visuals
that were removed during the investigation -- with a real escape hatch for anyone else who
still needs it.

**Restored, in this order:**

- **Background spectrum/wave visual** -- ported `#bgSpectrum` (full-viewport canvas),
  `initBgSpectrum`/`drawBgWaves`/`drawBgBars`/`bgVizBoost`, and the WAVES/BARS/OFF Settings
  toggle back in from the pre-removal file (`old versions/index.html`, Sep 6 snapshot).
  Deliberately did NOT restore `#bgVisual`/`.bg-blob` (the blob-cloud system) -- Chase asked
  to skip those specifically, and they were also the heavier of the two removed systems
  (polled more `Tone.Analyser` data per frame).
- **Real side margins** -- `.stage`'s opaque background (added during the full-screen round)
  was removed so the spectrum canvas shows through again, and `fitStage()` now reserves a
  fixed 70px on each side (`padH`) while leaving vertical sizing (`pad`/`padH` for
  height) untouched, so the app stays full-bleed top/bottom exactly as it's been since the
  full-screen round -- only left/right gained real space back.
- **Performance Mode, rebuilt from scratch and intentionally narrower than the old one** --
  new `perfModeEnabled`/`setPerfMode`/`renderPerfModeToggle` plus a Settings row
  (`#settingsPerfModeRow`, OFF/ON `.kb-seg`). Per Chase's explicit scope for this round, ON
  only stops the continuous/background-style animation: the new spectrum canvas, the boot-in
  launch animation (`completeLaunch` skips adding `.boot-anim-active` when perf mode is on),
  and the transport bar's own live waveform/bars/VU (`initLiveWave`'s draw loop gets an added
  `&& !perfModeEnabled` guard; the numeric time counter keeps updating regardless). Mixer
  meters/waves and every button/knob hover-transition are untouched -- this is the opposite
  scope from the old Performance Mode (which killed the live waveform AND UI transitions);
  Chase wants the UI to stay fully responsive with it on.

Verified: node --check passes on both script blocks, CSS brace balance holds (1583=1583), CSS
paren balance holds (2218=2218), zero remaining `bg-blob`/`BG_BLOB`/`bgVisual` references
anywhere in the file (confirmed the blob system specifically stayed out), all new element IDs
and function names are unique (no redeclaration conflicts -- `node --check` would have caught
a duplicate `const`/`let` in the same scope).

Not yet confirmed by Chase: the visual look of the restored spectrum/side-margins, and that
Performance Mode's narrower scope behaves as expected in the browser (untestable from this
side -- needs Chase's own upload + look).

### Round 9: reverted the background visual + side margins, same day

Chase tried round 8 hands-on and asked to revert: the side margins and background visual
weren't worth it for his own daily use, on the machine he built SAMPLUR for in the first
place. Reverted cleanly:

- Removed `#bgSpectrum` canvas and all its JS (`initBgSpectrum`/`drawBgWaves`/`drawBgBars`/
  `bgVizBoost`/`bgVizMode`/`setBgVizMode`/`renderBgVizToggle`) and its Settings row. Restored
  `.stage`'s opaque `background:var(--bg-app)` so the app is full-bleed again with no gap for
  a visual to show through, even though there's no visual now anyway.
- `fitStage()` back to a uniform 8px `pad` for both width and height -- no more separate
  `padH`, so the app fills the screen edge-to-edge exactly like it did right after round 7.

Performance Mode stays (Chase wants it available, off by default for new users), but its
scope changed now that there's no background visual left to gate. Reworked to gate: the
minimized-track mini-animation (`startPatternsMiniMeterLoop`'s tick -- a per-frame
`Tone.Meter` poll, same class of cost as the old background visual) and the FX effect
settings popover's live level meter (`tickFxMeter`, same reasoning). Also still gates the
one-time boot-in launch animation. Explicitly confirmed NOT gated, per Chase's exact list:
the Mixer tab's own meters (`startMixerMeterLoop`), the transport bar's live waveform
(`initLiveWave` -- the `!perfModeEnabled` gate added in round 8 was removed), the Play
button's white glow (pure CSS, `.btn-play.active`, no JS loop to touch), and the donate
button's confetti celebration.

Verified: node --check passes, CSS brace balance 1580=1580 and paren balance 2217=2217 --
both back to the exact same numbers as before round 8's visuals experiment, confirming a
clean revert with nothing left behind. Grep confirms zero remaining references to
`bgSpectrum`/`bgVizMode`/`BG_VIZ_KEY`/`drawBgWaves`/`drawBgBars`/`bgVizBoost`/
`settingsBgVizSeg`/`initBgSpectrum` anywhere in the file.

### Round 10: playhead ring wasn't reliably showing

Chase reported the white playhead ring on the step tiles (paintPlayhead's `.step-cell.playing`
box-shadow) wasn't showing anymore, and asked for it to always be visible regardless of
Performance Mode. It was never actually gated by Performance Mode -- that's a separate,
pre-existing mechanism (the `DRAW_STALE_THRESHOLD` staleness check added earlier this session
to fix a different regression, where `Tone.Draw.schedule` skips its callback if real audio
time has drifted more than 0.1s past the scheduled `time` by the moment it fires). That check
was meant to only trip during a genuine backlog (tab backgrounded, GC pause), but on a machine
with any main-thread contention it's plausible for normal frame jitter to occasionally exceed
100ms, silently dropping the playhead update for that step.

Since Chase was explicit that this needs to always show, removed the staleness gate from the
two `Tone.Draw.schedule` calls that paint it (`paintPlayhead`/`paintPlayingKeys`) -- they now
fire unconditionally. Left the gate in place on the pattern-switch redraw
(`refreshTracksForPatternSwitch`) right above them, since that's a heavier full-track rebuild
still worth skipping during a real backlog catch-up burst, unlike a simple class toggle.

Verified: node --check passes, CSS brace/paren balance unchanged (1580=1580, 2217=2217).
Can't verify the actual visual fix from here (rAF-driven playback isn't testable in this
session's browser tooling) -- needs Chase's own test.

### Round 11: pattern tabs also weren't updating during playback

Same root cause as the playhead ring fix above, different symptom: Chase reported the
pattern tabs no longer highlight which pattern is currently playing when Loop ALL
advances between patterns. That highlight update (`refreshTracksForPatternSwitch`) was
still gated by the `DRAW_STALE_THRESHOLD` staleness check I preserved in Round 10 --
reasoned at the time to be worth keeping since it's a heavier redraw than a class toggle,
but it fires once per full pattern (not once per step), so the actual backlog risk is
low. Removed the gate here too. Since that was its only remaining use, deleted the now-dead
`DRAW_STALE_THRESHOLD` constant and its explanatory comment block entirely, and replaced
it with a short note above `startSequence` covering all three formerly-gated visuals
(playhead ring, key-lighting, pattern-tab highlight).

Verified: node --check passes, CSS balance unchanged (1580=1580, 2217=2217),
DRAW_STALE_THRESHOLD has zero remaining references. Needs Chase's hands-on confirmation.

### Round 12: focused pass on the three open audio items

Chase asked for a real pass on the three still-open audio bugs (FX tab stutter, scroll/hover
crackle, and the newly-reported "built-in demo flutters then stops"). Audited all three fresh:

- FX tab stutter / scroll-hover crackle: re-read the FX tab's CSS and every control's live-update
  path. Everything previously identified as a full audio-chain or full-DOM rebuild firing on every
  mousemove/drag tick (VOL/PAN/PITCH knobs, EQ, filter, envelope sliders) was already fixed in
  earlier rounds -- found no new bug there. The prior investigation's own conclusion was that what's
  left is "extra main-thread work landing on top of the audio thread" on Chase's specific machine --
  the same fingerprint as the GPU-compositor/Core Audio contention root-caused earlier this session,
  which Chase just resolved via a macOS graphics setting. Added one safe, standard optimization
  regardless (`will-change:transform` on `.fx-slot` so the hover lift composites on the GPU instead
  of repainting), but didn't chase this further with unverified changes -- needs Chase to retest now
  that his machine isn't lagging, since there's a real chance this is already gone.

- Built-in demo flutters then stops: found one genuine, hardware-independent weak spot. The 96-voice
  global cap (MAX_VOICES) relies on retriggerFX's `setTimeout(cleanupMs)` to mark each voice slot
  free again for reuse. If the main thread is ever behind (which is exactly this app's whole
  crackle story), that timer can fire late -- and while the note that already played is unaffected
  (its start/stop times were handed to Tone/Web Audio directly), checkoutTrackVoice can't find that
  slot free yet and is forced to construct a brand new Player+Envelope live instead of reusing one,
  landing extra construction cost at the worst possible moment. Added `sweepStuckVoices()`: a
  self-heal backstop that runs once per sequencer step and force-frees any voice slot that's
  provably past its own expected free time, regardless of whether its setTimeout has actually fired.
  Cheap (numeric comparisons only, no audio/DOM work) and safe to double-fire.

Verified: node --check passes, CSS brace/paren balance unchanged and still matched (1580/1580,
2218/2218 after the new comment). Can't reproduce audio crackle from this side to confirm either
fix actually resolves what Chase is hearing -- needs his hands-on retest, ideally with the FX tab
hover/scroll test and a fresh play-through of the built-in demo now that his Mac is behaving normally.

### Round 13: hotfix -- my own Round 12 fix caused the flutter

Chase reported audio "fluttering all crazy" right after Round 12 and sent a fresh trace. That
round's `sweepStuckVoices()` fix was the cause: it called `releaseTrackVoice(slot)` (marks the
slot reusable) but never called `unregisterVoice(slot)` (removes it from the global
`activeVoiceList` the 96-voice cap tracks). So a slot the sweep freed early could get checked
out for a brand new note -- and registerVoice() would push that same slot object into
activeVoiceList a SECOND time while its original entry from the still-playing note was still
sitting there, never removed. With duplicates able to inflate the list, the MAX_VOICES=96
steal-the-oldest logic tripped far more often than it should and started cutting off notes that
were still legitimately playing. That's the flutter -- worse than the bug Round 12 was trying to
fix, and entirely on me.

Fix: sweepStuckVoices() now calls unregisterVoice(slot) before releaseTrackVoice(slot), exactly
mirroring what the original setTimeout callback already does, so there's never a window where a
slot can be double-registered.

Verified: node --check passes, CSS balance unchanged (1580/1580, 2218/2218). Confirmed the trace
Chase sent doesn't show any long main-thread hang (max task 141ms across 34s) -- consistent with
this being a logic/bookkeeping bug producing audio artifacts, not a performance/jank problem, which
matches the fix above. Needs Chase's hands-on retest.

### Round 14: found a real DOM-churn source in a third trace, fixed one instance

Chase's next report after Round 13: the constant flutter mostly went away, but audio still
flutters when moving the mouse a lot or scrolling, and after a while of use the audio flutters so
much it stops entirely while the UI keeps animating. Sent a third trace
(`Trace-20260908T153609.json.gz`).

`UpdateCounters` samples across that ~30s trace showed live DOM node count climbing from 8,404 to
15,381 and event listener count from 6,272 to 11,710 -- both nearly doubling -- before a sharp drop
(most likely a Major GC finally running: a `MajorGC` trace event lands right before the drop).
That climb-then-drop shape points to garbage-generation pressure, not necessarily a true
un-reachable-forever leak: something was creating a lot of DOM churn faster than V8's GC could keep
up, and a GC pause big enough to reclaim thousands of detached nodes at once is itself a main-thread
stall long enough to plausibly starve Web Audio's scheduling -- which fits "flutters so much no
audio plays, but the UI (driven by requestAnimationFrame, on a different path) keeps animating."

Traced the actual churn using the trace's `ParseHTML` events (which capture a JS call stack for
every `innerHTML` assignment). Found `renderPatternTabs()` -- called from inside the `btnStop` click
handler on *every single Stop press* -- rebuilding the entire pattern-tab strip and, if the FX tab
was open, the whole wired FX chain view too, from scratch. On Chase's project (which has a large
number of patterns -- 60+ going by the ParseHTML count per rebuild) that's 60+ new buttons with
~5 listeners apiece, sometimes 2-3 times in well under half a second (matching the documented
double/triple-tap-Stop-returns-to-P1 gesture). None of that full rebuild was actually necessary --
the "stopped" visual state was already handled a few lines above via direct `classList.remove()`
calls, and `refreshTracksForPatternSwitch()` (the same lightweight path Loop-ALL's pattern-boundary
auto-advance already uses) already knows to skip the FX/mixer view entirely when nothing about them
changed, and to do a cheap tab-highlight + step-grid diff instead of a full rebuild on the Patterns
tab.

Fix: both branches of the `btnStop` click handler now call `refreshTracksForPatternSwitch()`
instead of `renderTracks()`. Same visual result, far less DOM churn per Stop press.

Verified: node --check passes, CSS balance unchanged (1580/1580, 2218/2218).

**This is a real, evidenced fix for one confirmed source of DOM churn -- not a confirmed fix for
the whole flutter/silence symptom.** I did not find a similar smoking gun tied specifically to
mouse movement or scrolling (the mousemove/scroll listeners I checked are all correctly guarded and
don't create DOM nodes on ordinary hover), so the "flutters when I move the mouse a lot or scroll"
part may still be the pre-existing GPU/Core-Audio contention sensitivity on Chase's machine that the
crackle investigation earlier this session already identified (mitigated by his macOS graphics
setting, not something further fixable from the code side). Needs Chase's hands-on retest,
especially a longer play session, to see how much of the "flutters until silent" symptom this
actually addresses.

### Round 15: found the real cause of "audio hits a wall instantly, clicks do nothing"

Chase retested Round 14 with a long recording. Result: audio cut out immediately, and clicking
around the app did nothing at all -- worse than what Round 14 was meant to help. New trace
(`Trace-20260908T162506.json.gz`).

This trace has a full CPU profile (samples with real call stacks), not just counters, which made
the actual cause traceable instead of circumstantial. Found a solid **9-second-long** stretch of
back-to-back main-thread tasks starting right at the beginning of the recording (56 tasks, ~4.9s of
that 9s spent in actual work) -- a genuine freeze, not just "a lot of flutter."

Traced it with the same `ParseHTML`-stack-trace technique as Round 14, across the *whole* trace this
time. Found 1,188 `ParseHTML` events (out of the total) all rooted in the same call path:
`_drawLoop` (Tone.js's internal per-frame flush of `Tone.Draw.schedule()` callbacks) ->
`refreshTracksForPatternSwitch()` -> `renderPatternTabs()`. That's roughly 18 separate full
pattern-tab rebuilds (66 patterns each, ~66 `ParseHTML` events per rebuild) landing in the same
animation frame.

Root cause: **this is a bug I introduced myself earlier today, in Round 11.** That round removed
`DRAW_STALE_THRESHOLD`, the staleness check that used to skip a scheduled visual redraw if real
audio time had drifted too far past it -- removed because it was incorrectly skipping the playhead
ring and pattern-tab highlight during ordinary use, not just genuine backlogs. What I missed: on a
genuine backlog (main thread falls slightly behind for any reason), `Tone.Sequence` catches up by
firing several queued steps back-to-back, and every one of those catch-up steps that crosses a
pattern boundary was scheduling its *own* `refreshTracksForPatternSwitch()` call -- and with the
staleness gate gone, none of them got skipped anymore. On Chase's now-60+-pattern project, each of
those is a full `renderPatternTabs()` rebuild. So: main thread falls slightly behind -> catch-up
burst fires -> each catch-up step schedules a full pattern-tab rebuild -> that's real, heavy DOM
work landing all at once -> main thread falls further behind -> bigger catch-up burst next time.
A feedback loop, snowballing into the 9-second freeze Chase's trace shows, with the audio thread
starved the whole time and click events queued up uselessly behind it.

Fix: added `patternSwitchRedrawPending`, a simple in-flight flag. Only one
`refreshTracksForPatternSwitch()` redraw is ever scheduled at a time now -- if a pattern-boundary
crossing happens while one is already pending, it just updates `state.currentPattern` (cheap) and
skips scheduling another rebuild. The one redraw that does eventually run reads
`state.currentPattern` fresh, so it still ends up showing whichever pattern is actually current --
same "the UI never lies about what's playing" guarantee from Round 11, without the runaway-rebuild
loop that guarantee turned out to enable.

Verified: node --check passes, CSS balance unchanged (1580/1580, 2218/2218).

This is the strongest lead so far for the "flutters until totally silent" symptom specifically --
it's a mechanism that can snowball from a small hiccup into a multi-second freeze, which matches
"hit a wall instantly" much better than ordinary per-note cost does. It does not explain the
milder "flutters when I move the mouse or scroll" symptom, which still looks separate (see Round
14's note on that). Needs Chase's hands-on retest to confirm.

### Round 15 follow-up: freeze confirmed fixed; residual mouse-move crackle looks non-code

Chase retested with a long (~80s) recording. Report: the hard freeze is gone -- pops/crackle now
mostly happen when moving the mouse around. Sent a fresh trace
(`Trace-20260908T175516.json.gz`).

Checked the trace two ways. First, the CPU profile: the main thread was idle ~84% of the time over
the full ~80s, and the worst single task was 88ms -- nowhere close to Round 15's 9-second, 56-task
stall. That freeze mechanism looks genuinely fixed, not just quieter.

Second, specifically tested Chase's "happens when I move the mouse" observation: bucketed the whole
trace into 200ms windows and compared total main-thread task time in windows that had a `mousemove`
event against windows that didn't. No meaningful difference (~43ms/window with mouse movement vs.
~38ms without) -- moving the mouse isn't correlating with extra main-thread cost in this trace, at
least not at a level this method would catch.

No code change made this round -- I didn't find anything to point a fix at. My best read, given
there's no matching cost spike in the browser's own numbers: this residual crackle is probably the
same GPU-compositor/Core Audio contention already identified and explained earlier in this project's
history (Chase's aging switchable-graphics MacBook), which is a macOS/hardware-level interaction and
not something further fixable from the code. Flagging this plainly instead of guessing at another
code change without evidence.

### Round 16: premium console styling for the transport time counter + waveform

Chase asked for the header time counter (`#mobileTimeCounter`) to look like "a counter on a
premium console," and for the tiny waveform box (`#liveWave`, previously a bare 56x28px bezel) to
either get longer or be worked into the counter somehow.

Did both in one move: wrapped the waveform canvas and the time-counter text in a new shared panel,
`.transport-lcd`, reusing the exact "glass-covered digital console panel" recipe already
established for the project-patch selector (`.patchbar`/`.patchbar::before` -- dark green-black
gradient, sunken inset shadow, rounded bezel, glass-sheen overlay). Added a thin vertical
`.lcd-divider` between the waveform and the digits for separation. The waveform itself lost its
own separate background/border/shadow (it now sits inside the unified panel) and got noticeably
wider -- 56px to 168px on desktop -- which satisfies "make it longer." The counter digits now glow
green via `text-shadow` (amber when reversed), matching the `.patchname` glow recipe, instead of
sitting there as plain gray text with no bezel at all.

Bumped the `<canvas id="liveWave">` backing-buffer resolution from 112x40 to 336x36 (2x the new
168x18 display size) so the wider box stays crisp -- same retina-buffer convention the old
112x56-on-56x28 markup was already using. `drawBars`/`drawVu`/`drawScope` all draw proportionally
off `canvas.width`/`canvas.height`, so nothing else needed to change there.

Mobile (`html.force-mobile` + the mobile media query, both of which had hardcoded `.live-wave` to
44x22px) got a scaled-down version of the same panel instead of the full desktop width, given this
exact header region's history of layout-shift bugs (Rounds 41/42): `.transport-lcd` at 22px tall,
`.live-wave` at 60x14px, smaller counter font. No JS changes -- both elements are only ever
referenced by ID (`getCanvas()`, `mobileTimeCounter`), so wrapping them in a new parent was safe.

Verified: node --check passes, CSS braces 1587/1587, parens 2229/2229 (counts shifted from
1580/1580, 2218/2218 since this added new rules).

Purely visual -- I can't render the page myself, so this needs Chase's eyes once it's deployed.

### Round 17: transport LCD shortened + more reactive, instant pattern switch, brighter splash spotlight

Three quick revisions from Chase after seeing Round 16 deployed.

1. **Transport LCD too long.** `.live-wave` back down from 168px to 120px (canvas backing buffer
   240x36, still 2x for retina). Also boosted how hard the waveform reacts to the actual audio,
   since Chase asked for a "bigger reaction": `drawScope`'s line amplitude 0.45->0.85 (now clamped
   to the canvas box so a loud signal can't draw outside its own panel), `drawBars`' dB-to-level
   range narrowed from -100..0dB to -60..0dB (normal playback levels were sitting in the lower
   half of the old range and rarely filling a bar), `drawVu`'s level multiplier 3.2->5.

2. **Pattern-switch crossfade.** Chase noticed the pattern grid visually fades from the old
   pattern into the new one during LOOP:ALL playback instead of just instantly showing the next
   one. Root cause: `.step-cell` has a `transition:background .1s ease` (added earlier for tap/
   click feedback), and `refreshTracksForPatternSwitch()` rewrites every visible cell's
   className/background in one pass on every pattern-boundary crossing -- with the transition
   active, dozens of cells across every track animate their background over that .1s at once,
   which reads as a crossfade. Fix: new `.no-step-transition .step-cell{transition:none!important;}`
   CSS rule, toggled on `#tracks` for exactly that bulk rewrite (added right before the update,
   removed on the next animation frame after). Normal tap-to-paint/erase feedback is untouched --
   only the bulk pattern-switch rewrite skips the transition now.

3. **Splash spotlight too subtle.** Brightened the radial-gradient spotlight behind the splash
   content (and its `body:not(.app-launched)` pre-mount mirror, kept in sync as always) --
   center color `#17171d` -> `#26262f`, same falloff to `#0b0b0e` at 70%. Content over the middle
   of the screen should read with more contrast against the background now.

Verified: node --check passes, CSS braces 1588/1588, parens 2232/2232.

All three are visual/feel changes -- needs Chase's eyes on the deployed version, especially #2
during an actual LOOP:ALL playthrough to confirm the switch really feels instant now.

### Round 18: new flutter trace -- GPU process is nearly saturated, but recording itself is a confound

Chase reports the flutter is still happening and "almost unplayable" at times, and sent a fresh
trace (`Trace-20260909T071020.json.gz`, ~18s).

Checked the two places earlier rounds already ruled in/out: the renderer's own JS main thread was
~82% idle (worst single task 28ms, no 9-second-freeze-style stall like Round 15's bug), and Tone.js's
own clock worker thread (the "tick" function driving Transport scheduling) was 99.9% idle -- both
clean. Also re-checked the lookAhead math from the "Round 15 follow-up" entry above: bucketing the
whole trace into 250ms windows (matching the desktop lookAhead), the busiest window only used 150ms
of its 250ms budget -- so by that model alone, nothing in this trace should have been late enough to
audibly glitch.

New this round: checked the browser's GPU process for the first time. Its main thread (CrGpuMain)
was busy 17.47 of the 17.86 second recording -- 97.8%, essentially pegged the entire time, with no
main-thread work of ours corresponding to it. That's a real, concrete, different kind of finding
than anything found in earlier rounds' traces.

Important honest caveat before reading too much into that number: this trace was captured with
DevTools' "Screenshots" option on (450 Screenshot events in the trace, ~25fps) -- capturing a
full-resolution screenshot every frame for the filmstrip view is well-documented to load the GPU
process heavily on its own, and that's a genuine confound I can't separate from the rest of the
number with this data alone. The renderer's own actual draw-frame rate (576 frames drawn of 1082
requested, ~32fps) lines up almost exactly with the live-wave canvas's intentional ~30fps throttle,
which doesn't look like SAMPLUR itself is demanding excessive compositor work. But the GPU process
is shared across every tab/window in the browser, not just samplur.io, so "97.8% busy" isn't proof
the tab is the cause either way.

No code change made this round. Given the pattern this project has already been burned by (Round
11's regression from a well-intentioned but unverified change), I don't want to guess at a "GPU
load" fix without being able to actually attribute the load to this page first -- that risks
spending another round changing something that doesn't move the needle, or introducing a new bug,
while still not fixing what Chase is hearing.

What would actually separate signal from confound: a trace recorded with the Screenshots checkbox
OFF (small camera icon in the Performance panel's recording settings), and/or Chase's own read on
whether the flutter is just as bad with DevTools closed entirely during normal play (not recording
at all) -- if it's noticeably worse specifically while a trace is recording, that points at the
recording overhead itself rather than something fixable in the app. Also worth revisiting: the
macOS graphics-switching setting from earlier in this project's history that's mitigated similar
symptoms before -- given today's data adds real evidence for GPU-side contention, it's worth
checking whether that toggle still helps with the current, milder symptom.

### Round 18 follow-up: second trace (081019) replicates the exact same picture

Chase sent a genuinely new trace an hour later (`Trace-20260909T081019.json.gz`, confirmed
different by hash from the two duplicate uploads before it). Same read on both sides: renderer JS
thread ~75% idle, Tone's clock worker ~99.9% idle -- no code-level bug either time. GPU process's
main thread was ~100% busy again, essentially identical to the first trace.

New detail this pass: DevTools was still recording with Screenshots on (450 shots again), and the
screenshots are landing about every 29.5ms -- i.e. close to one screenshot per rendered frame,
not some low-rate background sample. That's a real, continuous per-frame GPU readback/encode cost
baked into the recording itself, which lines up suspiciously well with a GPU process that's
saturated in a smooth, non-spiky way rather than in bursts. Doesn't prove it's ALL recording
overhead, but it's a stronger reason than before to suspect a meaningful chunk of that ~100%
number is DevTools capturing its own filmstrip, not SAMPLUR's rendering.

Still no code change -- both real traces agree on the JS side (fine) and can't be trusted on the
GPU side without one recorded with Screenshots off. That's still the one piece of data that would
actually move this forward.

### demo2.sam: fixed abrupt loop-back ending (Chase's in-progress demo song, not the shipped app)

Chase uploaded his in-progress demo project (`demo2-04a58deb.sam`) and asked for a creative fix:
looping back to the start sounded abrupt, not seamless. Decoded the actual embedded WAV audio and
step data for the song's final pattern (P8) rather than guessing from the JSON alone, to see what
was really happening at the loop boundary. Added a Kick+Crash accent on step 1 of P8 so the loop-back
moment now lands on a real hit instead of dead air, giving it a natural "reset" feel. This only
touched the project's own `.sam` save file, not `index.html` -- no app code changed. Delivered as
`demo2 - seamless loop.sam` for Chase to drop back into his sample folder and re-test by ear.

### Pattern Mode: right-click a keyboard key to clear its pattern assignment

Chase asked for a direct way to unassign a pattern from a key on the big on-screen keyboard while in
Pattern mode -- previously the only way to clear one was indirect: select that exact pattern, turn on
Assign Mode, then click the same key again to toggle it off. Added a proper right-click context menu
instead, reusing the app's existing `.track-ctx-menu`/`.ctx-item`/`.ctx-danger` components (the same
ones `showPatternContextMenu()` uses for pattern-tab right-clicks) so it looks and feels consistent
with the rest of the app.

- New `showKbKeyContextMenu(midi, x, y)` function (placed just above `pressKbKey()`): looks up
  whether the right-clicked key has a pattern assigned (`state.keyPatternMap[midi]`), and if so shows
  a single-item menu, `Clear "<pattern>" From This Key`. Clicking it deletes the key's map entry and
  re-renders the keyboard; registered through the standard `pushUndo()` convention so it's undoable.
  Closes on outside-click or Escape, matching every other context menu in the app.
- The previously no-op `contextmenu` listener on each `.kb-key` element (`renderKeyboard()`'s
  per-key event-binding loop) now calls this new function when in Pattern mode; still does nothing
  in Instrument mode.
- Added a `title` tooltip ("Right-click to clear this key's pattern assignment") to any key that has
  a pattern assigned, in both the white-key and black-key HTML-template generation code, since there
  was previously no visual hint that right-click did anything.
- Checked for a second/mobile-specific keyboard render path with its own key-context-menu binding --
  none exists; the only other `contextmenu` listener found in the file belongs to the unrelated
  mini chord-piano grid inside the STEPS panel, which already has its own separate clear-note
  behavior and wasn't touched.

Verified with `node --check` on the concatenated script blocks (passed) and brace/paren balance on
the concatenated style blocks (1588/1588 braces, 2232/2232 parens -- unchanged, since no CSS was
touched this round). **Awaiting Chase's hands-on test** in Pattern mode once deployed.

### Task #637 -- resolved: the track-to-track transition smoothing fixed the audio crackle

Chase confirmed the audio noise/crackle is gone and the app now works the way he needs it to. The
fix that resolved it was the track-transition smoothing work from earlier in this log (the voice
pooling + `liveSet*` live-update fixes replacing per-tick `buildAudioChain()` rebuilds, plus the
tab-visibility stale-catch-up-step guard) -- after many rounds of theories that retested negative,
this is the one that actually did it. Closing out task #637.

### Clear Tiles: scope to the current pattern only, not every pattern on the track

Chase flagged that right-clicking a track and choosing "Clear Tiles" was wiping that track's tiles
across every single pattern in the song at once. Confirmed in `clearTrackTiles()`: it looped over
`state.patterns` (every pattern) instead of just `state.currentPattern`, unlike Copy Tiles/Paste
Tiles right next to it in the same menu, which have always been scoped to just the active pattern.
Rewrote `clearTrackTiles()` to match that same current-pattern-only scope (patterns/chordPatterns/
velPatterns for just `state.currentPattern`), keeping the existing undo/redo support. Other patterns
on that track are no longer touched.

### Restored the pencil/eraser step-tile cursors

Chase asked for the custom pencil (empty tile) / eraser (filled tile) cursor icons back on the step
grid -- these had been swapped to plain `crosshair`/`cell` browser cursors back during the FX-tab
crackle investigation, as a cheap way to rule out custom SVG cursors as a cost while chasing that
bug. Since the crackle turned out to be caused by something else entirely (see the resolution above),
there's no longer a reason to keep the plain cursors. Pulled the original pencil/eraser SVG data-URIs
back out of `old versions/index1.html` (where the code comment said they'd been archived) and
restored them verbatim to `.step-cell:not(.active):hover` / `.step-cell.active:hover`.

Verified both changes with `node --check` on the concatenated script blocks (passed) and brace/paren
balance on the concatenated style blocks (1588/1588 braces, 2233/2233 parens -- the +1 paren is the
restored `url(...)` cursor calls, expected and balanced).

### Round: audio noise confirmed fixed (task #637 closed) + 4 revisions

Chase confirmed the audio crackle/noise is gone since the track-to-track transition smoothing
landed -- "It works the way I need it to now." Closing out task #637 for good; no further audio
investigation needed unless something new comes up.

**1. Default color for a Pattern-mode key whose pattern has no color set.** Chase asked for a
deliberate color instead of "light gray." Traced it: `trigColorFor()` was falling through to CSS's
`var(--amber)` default when a pattern had no color chosen via the Patterns tab's right-click color
swatches -- and `--amber` (`#f2b838`) is the EXACT same hex as `TRACK_COLORS.yellow`, so an
uncolored pattern looked visually identical to an explicitly-yellow one (not gray, but not a
deliberate choice either). Added `DEFAULT_TRIG_ACCENT = '#22d3ee'` (cyan) -- distinct from all 5
assignable track colors, so it reads clearly as "no color set" rather than as an accidental 6th
option. `trigColorFor()` now always resolves to a real accent (the pattern's chosen color, or this
default) instead of ever returning an empty style string; updated the CSS fallback to match for
belt-and-suspenders consistency.

**2. Play/Pause/Stop behavior clarified (no code bug found).** Chase asked what the standard DAW
move should be: does Play pick up where you paused, or start over? Traced the actual mechanics:
the PLAY button already toggles real Play/Pause (`Tone.Transport.pause()`/`.start()` with no time
argument preserves position -- resuming from exactly where you left off, matching every major DAW's
Play/Pause convention), and the separate STOP button already fully rewinds to step 0 on every press
(also standard -- Stop always returns to the top; that's what distinguishes it from Pause). So the
actual transport logic was already correct and needed no change. The real bug was the STOP button's
own tooltip, which said "Hit STOP once to stop/pause" -- promising pause-like behavior that the code
never actually provided (Stop has always rewound on the very first press), which is exactly the kind
of mismatch that would produce the confusion Chase described. Fixed both tooltips to describe what
each button actually does: Play/Pause now says it resumes from where you left off; Stop now says it
rewinds to the pattern start (and a second press also jumps back to Pattern 1, unchanged from
existing double-tap behavior).

**3. Rewrote the Karyn dedication + renamed its section title.** Replaced the settings-page
dedication paragraph with Chase's new wording (leukemia diagnosis, hospital waiting rooms, building
SAMPLUR as an outlet, donate link) and bolded her full name "Karyn Jeanne" in the body text (the
old text only referenced "Karyn" and bolded that instead). Renamed the section label from
"Dedicated to Karyn Jeanne" to "The Story Behind SAMPLUR" per his ask for something better than a
plain "About SAMPLUR" -- keeps the warmth of the original while reading less like a static credit
line.

**4. Replaced the built-in demo with Chase's own "demo2" project ("Demo Tape").** This was the
biggest piece of the round. Researched the existing demo/tutorial machinery before touching
anything:
- The old demo (`buildMozartDemo()`) procedurally synthesized a small Mozart string-quartet
  arrangement in code -- no embedded audio at all. Chase's uploaded `demo2-c8cdab0b.sam` (10 tracks,
  40 patterns, real recorded/embedded WAV audio per track, no linked sample folder) is a completely
  different shape: a real saved project file, ~2.75MB of embedded base64 audio.
- Embedded the file's raw JSON verbatim as a new `EMBEDDED_DEMO_JSON` string constant (escaped for
  safe inclusion in a JS string literal, verified byte-for-byte round-trip through `JSON.parse`
  before touching anything else). A new `getEmbeddedDemoData()` helper returns a **fresh** parsed
  copy on every call (never a shared/reused object) and sets the display name to "Demo Tape" --
  deliberately fun-but-simple per Chase's ask, fitting the app's hardware/console aesthetic (a nod to
  actual tape decks). This matters more than it sounds: `applyPatchData()` assigns each track's
  `patterns`/`chordPatterns`/`velPatterns` arrays onto `state.tracks` BY REFERENCE, not by cloning
  them -- reusing one shared parsed object across multiple loads (the initial load, then again every
  time the tutorial resets the demo) would let live tile edits mutate that shared object in place and
  permanently corrupt every demo load after the first. Fresh `JSON.parse()` each time sidesteps that
  entirely, the same way opening a real file from disk always does.
- New `buildEmbeddedDemo()` replaces the call to `buildMozartDemo()` inside `loadDemoOrOverride()` --
  loads via the exact same `applyPatchData()` path a real "Open File" uses, then `isDemoLoaded = true`
  (this is what makes Save silently route to Save As instead of overwriting, the existing "never
  overwrite the demo" protection from task #295/#312 -- confirmed it applies automatically here with
  no new code, since it's keyed off the same flag).
- **Reset-to-pristine after the tutorial.** Chase specifically wants any track/tile edits made
  *during* the guided tutorial (it has a step where you drag a sample onto the browser to add a
  track, and a "Build a Rhythm" step where you paint tiles) to NOT stick around once the tutorial
  ends -- but changes made *afterward*, freely exploring, should stay for that session. Found the
  existing partial mechanism (`tutPrePaintSnapshot`/`revertOnLeave`) only ever covered the tile-paint
  practice step, not a track added via drag-drop, an FX effect added during the FX step, or any
  knob/slider nudged along the way. Rather than hand-patch each individual teachable moment (fragile,
  easy to miss the next one added later), added one unconditional full-project reload in
  `endTutorial()`: stop playback cleanly, then `applyPatchData(getEmbeddedDemoData())` again --
  the same proven round-trip, not new machinery. Confirmed this is safe to run unconditionally by
  checking both call sites of `startOnboardingTutorial()`: it is ONLY ever invoked immediately after
  `loadDemoOrOverride()` (the splash "Try the Demo" button and the empty-Sample-Browser "Play Demo"
  button) -- so the tutorial can never be running on a real user project, and this reset can never
  clobber someone's own song. `endTutorial()` already fires on every exit path (normal completion,
  the Skip button, and the last-step click), so this one hook covers all of them.
- **Left `buildMozartDemo()` and its Mozart-specific pattern data/synth helpers in place but unused**
  rather than risk removing something shared with other code paths (e.g. the string/synth tone
  renderers) without a full audit -- flagged as a possible future cleanup, not touched this round.
- **File size, said plainly:** `index.html` grew from ~769KB to ~3.5MB because of the embedded audio
  (2.75MB of base64). That's a real, permanent increase to what every visitor downloads on first
  load -- there's no way around it for a single-file deployment shipping real recorded audio instead
  of synthesized tones like the old demo did. Flagging this now rather than after deploy in case
  Chase wants to revisit (e.g. a lighter demo, or hosting the audio separately) once he's felt the
  actual load time on samplur.io.
- Preserved the project's own saved settings exactly as uploaded: `loopMode: PATTERN` (not ALL), so
  by default only the current pattern loops rather than auto-chaining through all 40 -- Chase can
  switch patterns manually via the pre-existing `keyPatternMap` (18 keys already mapped) or LOOP
  mode, same as any project. Didn't second-guess this since it's how he left the file himself.

Verified: `node --check` on the concatenated script blocks (passed clean at the new ~3.29M-character
combined size) and brace/paren balance on the concatenated style blocks (1588/1588 braces -- no CSS
touched besides task 1's cursor-fallback edit, 2229/2229 parens -- the -3 vs. last round's 2233 is
the trig-color CSS fallback losing its nested `var(--amber)` calls, expected and still balanced). Also
independently confirmed the embedded JSON string evaluates and round-trips through `JSON.parse`
correctly via a standalone Node check before wiring it into the load path.

**Awaiting Chase's hands-on test** of all four, especially #4 given its size -- particularly: does
"Demo Tape" load and play correctly, does Save correctly refuse to overwrite it (routes to Save As),
and does running the tutorial on it and finishing/skipping actually restore the pristine demo while
still letting him freely edit afterward.

---

### September 9, 2026 -- Tutorial polish round (10 items) + FX picker redesign + dialog buttons + drum kit expansion

**1. Tutorial step 2 ("Instrument & Pattern Mode"): unfog the pattern grid, keep side panels
fogged.** `fogEls` widens the unfogged window to `tracks`+`kbWrap` together -- since `kbWrap` spans
the full screen width, that band would also expose the Sample Browser/Sample Controls columns as a
side effect (same fog band, since they sit in the row above `kbWrap`). Added `extraFogEls` to patch
those two columns back over on top, leaving just the keyboard and pattern grid visible, per Chase's
ask.

**2. Tutorial step 3 ("Sample Browser"): center the "new track"/"Replace Sound" drag labels.** Both
`.place-badge` (green) and `.replace-badge` (amber) used `position:sticky; left:154px`, pinning them
to a fixed pixel offset near the left edge of the scrollable tracks column instead of centering in
whatever's actually visible. Changed both to `left:50%; transform:translateX(-50%)`, the standard
fix for centering a sticky element within its visible scroll viewport.

**3. Tutorial step 6 ("The Mixer"): highlight the track the user added or last touched, default
Brass.** Traced how track selection already flows through the tutorial: `addTrackWithSample()`
(the Sample Browser drop handler) sets `state.selectedTrackId` to the newly added track, and nothing
between steps 3-6 resets it, so it was already defaulting correctly to Brass (the demo's first
track, `state.tracks[0]`, which is also what the project loads with initially) when nothing gets
touched. The one real gap: `setSeqTab('mixer')` -- which calls `scrollSelectedRowIntoView()` to
scroll the selected track into view -- no-ops if the mixer tab happens to already be active (e.g.
stepping back and forward through the tutorial), silently skipping the scroll. Step 6's `enter()`
now calls `scrollSelectedRowIntoView('mixer')` directly in that case.

**4. Tutorial step 17 ("Press Play") / Recording step: scroll to the user's actual track instead of
a stale hardcoded one.** The Recording step (16) was still searching for a `viola`-named track --
left over from the old Mozart demo, which no longer exists in "Demo Tape" -- and falling back to
`state.tracks[state.tracks.length-1]` (whatever the last track happens to be) when that search came
up empty. Replaced that with `selectedTrack() || state.tracks[0]`: the track the user's actually
been working with, defaulting to Brass. Press Play (17) now also carries `scrollIntoViewEl:()=>
tutFocusRow()` so that same track stays in view rather than resetting to a fixed spot.

**5. Redesigned the Add Effect (FX picker) menu to match the premium hardware-console aesthetic.**
Chase liked the existing buttons/colors but felt the popup itself read as a generic dark dropdown
rather than part of the console. Added: four recessed corner rivets (layered radial-gradients under
the panel background) plus a heavier double-ring bezel on `.fx-picker-pop`, matching the bolted-panel
language used elsewhere; a recessed "digital nameplate" header (`.fx-picker-hd`) with the same green
phosphor glow treatment as the patch-name readout, topped with a thin multi-color LED strip that
cycles through every effect accent color (green/cyan/amber/pink/purple/blue) rather than a plain
flat label; and a small colored LED dot next to each effect's name in the grid, reinforcing its
per-effect color identity. All existing per-effect colors and icons are unchanged.

**6. Simplified the overly wordy LOOP/keyboard-mode explanation.** This was step 9 ("Loop: Pattern
vs. All"), not step 7 as Chase's message said -- step 7 is "The FX Tab" and doesn't mention loop
mode at all; step 9's copy is what matched "the LOOP function with the keyboard mode" ("This also
applies to Keyboard Mode → Pattern: tap a pattern key and PATTERN loops it forever, ALL just jumps
in there and keeps chaining forward"). Trimmed to two short lines: "PATTERN: repeats just the
pattern you're viewing, on loop. ALL: plays every pattern in order, start to finish." -- dropped the
keyboard-mode tangent entirely per "keep it simple."

**7. Tutorial step 11 ("Build a Rhythm"): work correctly on an empty pattern.** This step invites
the user to click tiles to add notes, but it called the shared `pickTutorialFocusTrack()` helper,
which hunts for whichever track+pattern combo already has the MOST existing notes -- backwards for
a step demonstrating "add a note," and it could also land on a pattern other than P1 even though the
step's own copy says "everything you see right now belongs to P1" (the demo's saved
`currentPattern` is actually `"P6"`). Replaced that call with the same "track the user's been
working with, default Brass" pattern used in items 3-4, pinned to P1 to match the copy. Works
identically whether that pattern already has notes on it or is completely empty -- an empty pattern
is exactly the case "click a tile to add a note" is demonstrating. (Steps 12-15, which reuse
`pickTutorialFocusTrack()` for their own "explain existing notes/chords/velocity" purposes, call it
independently and are unaffected by this change.)

**8. Tutorial end: force LOOP:ALL + Pattern-mode keyboard when Play is actually pressed.** The
Press Play step already set `state.loopMode='ALL'` on entering the step, but the pristine-demo
reload that fires when the user clicks Play (`endTutorial()` → `applyPatchData(getEmbeddedDemoData
())`) resets `state.loopMode` back to whatever the demo file has saved (PATTERN) once that async
reload resolves -- which could silently flip the loop mode back mid-playback. `endTutorial()` now
takes an optional `fromFinalPlay` flag; the tutorial's Play-button click handler passes `true`, and
only in that case does the post-reload callback re-force `loopMode='ALL'` (plus refresh the loop
button UI) and switch the keyboard to Pattern mode. The Skip button and other exit paths still call
`endTutorial()` with no argument, so skipping doesn't presume the user wants playback configured.

**9. Premium console styling for every dialog/popup button.** Audited the shared `.app-modal-btn`
system (used by the generic `showAppModal()` confirm/alert dialogs across the app -- clear-pattern
confirms, clone track, delete track, missing-sample relink, project-open-failed, export-failed,
new-patch confirm, etc.) and found it was still flat/plain while nearly every other popup in the app
(Export, Settings, Save/Load, FX picker, FX settings) had already been console-ified in earlier
rounds. Rebuilt it to match `.btn-hw`'s bevel-and-glow treatment: dark gradient body with inset
highlight/shadow for the neutral case, and the same lit-console glow treatment as `.btn-hw.on` for
`.primary` (green) and `.danger` (red) -- so colored buttons keep their color, just styled
consistently with the rest of the hardware aesthetic instead of flat fills.

**10. Expanded the starter sample kit with 9 new genre-specific drum/percussion sounds.** Added to
`renderDrumHit()`/`STARTER_KIT`/`DRUM_DUR`, each leaning on a different corner of Tone.js rather
than repeating the existing oscillator+noise-through-a-filter pattern:
- **Trap 808** (`trap808`) -- long pitch-sliding sub through `Tone.Distortion` for a saturated growl.
- **Lo-Fi Kick** (`lofikick`) -- filtered kick finished with `Tone.BitCrusher` plus a pink-noise
  "dust" layer for degraded-sample character.
- **Techno Clap** (`technoclap`) -- the usual multi-tap noise clap routed through a short
  `Tone.FeedbackDelay` so the taps smear into a warehouse-style tail.
- **Trap Hat** (`traphat`) -- two differently-filtered noise/oscillator layers for an ultra-short,
  bright tick that cuts through a fast hi-hat roll.
- **Dembow Kick** (`dembowkick`) -- punchier/faster reggaeton kick with a light `Tone.Distortion`
  bite.
- **Timbale** (`timbale`) -- tightly bandpassed triangle oscillator with a quick pitch drop, a
  Latin/salsa metallic shell tone distinct from the existing Tom.
- **DnB Snare** (`dnbsnare`) -- noise+body layers pushed through `Tone.Distortion` for a tighter,
  grittier drum & bass/jungle snap.
- **Dub Click** (`dubclick`) -- a rim click baked together with `Tone.PingPongDelay` so the one-shot
  itself carries a few dubbed-out echoes.
- **Industrial Hit** (`metalhit`) -- `Tone.FMOscillator` with a high modulation index for an
  inharmonic metal-clang character, closer to a struck plate than a tuned drum.

All nine live in the existing "Drums" folder in the Starter Sounds browser alongside the original
15.

Verified: `node --check` on the concatenated script blocks (passed clean, ~3.30M combined
characters) and brace/paren balance on the concatenated style blocks (1593/1593 braces, 2313/2313
parens -- both balanced after this round's CSS additions).

**Awaiting Chase's hands-on test of all ten**, especially #5 (FX picker look), #8 (loop mode
sticking through the tutorial-end reset), and #10 (do the new drum sounds actually sound good/fit
their genres).

**#5 follow-up, same day: second pass on the FX picker.** Chase liked the new digital-nameplate
title but said the option cards still didn't feel like they belonged in the app -- the rivets/glow
chrome from the first pass was still fundamentally a decorated list row. Kept the outer popup
(corner rivets, bezel, nameplate header) and switched the individual effect cards to a different
metaphor: each one is now a small stompbox pedal -- a full-width colored top plate with the icon
silkscreened on it, the name/description centered below, and a real footswitch button (a metallic
dome with a colored LED under the cap, tinted per-effect, brightening on hover and depressing on
click) at the bottom of the card. Mobile's existing left-aligned strip-card layout was left
untouched aside from adding the same small footswitch for consistency. Verified: brace/paren
balance (1600/1600, 2327/2327) and `node --check` both clean.

**#5, third pass, same day: dropped the color, shrank the rows.** Chase's feedback on pass two:
buttons too big, colors not working. Both earlier passes leaned on color to sell the "hardware"
identity (a colored gradient plate, then a colored stompbox+footswitch) -- pulled that out
entirely and switched to the same restrained language the real FX chain pills already use
elsewhere in the app (`.fx-slot`): a compact single-line row (steel/glass chrome, ~40px tall
instead of the ~110px+ pedal cards) with the icon glyph as the ONLY colored element -- no colored
fills, borders, dots, or glow anywhere else. Removed the per-option LED dot, the footswitch, and
the header's multi-color LED strip (kept the green phosphor-glow title, which Chase said he did
like). Grid went from 4 columns to 3 at a narrower popup width to suit the shorter rows. Mirrored
the same de-colorizing pass onto mobile's cards (dropped the colored top strip and icon glow,
kept the neutral steel card + tinted glyph, switched the icon+text back to a horizontal row to
match the new compact height). Verified: brace/paren balance (1591/1591, 2291/2291) and `node
--check` both clean.

**#5, fourth pass, same day: fit every effect on one screen.** Chase liked the neutral/compact
row look from the third pass but said the panel was still "too long" -- he wanted every button
visible at once, no scrolling. Diagnosed: the popup was centered on screen with no max-height,
and at 3 columns the 15 effects (grouped into 4 categories: SPACE & TIME, MODULATION, DYNAMICS,
CHARACTER) plus their 4 category-label rows stacked into 7 option rows total -- tall enough to
run off the top/bottom of a shorter laptop screen with nothing to catch it. Widened `.fx-picker-pop`
from `repeat(3, 1fr)` / `min(880px, 92vw)` to `repeat(5, 1fr)` / `min(1040px, 94vw)`: at 5 columns
every category (the largest, CHARACTER, has 5 effects) fits its items in a single row, so the
whole list is now 4 option rows instead of 7. Also added `max-height:90vh` + `overflow-y:auto`
to the popup as a safety net so on a genuinely short viewport it scrolls in place rather than
clipping off-screen, though at 5 columns it should now fit whole on virtually any desktop screen.
Mobile's full-screen drawer version was untouched -- it's a different layout (2-column, already
scrolls by design as a phone drawer) and wasn't part of Chase's complaint. Verified: brace/paren
balance (1591/1591, 2292/2292) and `node --check` both clean.

**#5, fifth pass, same day: bigger panel, shorter rows, scroll off entirely.** Chase asked for
the panel to be taller and a little wider, the option buttons much shorter, and confirmed the
scrollbar should be gone -- everything must fit inside the panel with no scroll. Changes to
`.fx-picker-pop` (desktop, `:not(.mobile)`): width `min(1040px,94vw)` -> `min(1120px,95vw)`,
`max-height:90vh` -> `96vh`, `overflow-y:auto` -> `overflow:hidden` (no scrollbar, ever), outer
padding `18px 16px 16px` -> `14px 14px 12px`, grid row gap `5px` -> `4px`. Shrank each
`.fx-picker-opt` row: icon badge 26px -> 20px (svg glyph 15px -> 12px), row padding `7px 10px` ->
`5px 8px`, icon/text gap `9px` -> `7px`, name font `12px` -> `11px`, hint font `10.5px` -> `9.5px`,
removed the 1px gap between name/hint lines. Tightened the category-label rows (`.fx-picker-cat`
padding `10px 4px 5px` -> `6px 4px 3px`, font `11px` -> `10px`) and the header nameplate
(`.fx-picker-hd` padding `9px 12px` -> `7px 12px`, bottom margin `12px` -> `8px`). Net effect:
meaningfully more panel real estate plus a much shorter content stack, so the 4-row/15-effect
grid sits comfortably inside the enlarged panel with room to spare -- no scrollbar needed.
Mobile's full-screen drawer was left as-is. Verified: brace/paren balance (1591/1591, 2293/2293)
and `node --check` both clean.

**#5, sixth pass, same day: reverted the shrunk fonts, went wider/taller instead, and stopped
truncating hint text.** Chase said he liked round 4's row sizing (26px icon, 12px name, 10.5px
hint) better than round 5's shrink, and asked for the panel taller and wider, the buttons
narrower in width, but with all text guaranteed to display. Reverted `.fx-picker-opt`/`-name`/
`-hint`, `.fx-picker-cat`, `.fx-picker-hd`, and the outer panel padding back to their round-4
values. To get narrower buttons despite the bigger font, went from 5 to 6 grid columns and
widened the panel further (`min(1120px,95vw)` -> `min(1220px,96vw)`) -- more columns actually
makes each button narrower even on a wider panel, since the extra width gets eaten by the extra
column. The real fix for "make sure all the text displays": `.fx-picker-opt-name` and
`-hint` were switched off `white-space:nowrap` + `text-overflow:ellipsis` onto normal wrapping
(`white-space:normal;overflow-wrap:break-word`) -- previously the hint text (some as long as
100 characters, e.g. the mastering EQ effect) was being cut off with "..." at the narrow column
width; now it just flows onto as many lines as it needs. This is also what makes the panel
genuinely taller, not an arbitrary min-height -- each row grows to fit its wrapped hint (all
rows still get equalized to the tallest one via the existing JS pass in `openFxPicker`). Scroll
stayed off (`overflow:hidden`) per the prior request. Verified: brace/paren balance (1591/1591,
2300/2300) and `node --check` both clean.

**#5, seventh pass, same day: title bar hugs the title, close-X dropped, buttons wider, icons
bigger.** Two more revisions to the same panel. (1) The desktop title bar (`.fx-picker-hd`) was
a flex row with `justify-content:space-between` stretched full width so it could push the
close-X to the far right edge; Chase wants the bar sized to just the title, no X. Removed the X
from the desktop path entirely in `openFxPicker` (only appended now `if(isMobile)` -- it's still
there on mobile's full-screen drawer, which has no "click outside" surface to close it any other
way) and added `.fx-picker-pop:not(.mobile) .fx-picker-hd{width:fit-content;justify-content:
flex-start;}` so the pill background hugs the title text. Desktop still closes via click-outside
(`onOutside`) or Escape (`onEsc`), both already wired up. (2) Widened the buttons: kept the grid
at 6 columns but grew the panel another 60px (`min(1220px,96vw)` -> `min(1280px,97vw)`) -- with
column count unchanged, that extra width lands entirely inside each of the 6 columns, ~10px
wider apiece. (3) Enlarged the icon badge so the effect icons are actually readable: `.fx-icon`
26px -> 34px, its svg glyph 15px -> 20px. Verified: brace/paren balance (1592/1592, 2306/2306)
and `node --check` both clean.

**#5, eighth pass, same day: dropped the corner rivets, brought the close-X back.** Two quick
revisions. (1) Removed the four corner-rivet radial-gradients from `.fx-picker-pop`'s
`background`, leaving just the plain `linear-gradient(180deg,#28282c,#1a1a1d 40%,#131315)` panel
gradient -- no more bolt marks at the corners. (2) Re-added the close-X to the desktop header in
`openFxPicker` (round 7 had dropped it, relying on click-outside/Escape instead, but Chase wants
it visible again). The title bar still hugs its content (`width:fit-content` from round 7) rather
than stretching full row width -- the X just slots in as another flex child next to the title
with the existing 10px gap, so the bar now hugs "title + X" instead of the title alone. Verified:
brace/paren balance (1592/1592, 2289/2289) and `node --check` both clean.

**#5, ninth pass, same day: close-X back to its normal corner spot, hint font +1px.** Chase
clarified round 8's X placement wasn't what he meant -- he wanted it in the conventional spot
these close buttons sit in elsewhere in the app (e.g. `.fx-settings-hd`: title left, X pinned to
the far right edge, via `justify-content:space-between` across the full header bar), not tucked
right next to the title in a content-hugging pill. Dropped round 7's `width:fit-content;
justify-content:flex-start` override on `.fx-picker-pop:not(.mobile) .fx-picker-hd` entirely, and
added `justify-content:space-between` back onto the base `.fx-picker-hd` rule -- the bar spans
the full row again and the X sits at the right edge, matching the established convention. Also
bumped `.fx-picker-opt-hint` (the button description text) from 10.5px to 11.5px. Verified:
brace/paren balance (1591/1591, 2288/2288) and `node --check` both clean.

### September 10, 2026 -- Five-item tutorial + volume-reset round

**1. Tutorial step 1: green outline no longer runs off-screen on the left/right.** Step 1's
target (`kbWrap`) spans the full viewport width, so `tutBoundsRect()`'s desktop clamp bounds
(`left:0, right:window.innerWidth`) pinned the ring's edges exactly flush to the true edge pixels
of the browser window. That left zero room for the ring's glow (its `box-shadow` reaches ~27px
beyond the box at peak pulse), so the glow -- and visually, the ring itself -- looked like it was
running off the edge of the screen. Inset the desktop clamp by 24px on each side
(`left:24, right:window.innerWidth-24`); this benefits every full-width-target step, not just
step 1. Mobile's clamp (app-element-relative) was untouched.

**2. Tutorial info cards: premium console styling, especially the buttons.** `.tut-callout` and
its three buttons (`.tut-back-btn`, `.tut-skip-btn`, `.tut-continue-btn`) were still flat/plain.
Rebuilt them on the same `.app-modal-btn` bevel-and-glow pattern used everywhere else in the app's
dialogs (see task #706): dark gradient body with inset highlight/shadow at idle, lift + glow on
hover, a pressed-in look on click, and the Continue button keeps its lit-green "primary" treatment.

**3. Tutorial step 2 ("Instrument & Pattern Mode"): keep the pattern grid fogged until the user
actually touches the MODES switch.** Previously the pattern grid unfogged immediately on entering
the step, before the user had done anything -- Chase felt that made the reveal feel arbitrary
instead of a payoff for interacting. Added a new flag, `tutModeInteracted` (declared alongside the
other `tut*` interaction flags, reset in `startOnboardingTutorial()` and again in this step's own
`enter()`), set `true` only inside the MODE switch's own PATTERN/INSTRUMENT click handlers. The
step's `fogEls()` now only includes the pattern grid once that flag is set; before that, only the
keyboard is visible, matching the same "fogged until you interact" pattern used elsewhere in the
tutorial.

**4. Tutorial step 2: switching to Instrument mode auto-selects the Vocal Ah track.** Wired into
the same INSTRUMENT-mode click handler as #3 above -- when the tutorial is active and the user
clicks INSTRUMENT, it now looks up the track named "Vocal Ah" (confirmed present in the embedded
demo data) and selects it if it isn't already selected, so the example the user sees lines up with
what the step is describing.

**5. Right-click "Reset to Default" on every sound-level control.** Chase asked for this on the
Mixer volume faders, plus "all knobs that involve sound level," including levers in Sample
Controls. Built one shared helper, `showResetToDefaultMenu()`, reusing the app's existing
`.track-ctx-menu`/`.ctx-item` component (same one `showKbKeyContextMenu` and the Patterns
right-click menu already use) -- pass it a position, a label, and a callback, get a one-item
right-click menu back. Wired it onto:
- **Mixer per-track Volume fader** -- resets to 0dB, the confirmed new-track default
  (`volume:0` in the track-defaults object, checked at two locations in the file).
- **Mixer Master Volume fader** -- resets to -9dB. Resolved an ambiguity here: a comment near
  `buildOfflineMasterBus()` mentions "0dB" but only as a hypothetical example of a project where
  the user happened to leave the fader there, not the actual default -- `masterVol` is declared as
  `new Tone.Volume(-9)`, so -9dB is the real default and what the reset now targets.
- **Sample Controls VOL knob** -- same 0dB target as the mixer fader, for the same track.
- **Sample Controls EQ MIDS/HIGHS/LOWS sliders** -- reset to 0dB (flat), their confirmed default
  (`eq:{mid:0,high:0,low:0}`). These are literal dB gain levels, so they count as "sound level"
  under Chase's phrasing.

Deliberately excluded: Pan and Pitch knobs (stereo position / tuning, not level), and the
Cutoff/Resonance/Saturation filter controls (tone-shaping, not level) -- none of these are "sound
level" in the sense Chase described. Each reset is a no-op if the control is already at its
default (no menu action, no undo entry), and every real reset registers with `pushUndo` like any
other user-facing change.

Verified: `node --check` on the concatenated script blocks (clean) and brace/paren balance on the
concatenated style blocks (1591/1591 braces, 2317/2317 parens -- CSS was untouched this round, so
the count didn't move from the prior entry).

**Awaiting Chase's hands-on test of all five**, especially #3/#4 together (Instrument mode
reveal + Vocal Ah auto-select) and #5 (right-click reset on faders/knobs/sliders).

### September 10, 2026 -- Transport LCD redesigned to stop looking like the project selector

Chase: "The counter and spectrum viewer thing in the transport bar I think looks way too similar
to the project selector and it bothers me." Confirmed the root cause in the CSS: `.transport-lcd`
(the waveform + time counter box) and `.patchbar` (the project selector) used the *exact* same
recipe -- identical background gradient (`linear-gradient(180deg,#03150c,#081f13 55%,#03150c)`),
identical border, identical 6px border-radius, identical inset box-shadow, identical green
phosphor text glow -- sitting directly next to each other in the header. Two differently-purposed
controls skinned as the same component.

Offered Chase three directions (recolor+reshape, regroup with transport buttons, or a different
shape entirely) plus a combo option; he picked "different shape entirely." Replaced the
rounded-rect black-glass pill with a circular metal-rimmed porthole/gauge:
- `.transport-lcd` -> `.transport-scope-group` (flex wrapper) + `.transport-scope` (the circle
  itself): 32px round window with a radial dark-glass fill, a brushed-metal rim built from
  stacked `box-shadow` rings instead of a flat border, and a soft radial highlight overlay for a
  curved-glass sheen -- a different framing material entirely, not just a recolor of the same box.
- `.live-wave` (the canvas) now fills the circle and is itself clipped to `border-radius:50%`, so
  the existing waveform/bars/VU-meter drawing (unchanged -- same `drawScope`/`drawBars`/`drawVu`
  functions, same right-click menu to switch between them) now reads through a round "porthole"
  instead of a rectangular screen. Bumped the canvas's native resolution from 240x36 to a square
  120x120 so it stays sharp at the new size.
- The time counter (`.mobile-time-counter`) moved out of the shared box entirely -- it's now just
  glowing green digits sitting directly on the header panel, no background/border of its own. With
  nothing boxed around it, there's nothing left to visually rhyme with the patch selector's pill.
- Removed `.lcd-divider` (the vertical rule that used to separate the waveform from the counter
  inside the old shared box) -- no longer needed now that they're not sharing a box.
- Mirrored the same size changes into the mobile breakpoint and the `html.force-mobile` block
  (both shrink the circle to 22px, matching the old 22px-tall mobile treatment), per the project's
  established mobile/force-mobile-mirror convention.

Verified: `node --check` on the concatenated script blocks (clean, drawing functions untouched)
and brace/paren balance on the concatenated style blocks (1591/1591 braces, 2316/2316 parens).
**Awaiting Chase's look** -- particularly whether 32px reads as the right size for the circle and
whether the bars/VU-meter visualizations (which are rectangular content) look right clipped to a
round window.

**Follow-up, same day: Chase loved the porthole, asked to fix the Bars visualization and drop
VU entirely.** "The Bars are hard to see" -- diagnosed three compounding causes: 12 bars with
1px gaps got squeezed to a couple pixels wide each at the porthole's tiny 32px display size; the
near-black-green fill (`rgba(56,217,140,...)`) barely contrasted against the porthole's own
dark-green glass background; and full-height bars near the left/right edges of the canvas were
getting sliced off by the circular mask (a circle is only as wide as the full canvas at its
vertical center, narrower everywhere else). Rewrote `drawBars()`: fewer, thicker bars (12 -> 6),
inset 16% from each edge so tall bars stay inside the circle instead of getting clipped, capped
max height at 70% of the canvas so bars never reach the most-clipped top of the circle, a
brighter mint fill (`rgba(130,255,197,...)`) with a `shadowBlur` glow so it actually pops off the
dark glass instead of blending in, and a higher floor opacity (.78 minimum vs the old .5) so bars
read clearly at normal playback levels instead of only near clipping.

Also removed the "Level Meter (VU)" option per Chase's ask ("lets just get rid of the 3rd
option") -- deleted it from the right-click menu's option list, dropped `'vu'` from the
saved-preference validation (so any old localStorage value of `'vu'` now falls back to the
`'scope'` default instead of erroring), and removed the now-unused `drawVu()` function, its
`vuSmoothed` state variable, and its branch in the per-frame draw dispatch. Only Waveform
(Scope), Spectrum (Bars), and Off remain.

Verified: `node --check` on the concatenated script blocks (clean) and confirmed no remaining
references to `drawVu`/`vuSmoothed`/`'vu'` anywhere in the file.

**Follow-up #2, same day: Bars still "pretty much unseeable" during real playback.** The round-2
fix (fewer/thicker bars, brighter color, glow) improved contrast but didn't touch the actual bug:
the dB-to-height mapping, `(db+48)/48`, required an individual FFT *bin* to average close to 0dB
(i.e. clipping-loud) before a bar reached any real height. A single bin's energy is always far
quieter than the mix's overall perceived loudness -- with 64 FFT bins splitting the signal's
energy, per-bin dB rarely gets anywhere near 0, so in practice almost every bar sat near-zero
height through normal, non-silent playback. Classic "spectrum analyzer that never seems to
react" bug.

Rewrote the level calculation in `drawBars()`: reads the *loudest* bin in each bucket (peak)
instead of averaging them, so one strong frequency isn't diluted by its quieter neighbors;
remapped against a realistic per-bin dynamic range (-72dB floor .. -16dB ceiling, instead of the
old -48..0) so ordinary playback actually reaches the upper half of the bars, not just a sliver
at the bottom; and added attack/release smoothing per bar (fast rise at 0.7, slower decay at
0.18 -- the same ballistics idea as a VU meter needle) via a new `barLevels` array so each bar
visibly holds and eases between frames instead of flickering, which was making it read as
"barely there" even on frames where it technically drew something.

Verified: `node --check` on the concatenated script blocks (clean). **Awaiting Chase's retest**
-- this is a genuine behavior fix (not just cosmetic), so it needs real audio playing to confirm.

### Mobile tutorial info cards shrunk (task #713)

Chase: "for mobile, can you make the info cards in the tutorial smaller? they are taking up too
much real-estate." Two-part fix, since the card's width is set inline by JS per-step
(`callout.style.cssText = width:${calloutW}px;...`) which overrides any CSS-only width, while
padding/font/button sizing come from plain CSS that was never mobile-scoped in the first place:

1. Added a mobile-only, more compact version of `.tut-callout` and its children inside the real
   `@media (hover:none) and (pointer:coarse) and (orientation:landscape)` block, mirrored as
   `html.force-mobile .tut-callout{...}` per the established force-mobile convention (task #419)
   so the desktop mobile-preview toggle matches real devices. Padding 20px 22px -> 12px 14px,
   step label 10px->8.5px, title 16px->12.5px, body text 13.5px->11px with tighter line-height
   (1.6->1.4) and smaller margins, row/button gaps trimmed, Back/Skip/Continue buttons
   11px/8px-16px padding -> 9.5px/6px-12px padding, and the side-ctas grid's button column
   narrowed from 116px to 92px to match.
2. Trimmed the 7 oversized per-step mobile `calloutWidth` overrides in `TUTORIAL_STEPS` (the 8th
   is an inverted desktop-only override and was left alone): 460->380, 230->200, 320->280,
   420->340, 380->320 (both occurrences), 360->300.

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1609/1609 braces, 2316/2316 parens -- balanced). **Awaiting Chase's
upload + on-device retest** to confirm the cards read as appropriately sized now.

### Mobile tutorial revisions round 2 (task #714)

Seven fixes from Chase's follow-up round:

1. **Step 2 card too long.** Root cause: this step used `side:'topSpan'` on mobile, which
   force-overrides `calloutWidth` entirely (`calloutW = Math.max(260, bounds.right-bounds.left-32)`
   -- spans nearly the full screen width no matter what width is set). Switched to `side:'top'`
   with an explicit `calloutWidth:280`, so the card now actually hugs its (short) text instead of
   stretching edge-to-edge.
2. **Step 3 card a little taller.** Added a new optional per-step `calloutMinHeight` field to
   `positionTutorialStep()` (applied as inline `min-height` alongside the existing width/position
   styles) and set it to 185px for this step on mobile.
3. **Step 7 FX "add an effect" menu unreadable/bunched up.** The mobile picker
   (`.fx-picker-pop.mobile`) was a cramped 2-column grid with small type. Switched to a single
   full-width column (scrollable, as Chase said was fine) and enlarged everything: icon badge
   28px->34px, name 13px->14.5px, hint 10.5px->11.5px (now 2-line clamp instead of 1), row padding
   9px 9px 8px -> 11px 14px, gap 6px->8px.
4. **Step 8 Transport bar should read unfogged, dropdown too.** Previously only the small
   transport-toggle button itself was unfogged pre-tap (rest of the header stayed dark). Restructured
   so `targets` is the full `.header` bar from the start (keeping the highlight ring on just the
   toggle button via `subTargets` + `hidePrimaryRing`/`subRingGreen`, same pattern as the
   Instrument/Pattern Mode step), and once the user taps it, targets expand to header +
   `.transportRow` so the opened dropdown stays unfogged too.
5. **Step 11 ("Build a Rhythm") card needs to sit lower + drop the P1/P2 copy + "tap" not
   "click."** Added `calloutGap` support to the `side:'bottom'` positioning branch (previously
   hardcoded to 14px) and set it to 60px on mobile for this step, so the card clears the revealed
   pattern instead of overlapping it. Text trimmed to just `'Tap a tile to add a note. Tap again
   to remove it. Try it.'` -- dropped the second paragraph about P1/P2 pattern tabs entirely per
   Chase's request.
6. **Step 12 ("One Track, Up Close") -- drop the highlight once the STEPS button is tapped.** The
   green ring around the STEPS button (via `subTargets`) previously stayed lit even after the
   panel was open. `subTargets` now checks the focus track's `stepsOpen` flag and returns `[]`
   once it's true, so the ring (and the fog reveal tied to it) clears itself once the button's
   done its job.
7. **Track close-X glyph 1px too low.** Wrapped the `×` in a `.track-close-glyph` span and gave
   it `transform:translateY(-1px)`, same technique already used for the FX-picker close button's
   glyph.

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1610/1610 braces, 2316/2316 parens -- balanced). **Awaiting Chase's
upload + on-device retest.**

### Report a Bug / Questions feature (task #716)

1. **Two tiny trigger links added to the bottom-right of the keyboard panel.** "Report a bug"
   and "Questions?" sit in a new `#kbFeedbackLinks` element, a sibling of `#kbWrap` positioned
   absolutely inside `.app` (bottom-right corner near the keyboard, above where the octave view
   sits centered on desktop). Placement was left to Claude's judgment per Chase's request --
   desktop shows them always-on at low opacity/contrast; mobile hides them until the keyboard
   drawer (`.kb-wrap.kb-open`) is actually open, using the same sibling-selector trick already
   used for `.kb-drag-handle`.
2. **New `showContactDialog(kind)` function** reuses the existing `.app-modal-*` premium dialog
   chrome (fogged backdrop, console-style card/buttons) and adds a dedicated bug-report icon
   (a small bug SVG with wiggling antennae) and question icon (a "?" in a circle with a pulsing
   ping ring), both looping CSS animations. Each dialog has an email field, a description
   textarea, inline validation, a sending/success/error status line, and Esc/backdrop-click to
   close.
3. **Submission wired to Web3Forms** (`fetch('https://api.web3forms.com/submit', ...)`), per
   Chase's choice of a free form-backend service over a PHP mail() script -- delivers straight to
   his Gmail as a normal form POST, no mail-client popup. Bug reports send with subject "SAMPLUR
   Bug Report"; questions send with subject "SAMPLUR Question Form". A `WEB3FORMS_ACCESS_KEY`
   placeholder constant sits right above the dialog code with a comment explaining Chase needs to
   sign up free at web3forms.com and paste his real key in -- until then, both forms show a clear
   inline error instead of silently failing.

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1636/1636 braces, 2341/2341 parens -- balanced). **Awaiting Chase's
Web3Forms signup + upload + on-device retest.**

### Report a Bug / Questions -- desktop placement revision (task #717)

Chase asked for the desktop trigger links to stop floating separately and instead become part
of the bar they sit above -- the Octave View row. Moved them: `renderKeyboard()` now appends a
`.kb-view-links` element (unique ids `kbFeedbackBugBtnBar`/`kbFeedbackQuestionBtnBar` to avoid
colliding with the mobile sibling's ids) as a sibling of `.kb-view` inside `.kb-keys`, absolutely
positioned at the same `top:115px` row, pinned `right:14px` -- same row as the OCTAVE VIEW
slider, right end of it, instead of `.kb-view`'s existing centering being touched (left it exactly
as task #680 already tuned it). Click listeners rebind each `renderKeyboard()` call, matching the
established pattern for every other control in that function. Added `.kb-view-links{display:none}`
to both the real mobile media query and the `html.force-mobile` mirror, since `.kb-view` itself is
desktop-only. The original floating sibling element (`#kbFeedbackLinks`, still a sibling of
`#kbWrap`) is now mobile-only -- its base (non-mobile) rule changed from floating
`position:absolute` to `display:none`, with `position:absolute;display:flex` moved into the
mobile-scoped override so it's self-sufficient there.

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1640/1640 braces, 2344/2344 parens -- balanced). **Awaiting Chase's
Web3Forms signup + upload + on-device retest.**

### Web3Forms access key wired in

Chase signed up and provided his real Web3Forms Access Key -- swapped it into the
`WEB3FORMS_ACCESS_KEY` constant, replacing the placeholder. Both the Report a Bug and Questions
forms should now actually deliver to his Gmail once uploaded. Verified: `node --check` clean.

### Contact dialog icon animations + blurred backdrop

1. **Bug icon: real fidgeting instead of a barely-visible antennae wiggle.** Split the antennae
   into two independently-timed groups (`.bug-antenna-l`/`-r`, staggered delays, bigger rotation
   swing) and gave each of the 6 legs its own class (`.bug-leg-1`..`-6`) with a transform-origin
   at that leg's actual body-attachment point and a staggered twitch animation, so legs kick in
   a scuttling, not-quite-synchronized pattern. Added a whole-body jitter (`bugBodyJitter`) using
   `steps(1,end)` timing so the body snaps into small offset/rotation jumps in three short
   bursts per cycle rather than smoothly tweening -- reads as a bug twitching, pausing, then
   scuttling again, instead of a slow uniform sway.
2. **Question icon: bigger, faster pulse per "make it more intense."** Two ping rings now fire
   half a cycle apart for a continuous overlapping double-pulse (was one ring, one pulse);
   amplitude widened (scale .6->1.75, was 1->1.45) and start opacity raised (.9, was .5); cycle
   sped up to 1.6s (was 2.2s). The question-mark glyph itself now also gently breathes in sync
   (`qMarkPulse`) for extra life.
3. **Blurred backdrop, scoped to just these two dialogs.** Added a `contact-modal-backdrop`
   class alongside the shared `.app-modal-backdrop` on this dialog only, with
   `backdrop-filter:blur(7px)` -- every other dialog/popup in the app that reuses
   `.app-modal-backdrop` is untouched.

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1677/1677 braces, 2385/2385 parens -- balanced). **Awaiting Chase's
upload + on-device retest.**

### Disabled the splash-logo mobile-preview tap (task, live-site cleanup)

Chase forgot to turn this off before going live: clicking the SAMPLUR logo mark on the splash
screen (desktop only, added back in the mobile-redesign work as a dev testing shortcut) cycled
through a fake mobile-preview mode. Not something real visitors should be able to trigger.
Disabled with a `return;` at the top of the click handler (one-line revert if he wants it back
for testing later), removed the "tap for a mobile preview" hover tooltip, and changed the logo's
cursor from pointer back to default so it no longer looks clickable.

Verified: `node --check` clean; brace/paren balance unchanged (1677/1677, 2385/2385).

### Tutorial step 7 (The FX Tab): follow the track the user actually touched

Chase reported that if a user adds a brand-new track on the Sample Browser step (instead of
replacing an existing track's sound), the FX Tab step's gold highlight box ends up out of frame
or in a weird spot. Root cause: the FX step's `subTargets` was hardcoded to `state.tracks[0]`'s
add-effect button, regardless of what the user actually did. The app auto-selects and
auto-scrolls to a newly-added track, so the view moves there while the ring stayed pinned to
track[0], now off-screen. Fixed to follow `selectedTrack()` (whichever track the user most
recently touched) with `state.tracks[0]` only as a fallback if nothing's selected yet -- the same
pattern the Mixer step just before it already uses. Verified: `node --check` clean.

### Mobile tutorial revisions round 3 (task #715)

1. **Step 2 card widened.** Follow-up to last round's narrowing (330px, was 280) -- 280 was
   overlapping the green highlight ring around the Instrument/Pattern mode switch.
2. **FX "add an effect" menu: real fix.** Chase reported it as "step 11" but the described
   behavior (gold + button, effects menu panel, cut-off text) is the FX Tab step's picker.
   Two actual bugs found: (a) `#tutorialOverlay` sits at z-index:620, above the mobile FX
   picker's z-index:500 -- so the tutorial's gold ring stayed floating visibly on top of the
   full-screen picker even though the info card was already hidden. `openFxPicker()` now hides
   the whole overlay (not just the card) while the picker's open, restoring it on close. (b) Last
   round's "readability" fix still clamped the hint text to 2 lines (`-webkit-line-clamp:2`),
   which was the actual cause of text getting cut off for effects with longer descriptions.
   Removed the clamp entirely -- hint text now wraps in full and each button's height grows to
   fit it, per Chase's OK to make them taller.
3. **Step 10 ("What a Step Is") moved to the right side** (mobile) -- was `side:'bottom'`,
   changed to `side:'right'`.
4. **Breathing room under card text, universal.** `.tut-callout-text` mobile margin-bottom
   9px -> 16px (both the real media query and the `html.force-mobile` mirror), so every step's
   card gets more air between the body copy and the buttons below it.
5. **Step 13 ("Notes, Per Step") trimmed to its first paragraph** -- dropped the second
   paragraph about USB-controller/scroll-wheel/OCTAVE VIEW octave navigation entirely.
6. **Step 14 ("Chord Generator") reworded.** "Click a blank step tile first." -> "Tap a
   pattern." (rest of the copy unchanged).

Verified: `node --check` on concatenated script blocks (clean, SYNTAX_OK) and brace/paren balance
on concatenated style blocks (1610/1610 braces, 2316/2316 parens -- balanced). **Awaiting Chase's
upload + on-device retest.**
