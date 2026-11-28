# ADR 0001: v1 architecture

- Status: proposed (decided with Derek in the kickoff session on 2026-11-28; approval tracked in issue #17)
- Deciders: Derek (product, architecture), Chief of Staff (fallback orchestrator)

## Context

Ski Fit Passport is a free, open-source, native iOS app. It replaces the rental-counter questionnaire with phone measurements and produces a portable fit profile. Code is written on Windows, where Xcode is unavailable. GitHub Actions macOS runners are the source of truth, and Derek's MacBook over SSH is a fast iteration loop with a live simulator.

## Hard rules (enforced in code, not only in docs)

1. **Size ranges only.** Photo error is a few mm and a Mondo half-size is 5 mm. `SizeRange` has no single-value initializer, and its init throws unless the span is at least one half-size. Results UI tests assert the range format.
2. **Never a DIN or binding setting.** No type, function, or card key computes or carries one. `BindingTechInputs` (height, weight, age, skier type, boot sole length) is data for a certified technician only. The SwiftLint rule `no_binding_setting` and negative-compile fixtures guard this.
3. **Privacy.** Photos and video stay in the app sandbox and are deleted after measuring by default. Nothing leaves the phone unless the user shares the card. The SwiftLint rule `no_network` bans networking APIs. `PrivacyInfo.xcprivacy` declares no collection, and a reflection test proves the profile and card hold no media.

## Decisions (kickoff, one question at a time)

| # | Topic | Decision | Rejected alternatives |
|---|---|---|---|
| 1 | Foot pipeline | Auto + confirm. Vision finds the reference, a homography maps the floor plane to mm, a Vision foreground mask outlines the foot, and the user confirms or drags heel, toe and width handles. | Fully automatic (silent wrong sizes); manual handles only (less polished); custom CoreML model (Later) |
| 1b | Scale reference | **Any known rectangle**: letter paper, A4, or any ID-1 card (85.60 x 53.98 mm, for example a hotel key or loyalty card), auto-classified by aspect ratio (1.294 / 1.414 / 1.586). Typed tape-measure entry is always available. A 2D reference is required because a handheld phone is tilted: four known corners give a homography, while a 1D scale bar (the ImageJ approach) assumes a perpendicular camera. | Paper only; card only (too small to extrapolate perspective across a 300 mm foot); printed ChArUco (printer rescaling) |
| 1e | Instep / volume | **Both**: self-report is the default, and an optional side photo measures instep height in mm. | Self-report only; side photo only |
| 2 | Dorsiflexion | **Inclinometer default** (phone flat on the shin during the weight-bearing lunge test; best-validated smartphone method). A camera body-pose mode is a labeled, less precise alternative. | Camera only; tape measure only |
| 3 | Data model | **Raw measurements are the source of truth**, metric internally, each `Measured<U>` with value, uncertainty, source and date. Recommendations are pure functions of (profile, `RulesetVersion`) and are never stored. The card embeds the derived values stamped with the ruleset version. Local storage only, no iCloud in v1. | Snapshot recommendations; snapshot on share |
| 4 | Card / QR | **Versioned plain text** (`SFP/1` header, `KEY value` lines, ASCII, metric, at most 200 bytes) that any stock camera shows legibly. Share sections: binding-tech inputs and body data are optional. | Fragment URL + web viewer (Later); app-only scheme |
| 5 | Code split | **`FitCore`** (pure Swift, Foundation only, also tested on Linux) + **`FitVision`** (Vision/CoreImage/CoreMotion behind protocols, tested on macOS with fixture photos) + a thin SwiftUI app generated from `App/project.yml` by **XcodeGen**. Minimum iOS 17 (needed for the foreground-mask API). | Single package; checked-in `.xcodeproj`; Tuist |
| 6 | CI | **Hybrid.** GitHub Actions is the merge gate: `lint`, `core` (Ubuntu + macOS), `vision`, and `app` (XcodeGen, then xcodebuild build + UI tests on a simulator, plus a `ui-screenshots` artifact). The MacBook is a T3 SSH device host for fast iteration, live simulator driving and on-device checks. It is never a GitHub self-hosted runner, because fork PRs on a public repo could run code on it. | Snapshot tests (later, maybe); single job; MacBook only |

## Shape (architect: two sketches, one picked)

**Shape A (picked): domain core + adapters.** `FitCore` owns every piece of state and rule. `FitVision` adapts Apple frameworks into FitCore types behind protocols (`ReferenceDetecting`, `FootSegmenting`, `MotionSource`, `PoseDetecting`). The app owns only the UI flow state and persistence. Each concept has one owner: measurements live in `FitProfile`, rules live in one `Ruleset`, and serialization lives in `CardCodec`.

**Shape B (rejected): app-centric MVVM.** View models call Vision and compute sizes inline. It is faster to start, but the math would only be testable in a simulator, rules would be duplicated across screens, and the hard rules could only be enforced by review.

```swift
// FitCore (Foundation only)
struct Millimeters, Centimeters, Kilograms, Degrees, Years      // branded, Comparable, Codable
struct Measured<U> { value: U; uncertainty: U; source: MeasurementSource; date: Date }
enum MeasurementSource { photo, sidePhoto, typed, selfReport, inclinometer, camera }
struct FitProfile { schemaVersion; feet: [FootSide: FootMeasurement]; instepReport; dorsiflexion;
                    body: BodyMetrics; ability: Ability; style: SkiStyle; bootSoleLength: Measured<Millimeters>? }
struct MondoSize       // half-size grid index
struct SizeRange       // init(lower:upper:) throws; span >= one half-size; no single-value init
struct LastWidthRange  // one or more bands: narrow | average | wide, "between bands" allowed
struct Recommendations { mondo: SizeRange; last: LastWidthRange; volume: VolumeHint;
                         pole: ClosedRange<Centimeters>; ski: ClosedRange<Centimeters>; flex: FlexBand; ruleset: RulesetVersion }
protocol Ruleset { static var version: RulesetVersion { get }; func recommend(_: FitProfile) -> Recommendations }
struct BindingTechInputs  // data only; nothing consumes it to produce a number
enum CardCodec { static func encode(_: CardPayload) -> String; static func decode(_: String) throws -> CardPayload }
enum Homography { static func solve(image: [Point2], world: [Point2]) throws -> Homography }
enum FootGeometry { static func measure(outline: [Point2]) throws -> FootHandles }
enum TibiaAngle { static func from(gravity: Vector3, mount: ShinMount) -> Degrees }
```

## Where formal / property-based verification pays off

1. **Mondo size-range mapping** (highest value). Bounded exhaustive check of every length from 150 to 350 mm on a 0.1 mm grid against every σ: contains-truth, never-single, monotone, widening (issue #7).
2. **Last-width band boundaries.** Exhaustive over width x length: a reading near a boundary always returns both bands.
3. **Ski / pole / flex mapping.** Monotone in height, within published bounds, and the dorsiflexion nudge is never stiffer.
4. **Card codec.** Seeded round-trip, decoder totality under fuzzing, and a size budget.
5. **Homography and tibia angle.** Properties over random synthetic camera poses and phone rolls with exact ground truth.

UI flows are covered by simulator UI tests with fixture injection, not formal methods.

## Consequences

- About 80% of the logic runs under `swift test` without a simulator, and FitCore is also checked on Linux.
- Camera and motion capture can't run in CI. Fixture images, CSV motion traces and DEBUG-only launch arguments stand in, and real-device accuracy is a manual check (`docs/manual-device-checks.md`, issue #15).
- Improving ruleset tables re-derives every profile without migrations, and shared cards keep the ruleset version they were made with.
