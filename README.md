# REDUCTIONS

A fully offline, dependency-free audio processor. A single-file HTML engine — shipped as an Android app or run in any modern browser — plays one local audio source continuously and applies a fixed sequence of 300 live effect patterns (100 composers × 3 slots × 10 s) on top of the stream. A third bus carries a synthetic choir driven by a gesture lexicon — 256 recipes across 8 personas, cast by the family of the current block. No network access: your audio never leaves the device.

## What the code does

- **Source handling.** Local file (picker or drag & drop) or a built-in 90-second stereo demo synthesized in-page (22050 Hz WAV). The source is connected via `<audio>` + `URL.createObjectURL()` → `createMediaElementSource()`. The browser streams the file from disk; it is never decoded into memory as a whole.
- **Pattern clock.** `pattern = floor(t / 10)`, `composer = floor(pattern / 3) % 100`, `slot = pattern % 3`. One full pass over the 100-composer list takes 50:00. Sources longer than that loop the list; shorter sources stop at end of file.
- **Seamless switching.** Each pattern's node chain is built on the idle bus (A/B). The previous bus fades out and the new one fades in over 0.9 s, after which the old nodes are stopped and disconnected.
- **Ring buffer.** A `ScriptProcessorNode` keeps the last ~4 s of the live signal in two `Float32Array`s. Granular and tape operations read their material from it.
- **Live operations** (Web Audio nodes): `dry, filt, ring, trem, pan, echo, comb, res, shaper, gate, dyn, notch, formant, space, chain, grain, freeze, cloud, harm, canon, phase, warp, tape, osc, clicks, silence, xf, alt`.
- **Tape operations**, rendered offline from a 1–4 s ring-buffer snapshot: `reverse, shuffle, loop, palin, speed, additive, stutter, crush, transient`.
- **Master chain.** Bus sum → lowpass (tone) → waveshaper (drive) → mid/side width → master gain → switchable compressor limiter → analyser (FFT 2048) → output. Reverb is a send into four feedback delays with stereo panning.
- **Voice bus.** A third bus (VB) runs glottal source → formant tract → breath, with its own level analyser. Registers `modal / fry / loft / whistle / ingressive` are cached `PeriodicWave` tables; biphonation adds an f0/2 sub and f0×1.5 intermodulation through a cached waveshaper; rolled-r is 27 Hz AM inserted once per voice. One 25 ms scheduler with 0.15 s lookahead builds 30 s or 50 s phrases on `audio.currentTime` — gestures are sub-units with breaths, pauses and rubato, and a phrase is never rebuilt on a 10 s pattern boundary. Auto phrase length is seeded and forced to 50 s on blocks 015 (Brody) and 054 (Kamin). Voice count is capped adaptively 6→4→3 by node load; the electronics duck underneath, never to full zero.
- **Determinism.** A seed derived from the source file name drives all randomized parameters (shuffle order, click timing, grain jitter, phrase length, gesture choice), so the same file always produces the same processing sequence.

## Data

`C` is an array of 100 composer entries: name, years, family (8 color-coded groups), and 3 patterns per composer. Each pattern holds a title, a fidelity mark (`d` documented technique, `r` reconstruction, `i` interpretation), a description, a historical reference, and an `fx` list of operations with parameters.

- The transformation vocabulary follows Trevor Wishart, *Audible Design* (1994).
- The composer selection is based on tENTATIVELY, a cONVENIENCE, "Top 200 Favourite Composers": http://idioideo.pleintekst.nl/Top100Composers.html
- Entries 015 (Brody) and 054 (Kamin) share a bell/echo motif: both died in the same car accident on 2010-04-11.

`AC_G` is the voice lexicon: 256 gesture recipes across 8 personas — Berberian, La Barbara, Cage (Aria / Song Books), Galás, Björk, children, creature, Hiller. Each recipe holds an id, persona, name, description, historical reference, color, pitch range, register, contour and duration.

- `AC_DIALECT` maps the 8 composer families to voice dialects; `AC_OVERRIDE` adds documented weights for Berio, Cage, Björk and Hiller. Casting auto follows the family of the current block, manual locks one persona.
- Children scale formants ×1.35 and stay in loft; choir gestures render magenta `#ff4fd8` — in the journal border and in the ring's inner voice arc.
- The litany text is Baudelaire, «Les Litanies de Satan» (1857, public domain), as French phoneme syllables.

## Interface

- **Transport.** Play/pause, ±30 s, loop of the current 30 s block, scrubbable timeline with per-block color segments and ghost preview. Keyboard: `Space`, `←/→`, `Home`, `M` (mute), `R` (record), `L` (loop), `A` (voice on/off).
- **Mixer** (persisted in `localStorage`). Volume, source↔effect balance, lowpass cutoff 200–18000 Hz, drive 1–20, reverb send, stereo width 0–2, playback rate 0.5–1.5× (changes tempo and pitch), density/quality mode (auto / 1 / 0.6 / 0.35; auto selects 0.55 on mobile or ≤4 CPU cores and scales grain, cloud and click counts), limiter on/off, reset, randomize, freeze.
- **Voice controls.** VOICE button (or key `A`): press once and the choir sings non-stop with the stream, press again to release; pause keeps the mode, play resumes it. Voices 1–6, duck electronics, casting (auto + 8 personas), breath, phrase length (auto / 30 / 50), litany toggle, choir unison toggle. Litany is a monotone recitative escalating to Schrei and is active only when the persona is Galás; unison detunes each voice and spreads it across the panorama. Reset returns 2 voices, 65% duck, auto casting, 50% breath, auto phrase, litany off, unison on.
- **Tabs.** Journal (pattern and voice log; neutral text hierarchy, the colored left border encodes the composer family or the voice persona), manifest (searchable list of 100 composers; clicking a row seeks to that 30 s block), diagnostics (graph state, ring buffer fill, live node counts per bus, voice phrase / litany / unison / lexicon rows, error log, self-test).
- **Ring visualizer.** Circular timeline of the 100 composer blocks with FFT bars in the current family color; tap or drag the ring to seek. Current composer and pattern info in the center. An inner arc tracks the current voice gesture in its own color.
- **Recording.** `MediaRecorder` on a tap of the master output (webm/opus, mp4 fallback). In the browser a download link appears; in the Android app the file is saved to Downloads via a native bridge.
- **Export.** Full manifest as JSON (including the voice lexicon, dialects and phrase settings); generated README.md.
- **Wake Lock.** Requested during playback where supported, to keep the screen on.

## Visual

Full-screen hypnotic canvas behind the interface: rotating polar waves and a swarm of ellipses, plus a CSS 3D Möbius ring on a 25-second cycle. Panels use `backdrop-filter: blur(16px) saturate(1.45)` to let the background breathe through the glass; on devices without backdrop-filter support a tint alone still glows. No decorative image assets — everything is rendered in CSS and canvas. The canvas loop pauses when the tab is hidden, and CSS animations are disabled under `prefers-reduced-motion`.

## Running

- **Android.** Install `app-release.apk` from [Releases](https://github.com/Neto4ka/REDUCTIONS/releases) (Android 7.0+, system WebView). The app declares no INTERNET permission — it cannot go online.
- **Browser.** Open `app/src/main/assets/reductions.html` directly (`file://` works for local files via object URLs), or serve the folder: `python -m http.server 8000`.
- **Build the APK.** `./gradlew assembleDebug` (JDK 17, Android SDK 34). Release APKs are built and signed by GitHub Actions (`.github/workflows/android.yml`) on every push to `main` and uploaded as the `reductions-release-apk` artifact; the signing key lives in repository secrets.
- The engine has no JS dependencies and no build step. It makes no network requests.

## Diagnostics and self-test

- Runtime errors and unhandled promise rejections are captured into an in-page error log with a badge counter.
- The self-test validates the dataset: 100 composers, 300 patterns, non-empty texts, known families and fidelity marks, and that every `fx` name maps to an implemented operation, including nested `chain`, `xf` and `alt` lists.
- Voice checks in the self-test: 8 dialects, every composer family has a dialect, gesture pool size, safe pitch ranges, a single voice scheduler, voice bus and level analyser wired.
- A per-pattern build failure is logged with composer/slot and operation name instead of interrupting playback.

## Requirements

Android 7.0+ (API 24) with the system WebView, or a modern browser with Web Audio API. `MediaRecorder` (recording) and Screen Wake Lock are optional and degrade gracefully. The only Android permission is legacy `WRITE_EXTERNAL_STORAGE` (Android 9 and below) for saving recordings to Downloads; on Android 10+ recordings are saved via MediaStore without any permission.

> [!CAUTION]
> Free and Open-Source Android is under threat. Google will turn Android into a locked-down platform, restricting your essential freedom to install apps of your choice. Make your voice heard – [keepandroidopen.org](https://keepandroidopen.org/).
