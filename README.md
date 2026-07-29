# kz-interpreter

Fully on-device, open-source Japanese/Chinese → English speech interpreter for
iOS and Android. No cloud calls, no paid APIs — see the architecture plan this
scaffold implements for the full reasoning behind each choice.

## Status

All 4 build units (Vosk STT, Argos/CTranslate2 translation, model
management/onboarding, main screen/error states/saved screen) are
**code-complete on the Dart/Flutter side**. Platform scaffolding
(`android/`) has been generated via `flutter create .`.

**Resolved**:
- ✅ Vosk: added as a Maven Central Gradle dependency — see "Native library
  setup" below.
- ✅ Font assets: Noto Sans JP/SC static regular-weight `.ttf` files
  downloaded and placed under `assets/fonts/` — see "Font assets" below.

**Still outstanding**:
- ⚠️ **CTranslate2 has no known Android build at all — genuine open
  blocker**, not a pending download. See "Native library setup" below for
  the 3 options.
- SentencePiece has no prebuilt binary either, but a better path than the
  original custom-wrapper plan was found (a community Flutter plugin) —
  not yet wired in.
- A real Vosk/Argos language-pack GitHub Release still needs publishing,
  with `manifest.json`'s checksums updated to match — see "Model packs"
  below.

## Project layout

```
lib/
  main.dart                     Entry point
  app.dart                      MaterialApp shell, theme, routing
  models/
    language.dart                Language enum (ja/zh/en)
    language_pack.dart            Describes one downloadable language bundle
    conversation_entry.dart       Persisted translation history record
  pipeline/
    stt_service.dart              STT interface (Vosk vs native OS)
    translation_service.dart      Translation interface (Argos/CTranslate2)
    tts_service.dart               TTS interface (Piper vs native OS)
    vosk_stt_service.dart          Vosk FFI impl (real, needs vendored libvosk.so)
    vosk_result_parser.dart        Pure JSON parsing for Vosk partial/final results (unit-tested)
    error_state.dart               ErrorState variants (no-speech/low-confidence/model-update)
    native_stt_service.dart        Native OS STT impl (English)
    argos_translation_service.dart Argos/CTranslate2 FFI impl (real, persistent isolate, needs vendored .so)
    sentencepiece_bindings.dart    (in native/) real dart:ffi bindings, needs vendored .so
    native_tts_service.dart        Native OS TTS impl (English; also used for Hear-it-aloud, FR-12)
    interpreter_pipeline.dart      Orchestrates STT -> Translation -> TTS, exposes errorStates
  native/
    vosk_bindings.dart              Real dart:ffi bindings for libvosk (needs vendored .so)
    ctranslate2_bindings.dart       Real dart:ffi bindings for libctranslate2 (needs vendored .so)
    sentencepiece_bindings.dart     Real dart:ffi bindings, custom wrapper (needs vendored .so)
    piper_bindings.dart             FFI binding shape for libpiper (STUB, v1.1 only)
  storage/
    model_repository.dart          Tracks installed language packs + paths + removal
    conversation_repository.dart   sqlite-backed conversation history + deleteById
  download/
    model_downloader.dart          Downloads + verifies + unzips (extraction via compute())
  ui/
    home_screen.dart                MainScreen: mic/caption/error-state/result-actions
    onboarding_screen.dart          First-run language pack setup (FR-9)
    saved_screen.dart                Conversations + language management (FR-11)
    conversation_summary.dart        Pure grouping logic for saved_screen.dart (unit-tested)
    app_fonts.dart / app_theme.dart  NFR-10/NFR-11 font + theme utilities
    language_selector.dart          JA/ZH source toggle
    widgets/mic_button.dart
    widgets/live_caption_view.dart
    widgets/error_state_view.dart    Renders FR-10 error/uncertainty states
assets/models/manifest.json     Real repo URL structure, placeholder checksums
assets/fonts/                   Noto Sans JP/SC .ttf files go here (not included, see below)
test/                            Unit + property-based tests (see each unit's code/summary.md)
```

## What's stubbed vs. real

**Real and runnable today:**
- Full UI: `MainScreen` (mic/caption/error-state/Hear-it-aloud/Save),
  `OnboardingScreen`, `SavedScreen` (conversations + language management,
  replacing the old separate history/model-manager screens)
- App architecture/wiring: `InterpreterPipeline` correctly orchestrates STT →
  translation → TTS, only translates on final (not partial) transcripts,
  persists exchanges to local sqlite, and exposes an `errorStates` stream
  (FR-10) that `MainScreen`'s `ErrorStateView` renders
- `NativeSttService` / `NativeTtsService` (English, via `speech_to_text` /
  `flutter_tts` plugins) — these should work out of the box
- `ConversationRepository` (sqlite) and `ModelRepository` (path resolution,
  `removeInstalled`, `isFirstRun`, real manifest loading — no more
  `UnimplementedError`)
- `ModelDownloader` — real download + checksum verification + unzip logic
  (extraction now runs via `compute()` so it doesn't jank the UI thread)
- `OnboardingScreen` + first-run routing in `app.dart` — fully functional,
  no native dependency; downloads real language packs once
  `manifest.json`'s checksums point at a published release
- `VoskSttService` / `vosk_bindings.dart` — real `dart:ffi` bindings against
  the official Vosk C API, mic capture via `record`, permission flow, a
  dedicated session `Isolate` so native calls never block the UI thread, and
  the no-speech/low-confidence detection logic (see
  `aidlc-docs/construction/unit-1-vosk-stt/`). **Still requires adding the
  `vosk-android` Maven dependency — see "Native library setup" below (NOT a
  manual `.so` download, corrected from the original plan).**
- `ArgosTranslationService` / `ctranslate2_bindings.dart` — real `dart:ffi`
  bindings, tokenize → translate → detokenize sequencing (BR-10), a
  persistent translation `Isolate` that keeps the direction-keyed model
  cache alive for the app's lifetime (see
  `aidlc-docs/construction/unit-2-argos-translation/`). **CTranslate2 has no
  known Android build (verified — see "Native library setup" below) — this
  is a genuine open blocker, not just a pending download.**
  `sentencepiece_bindings.dart`'s custom-wrapper approach should be replaced
  with the `sentencepiece_dart` community package (see below).

**Stubbed, needs real native work before this app functions end-to-end:**
- `PiperTtsService` / `piper_bindings.dart` — v1.1 only, needs real FFI
  bindings against a vendored Piper build
- `assets/models/manifest.json` — real repo URL structure, placeholder
  checksums until a real release is published (see "Model packs" below)
- `assets/fonts/*.ttf` — declared in `pubspec.yaml`, not yet present (see
  "Font assets" below)

This matches the build sequence in the plan doc: Vosk streaming via FFI
(`vosk_bindings.dart` → `VoskSttService`) and Argos/CTranslate2
(`ctranslate2_bindings.dart`/`sentencepiece_bindings.dart` →
`ArgosTranslationService`) — those two were the real technical risk — are
both done on the Dart side now. Everything else here is comparatively
mechanical.

## Setup

```bash
flutter pub get
flutter run
```

The app will run and show working UI, but tapping the mic will currently
throw `UnimplementedError` from the Vosk stub — that's expected until the
native library work below is done.

## Native library setup (required before this actually works)

**Correction (post-launch research, see audit.md)**: the original guidance
below assumed Vosk/CTranslate2/SentencePiece all publish plain `.so` files
on GitHub Releases for manual `jniLibs/` placement. That's wrong for two of
the three. Verified against real sources as of 2026-07:

### Vosk (Android) — DONE: Maven Central AAR dependency added
Vosk ships as a Gradle dependency, not a GitHub Releases binary. Already
added to `android/app/build.gradle.kts`:
```kotlin
dependencies {
    implementation("net.java.dev.jna:jna:5.13.0@aar")
    implementation("com.alphacephei:vosk-android:0.3.75@aar")
}
```
Gradle sync pulls both AARs; the bundled `libvosk.so` (per-ABI) is merged
straight into the APK automatically — no manual `jniLibs/` copying was
needed after all. `lib/native/vosk_bindings.dart`'s
`DynamicLibrary.open('libvosk.so')` finds it at runtime once Gradle syncs.
`vosk-android` version: **0.3.75** (check
[mvnrepository.com/artifact/com.alphacephei/vosk-android](https://mvnrepository.com/artifact/com.alphacephei/vosk-android)
for a newer release before shipping — pinned during this session, not
re-verified since).

Model files are separate from the library — still download
`vosk-model-small-ja-0.22`/`vosk-model-small-cn-0.22` and package them per
the language-pack zip structure `ModelRepository`/`ModelDownloader` expect.

### SentencePiece (Android) — solved differently: use an existing Flutter FFI plugin instead of a custom wrapper
No prebuilt `libsentencepiece.so` exists to download either, but there's a
better path than this repo's original custom-wrapper plan
(`lib/native/sentencepiece_bindings.dart`): the community package
[`sentencepiece_dart`](https://github.com/Sid911/sentencepiece_dart) is a
Flutter FFI plugin that **compiles SentencePiece from source automatically**
as part of the normal Android Gradle/CMake build — no binary hunting, no
custom C wrapper to write. It isn't published on pub.dev, so add it as a
git dependency in `pubspec.yaml`:
```yaml
dependencies:
  sentencepiece_dart:
    git:
      url: https://github.com/Sid911/sentencepiece_dart.git
```
**Recommended follow-up** (not yet done): replace
`lib/native/sentencepiece_bindings.dart` and the tokenizer half of
`ArgosTranslationService` with this package's API instead, retiring the
custom wrapper contract this repo originally planned. Do this before
relying on the SentencePiece half of Unit 2.

### CTranslate2 (Android) — **unresolved, genuine open blocker**
Verified: CTranslate2 has **no official Android/ARM build** and no known
community Flutter plugin ships one either (checked
[OpenNMT/CTranslate2#1683](https://github.com/OpenNMT/CTranslate2/issues/1683),
a LibreTranslate community thread asking the same question with no working
answer, and general package searches). CTranslate2 supports ARM64 as an
architecture (e.g. server-class ARM like AWS Graviton) but that is not the
same as a cross-compiled Android NDK build — none is published anywhere
found so far.

This is a real risk to Unit 2's Android translation path, not just a
missing download step. Options, roughly cheapest-to-most-expensive:
1. Cross-compile CTranslate2 from source for Android NDK yourself (the
   plan doc's own §7.2 flagged this general category of risk — CTranslate2
   has real backend dependencies like oneDNN/MKL that complicate an ARM
   cross-compile)
2. Search further for a community Android build before committing to (1) —
   this research pass did not find one, but didn't exhaustively check
   every possible fork/mirror
3. Reconsider the translation engine choice for Android specifically (e.g.
   a different on-device MT runtime with actual Android support) — a
   bigger architectural change than this README section, would need to
   revisit Unit 2's NFR Requirements decision
`libctranslate2.so` version: _(blocked — no source identified yet)_

### Piper (v1.1 only, not required for v1)
Still a stub (`lib/native/piper_bindings.dart`) — not researched yet since
v1.1 talk-back is explicitly deferred.

**iOS** — out of scope for this build (Android-first per Requirements
Analysis); vendoring approach (`.xcframework` under `ios/Frameworks/`) was
never verified against real sources and should be re-checked when iOS work
starts, given how wrong the original Android guidance turned out to be.

`lib/native/vosk_bindings.dart` and `ctranslate2_bindings.dart` already
contain real `dart:ffi` bindings against the *library's own C API* (not
Gradle/Maven-specific) — Vosk's binding code works unchanged once the AAR
dependency above is added, since Gradle handles the linking. CTranslate2's
binding code is ready to use IF a working `.so` is ever obtained, but that
remains blocked. `sentencepiece_bindings.dart`'s custom-wrapper approach is
superseded by the `sentencepiece_dart` package recommendation above.

## Model packs

Language models are downloaded on demand, not bundled in the app binary, to
keep the install size small (see `assets/models/manifest.json` and
`lib/download/model_downloader.dart`). `manifest.json` already points at the
real `iJerson/kz-interpreter` GitHub Releases repository — checksums are
placeholders until a release is actually published. Before shipping:

1. Build/export the actual model files:
   - Vosk: `vosk-model-small-ja-0.22`, `vosk-model-small-cn-0.22`
   - Argos: `ja→en`, `zh→en` (add `en→ja`, `en→zh` for v1.1 talk-back) — exact
     version still unpinned, see "Native library setup" step 5 above
   - Piper (v1.1 only): `ja_JP`, `zh_CN` voices, x-low tier to start
2. Zip each language's files together as one pack, with the zip's internal
   folder layout mirroring `ModelRepository`'s own structure directly
   (`vosk/<lang>/...`, `argos_to_en/<lang>/...`, including that direction's
   `sentencepiece.model`) — `ModelDownloader` extracts straight into
   `ModelRepository.modelsRootPath()`, so the zip's paths ARE the final
   on-disk paths, not renamed or restructured during extraction.
3. Host the zips as GitHub Releases assets on `iJerson/kz-interpreter`
4. Update `assets/models/manifest.json`'s `sha256` fields with the real
   checksums once published (the `url`/schema shape is already correct)

## Font assets

Japanese/Chinese text (partial captions, source-language display) uses
bundled Noto Sans JP/SC fonts rather than a web font CDN, keeping the app
fully offline (NFR-10). **Done** — `assets/fonts/NotoSansJP-Regular.ttf`
(2.4MB) and `assets/fonts/NotoSansSC-Regular.ttf` (2.5MB) are present:
static regular-(400)-weight instances, sourced via
[gwfh.mranftl.com](https://gwfh.mranftl.com) (a Google Web Fonts Helper
mirror that repackages the same OFL-licensed Noto families as static
per-weight files — smaller than the ~9.5MB/17.7MB variable-font originals
on Google's own GitHub repo, matching NFR Requirements Question 2's
weight-400-only decision).

Original steps, kept for reference / re-verification before shipping:
1. Download **Noto Sans JP** and **Noto Sans SC**, regular (400) weight
   only, from [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Sans+JP)
   (OFL-licensed, safe to bundle) — only weight 400 is needed (see NFR
   Requirements Question 2 in `aidlc-docs/construction/unit-4-main-screen/`).
2. Place them at:
   ```
   assets/fonts/NotoSansJP-Regular.ttf
   assets/fonts/NotoSansSC-Regular.ttf
   ```
3. `flutter pub get`/`flutter build` will fail with a missing-asset error
   until these two files exist.

## Next steps

See the accompanying architecture plan document for the full build sequence,
milestone breakdown, and open decisions (silence detection strategy, iOS FFI
packaging approach, model update strategy) still worth making explicitly
before diving into the native library work.
# kz-interpreter
