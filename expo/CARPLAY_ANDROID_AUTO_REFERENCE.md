# CarPlay & Android Auto — scoping

This is a scoping document, not an implementation — nothing here is wired
into the app yet. It exists because "add CarPlay and Android Auto" looks like
one feature and is actually two unrelated platform integrations, each gated
by a business approval process neither code nor this repo controls, each
requiring native code outside what Expo's managed workflow does by default,
and each untestable from a Linux CI/dev container. Read this before writing
any native code, so the first real work goes toward the thing that's
actually the bottleneck (the approval, or the one incompatible dependency)
instead of UI that can't ship until that clears anyway.

**Status as of this writing: neither platform's approval/declaration has
been requested.** That is the actual first step, not a line of code.

---

## 1. What Driverse already has, and why that matters

Both platforms ultimately want the same four things, once a trip starts:
the route polyline, the current step's instruction, the distance/time to the
next maneuver, and an icon for the maneuver type. Driverse already computes
every one of these in JS — nothing here is new routing logic:

- `lib/mapboxApi.ts`'s `getDirectionsWithSteps()` returns exactly this shape
  today: `{ coordinates, distanceMeters, durationSeconds, steps: [{
  instruction, street, maneuverType, maneuverModifier, distanceMeters,
  durationSeconds }] }`.
- `app/(tabs)/map.tsx` already turns `maneuverType`/`maneuverModifier` into
  the icon set the in-app turn-by-turn HUD renders (`maneuverMeta()`), and
  already tracks `navigating`, `routeInfo`, and the current step index as the
  driver moves.

So the actual gap on both platforms is narrower than "build navigation" — it's
**bridging already-computed JS trip state to a native template the OS
renders**, plus everything upstream of that bridge (the approval, the native
project scaffolding, the lifecycle a car display requires). That native
template layer is also where almost all of the real work and risk sits,
because neither platform lets an app draw its own arbitrary UI on the car
display — both are constrained, OS-rendered templates (lists, a map
surface, a now-playing-style trip card), not a `<View>`.

---

## 2. CarPlay

### 2.1 The entitlement (the actual blocker)

CarPlay confirms **Navigation** as a supported app category
(developer.apple.com/carplay/: "Navigation apps can provide turn-by-turn
directions and show guidance in the instrument cluster or head-up
display."). But the entitlement that lets a built app actually run on
CarPlay hardware is requested separately from writing any code, through
Apple's "Request CarPlay app entitlement" page
(developer.apple.com/contact/carplay/) — which sits behind an Apple ID
login, so its exact form fields, prerequisites, and timeline aren't
verifiable from here. The full category list and stated review criteria are
in Apple's CarPlay Developer Guide PDF
(developer.apple.com/download/files/CarPlay-Developer-Guide.pdf), not on the
public page — read that before filing the request, since this doc can't
confirm its contents.

**Treat this as the first task, full stop.** Writing the native integration
before Apple has granted (or at least acknowledged) the entitlement risks
building against assumptions the guide would have corrected, for a
capability that might not be grantable to this app's current category/review
status yet.

### 2.2 Library and the one hard incompatibility found so far

`react-native-carplay` (github.com/birkir/react-native-carplay) is the
community library — it wraps `CPMapTemplate`, `CPListTemplate`,
`CPInformationTemplate`, `CPGridTemplate`, `CPSearchTemplate`,
`CPVoiceControlTemplate`, `CPAlertTemplate`, `CPActionSheetTemplate`, and
`CPTabBarTemplate`, pushed/popped imperatively (`pushTemplate`,
`popTemplate`, `presentTemplate`, …). For a navigation app, `MapTemplate` +
its `onStartedTrip` hook is the relevant one; the library does not name
`CPNavigationSession` or trip-guidance APIs beyond that hook in its docs.

**Its README states plainly: "No Expo support due to Scenes."** CarPlay
requires the app to adopt iOS's Scene-based lifecycle — a `PhoneSceneDelegate`
and a `CarSceneDelegate`, declared in `Info.plist` — which is native
AppDelegate/SceneDelegate surgery, not something a standard Expo config
plugin pattern (like this repo's `plugins/withReleaseSigning.js`, which only
touches Gradle signing config) is set up to do. It's very likely *possible*
to write a custom config plugin that injects Scene delegates into the
CNG-generated `ios/` project on every `expo prebuild` — this repo already
proves that pattern works for Gradle — but nobody has written the CarPlay
equivalent yet, and it would need to survive `prebuild --clean` exactly like
the signing plugin does.

The library's own `peerDependencies` (`react-native: ^0.60.0`, very loose)
say nothing about React Native's New Architecture, and the fetched docs don't
mention Fabric/TurboModules or Expo SDK 54 anywhere. Given this app runs
`newArchEnabled: true` and this repo's whole documented history is version
mismatches between a JS dependency and what autolinking actually built
(`LAUNCH_SAFETY_REFERENCE.md` §5b/§9/§10) — **New Architecture compatibility
needs to be verified by an actual build, on a Mac, before this library is
trusted**, not assumed from a loose peer-dep range.

### 2.3 Testing

The CarPlay Simulator ships inside Xcode — **macOS only**, no equivalent
anywhere on Linux. Nothing about this integration can be built, run, or
screenshotted from this sandboxed environment at any stage; every step past
"does it compile" needs a Mac with Xcode.

---

## 3. Android Auto

### 3.1 The review (lighter than CarPlay, but still gating production)

Good news relative to CarPlay: there's **no separate entitlement request or
waitlist** found for Android Auto navigation apps. The path is: enable
**Android Auto** under Play Console → (your app) → Advanced settings → Form
factors, then submit a build to any testing track. That triggers an
additional **car-quality manual review** against Google's car app quality
guidelines, on top of normal Play review — non-blocking in closed testing,
**blocking in production**. A navigation app needs to hit the "Car
optimized" tier, which includes requirement **NF-7**: a simulated "test
drive" mode (`onAutoDriveEnabled`) so Google's reviewer can exercise
navigation without actually driving. If Driverse isn't available in the
reviewer's country, they also need to be able to test with a mock-GPS app —
worth having a documented mock-GPS test route ready alongside the submission.

### 3.2 The APIs

Built on `androidx.car.app` (the "Android for Cars App Library"), which also
covers POI, IoT, and weather app categories — navigation is one of several,
not a bolt-on. The shape, confirmed from Android's current docs:

- **Manifest**: a `CarAppService` subclass declared with
  `<action android:name="androidx.car.app.CarAppService" />` and
  `<category android:name="androidx.car.app.category.NAVIGATION" />`, plus
  the `androidx.car.app.NAVIGATION_TEMPLATES` permission.
- **Templates**: `NavigationTemplate` and `MapWithContentTemplate` are
  current; `MapTemplate`, `PlaceListNavigationTemplate`, and
  `RoutePreviewNavigationTemplate` are deprecated as of API level 7 — don't
  build against the deprecated ones.
- **Trip state**: `NavigationManager` (via `carContext.getCarService`),
  driven with `navigationStarted()`, `updateTrip(Trip)`, and
  `navigationEnded()`; `Trip`/`Step`/`TravelEstimate` are the data classes —
  structurally a near-exact match for what `getDirectionsWithSteps()`
  already returns, which is the bridging point described in §1.
- **Other pieces**: `AppManager.showAlert` for `Alert`/`AlertCallback`,
  turn-by-turn heads-up notifications via `CarAppExtender`, audio focus via
  `USAGE_ASSISTANCE_NAVIGATION_GUIDANCE`, and instrument-cluster display via
  `androidx.car.app.category.FEATURE_CLUSTER` (API level 6+) if that's ever
  wanted beyond the head unit.

This is real Kotlin/Java: a `CarAppService` + `Session` + `Screen`
subclassing structure added to the native `android/app` module, which (same
caveat as the CarPlay config plugin) needs to be added through a config
plugin or committed native code rather than hand-edited post-`prebuild`, or
`expo prebuild --clean` erases it.

### 3.3 Testing

Needs Android Studio's **Desktop Head Unit (DHU)** — unlike CarPlay, this
*could* run on the same Windows machine already used for the Gradle AAB
builds (`EAS_BUILD_REFERENCE.md` §7), once Android Studio and the DHU
component are installed there. It cannot run in this sandboxed Linux
container, which has no Android SDK at all.

---

## 4. Recommended order of work

Doing the native UI work before the gating step clears risks building
against the wrong assumptions, or building something that can't ship yet
regardless of how correct the code is. In order:

1. **File the Apple CarPlay entitlement request now** (§2.1) — it's a form,
   not code, and it's the longest lead time in this whole list by far. Read
   the CarPlay Developer Guide PDF first.
2. **Enable Android Auto form factor in Play Console and read the car app
   quality guidelines in full** (§3.1) — also not code, much faster to
   clear than CarPlay, and surfaces the NF-7 test-drive requirement before
   any `NavigationManager` code is written around it.
3. **Android Auto implementation** — no Mac needed, can be test-driven with
   the DHU on the existing Windows build machine, and `androidx.car.app`'s
   `Trip`/`Step` model maps directly onto data this app already has (§3.2).
   Do this one first of the two platforms.
4. **CarPlay implementation** — only once the entitlement in step 1 has
   actually come back, and only after confirming `react-native-carplay` (or
   whatever's current then) actually builds under this app's New
   Architecture setup. This is the one that needs a Mac for every single
   verification step, so budget for that constraint explicitly — it cannot
   be scoped, built, or checked from this environment at all, at any point.

Neither platform's native code should be written speculatively "to get
started" ahead of its gating step — on CarPlay specifically, that risks
real native surgery (Scene delegates) against an entitlement that doesn't
exist yet, for a library whose New Architecture compatibility is unverified.
