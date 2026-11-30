# Telematics SDK Lab & Interactive Workbench

An original, standalone Android smartphone telematics SDK, Jetpack Compose sensor lab application, and split-screen HTML5/Node interactive workbench built to validate mobile sensor fusion, trip detection, crash classification, and multi-platform telemetry sync end-to-end.

> **Live Cloud Workbench (Temporary Demo Access):**
> - **URL:** https://telematics-sdk-workbench-687901748717.us-central1.run.app
> - **One-Click Unlock:** https://telematics-sdk-workbench-687901748717.us-central1.run.app/?unlock=DriveLab-2026!
> - **Temporary Passcode:** `DriveLab-2026!` *(public demo access to inspect synced multi-device trips & replay charts; scheduled for removal/rotation next week)*
>
> **Companion iOS Repository:** Native SwiftUI + `CoreLocation` + `CoreMotion` + `MapKit` edition maintained in [phillipsk/telematics-sdk-ios](https://github.com/phillipsk/telematics-sdk-ios).

## Live Demo

Animated walkthrough captured on a clean Android emulator running the 34-second synthetic urban route (Live Drive & G-G Friction Circle → Sensors Lab Oscilloscope & 2-Stage Impact Classifier → Trips & Multi-Modal Presets → Offline Route Map & Synchronized Chart Zoom → Architecture Guide). **Click the animation to open the full HD MP4 (`android_demo.mp4`):**

<p align="center">
  <a href="docs/media/android_demo.mp4">
    <img src="docs/media/android_demo.gif" alt="Android Telematics SDK Walkthrough Demo" width="320" />
  </a>
</p>

## App Screenshots

<table>
  <tr>
    <td align="center"><strong>Live Drive &amp; HUD</strong></td>
    <td align="center"><strong>Sensors &amp; DSP Lab</strong></td>
    <td align="center"><strong>Trips &amp; Presets</strong></td>
    <td align="center"><strong>Route &amp; Chart Zoom</strong></td>
    <td align="center"><strong>Architecture Guide</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/drive.png" alt="Live Drive Tab" width="175" /></td>
    <td align="center"><img src="docs/media/sensors.png" alt="Sensors Lab Tab" width="175" /></td>
    <td align="center"><img src="docs/media/trips.png" alt="Trips Tab" width="175" /></td>
    <td align="center"><img src="docs/media/trip_detail.png" alt="Trip Detail and Charts" width="175" /></td>
    <td align="center"><img src="docs/media/guide.png" alt="Architecture Guide Tab" width="175" /></td>
  </tr>
</table>

## 3-Day Multi-Device Field Validation & Engineering Findings

Over a 72-hour field test across **3 physical phones** (**Galaxy S23**, **iPhone 13 Pro**, and **Galaxy S20+**), both SDKs logged **25 real-world cloud trips** across **12 sessions**, including **8 simultaneous paired S23 vs. iPhone drives** and a triple-device comparison run (`S20+` + `S23` + `iPhone`).

### Cross-Platform Paired Drive Convergence (S23 Android vs. iPhone 13 Pro)

| Drive Session | S23 (Dist / Max Speed) | iPhone (Dist / Max Speed) | Δ Distance | Δ Peak Speed | Vert RMS (S23 vs. iPhone) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| Urban Loop A | 3.61 mi / 43.7 mph | 3.68 mi / 44.2 mph | 1.8% | 0.5 mph | 0.029g vs. 0.045g |
| Highway Corridor | 12.64 mi / 75.8 mph | 12.56 mi / 75.9 mph | **0.7%** | **0.0 mph** | 0.022g vs. 0.038g |
| Suburban Connector | 4.57 mi / 56.1 mph | 4.59 mi / 55.9 mph | **0.5%** | 0.2 mph | 0.023g vs. 0.049g |
| Arterial Commute | 7.95 mi / 68.2 mph | 7.96 mi / 67.9 mph | **0.2%** | 0.2 mph | 0.025g vs. 0.051g |
| 26.3-mi Highway Return | 26.27 mi / 63.2 mph | 26.29 mi / 63.2 mph | **0.1%** | **0.0 mph** | 0.021g vs. 0.047g |
| Urban Loop B | 3.10 mi / 49.5 mph | 3.48 mi / 50.4 mph | 10.8% | 1.0 mph | 0.040g vs. 0.047g |
| Urban Loop C | 3.33 mi / 44.8 mph | 3.27 mi / 44.9 mph | 1.8% | 0.2 mph | 0.032g vs. 0.044g |
| Short Hop | 0.40 mi / 23.6 mph | 0.30 mi / 23.6 mph | 33.4% | 0.1 mph | 0.009g vs. 0.063g |

### Key Takeaways & Field-Driven Fixes Shipped

- **Cross-Platform Kinematics Converged Within <1% on Highway Mileage:** Across all 8 paired runs (55+ miles on Friday alone), independent Android (`FusedLocation` + Rotation Vector) and iOS (`CoreLocation` + `CoreMotion`) pipelines agreed within **1.77% median distance delta** (**0.1%–0.7%** on highway runs) and **0.27 mph mean peak-speed delta**. Vertical vibration RMS ran ~2× lower on the mounted S23 (`0.021–0.032g`) than on iPhone (`0.038–0.051g`), cleanly reflecting physical mount coupling.
- **18 / 18 Real-World Phone Drops Rejected (0 False Collisions):** Stage-1 captured 18 high-G spikes (`3.5g–12.1g`, gyro up to `15.5 rad/s`) during normal handling and cabin bumps; Stage-2 GNSS Δv verification (`0–2 mph < 8 mph` gate) rejected 100% of them as `REJECTED_PHONE_DROP`.
- **Two-Tier Power Optimization (Fixing Always-On Drain):** Measured active consumption ran `6.1%/hr` (S23), `8.8%/hr` (S20+), and `12.5%/hr` (iPhone), with heavy standby drain caused by running Continuous High-Accuracy GNSS, zero-batch 50 Hz IMU (`~3,000 AP wakeups/min`), Foreground Services, and UI tickers while parked in `IDLE`. Both SDKs now drop to low-power dormant wake (`Geofence` + `ActivityRecognition` / `SignificantLocationChanges`) when backgrounded in `IDLE`, batch IMU samples (`2,000 ms` FIFO in background on Android = `~30 wakeups/min`), throttle FGS notifications to `>= 3s`, and suspend background UI tickers.
- **Indoor Dual-Provider Ping-Pong & Doppler Guard:** Field data uncovered an indoor S23 outlier (`951d7d64`) where running `GPS_PROVIDER` + `FusedLocation` concurrently while parked indoors caused alternating ~20 m multipath offsets (`100` FSM resets and inflated distance). Fixed `SensorPipeline` to use single-provider `FusedLocation` (with `GPS_PROVIDER` fallback only), protected `LocationSpeedArbitrator` from overwriting valid `0.0 m/s` Doppler fixes, gated cornering against loose-phone tumbles (`gyroMag <= 2.5 rad/s`), and reset `TripStateMachine` logs per trip.

## Repository Layout

- **`android/`** — Standalone Android SDK + Jetpack Compose app (`com.telematicslab.demo`, minSdk 26 / targetSdk 35)
- **`workbench/`** — Zero-build split-screen Simulator, Live USB Streamer, and Cloud Replay Server (`server.mjs`, HTML5 Canvas, Node 22)
- **`docs/media/`** — Emulator-captured demo video (`android_demo.mp4`), inline GIF preview (`android_demo.gif`), and lossless screen captures

## Architecture & Software Design Patterns

The SDK (`android/app/src/main/kotlin/com/telematicslab/demo/sdk/`) separates pure domain signal processing from Android platform plumbing using standard production patterns:

- **Facade Pattern (`TelematicsSdk`)** — Exposes a concise public API and lifecycle entry point while keeping internal coroutine dispatchers, storage, and sensor pipelines isolated behind the boundary.
- **Bridge & Strategy Pattern (`SensorEngineBridge`, `MotionFilterEngine`)** — Decouples raw 50 Hz IMU ingestion from interchangeable DSP implementations (`StandardLowPassEngine` single-pole IIR vs. `AdaptiveTwoStageFilterEngine` cascaded noise attenuation).
- **Decorator Pattern (`WakeLockGatingEventSink`, `WakeLockStateController`)** — Wraps driving event delivery with remote-configurable, `Locale.ROOT`-normalized WakeLock state policies.
- **Finite State Machine (`TripStateMachine`)** — Explicit `IDLE → VERIFYING → RECORDING ↔ STOP_PENDING → FINALIZING → IDLE` transitions with >65 m GNSS accuracy filtering, per-trip transition log isolation, and configurable stop hysteresis (`Manual Only`, `Quick 90s`, `Smart 5m`).
- **Zero-Allocation Circular Ring Buffer (`ImuRingBuffer`)** — Fixed primitive backing arrays (1,500 samples / 30s at 50 Hz) preventing GC pressure on hot sensor paths.
- **Observer / Unidirectional StateFlow (`StateFlow<TelematicsUiState>`)** — Drives Compose charts, synchronized timeline scrubbing, `1x–8x` timeline zoom, and full-screen modal inspection.
- **Host Fault Isolation & App Startup (`SdkSafeExecutor`, `androidx.startup`)** — Preserves structured concurrency `CancellationException` while trapping unexpected faults into telemetry, paired with modular `InitializationProvider` kickoffs, `ComponentCallbacks2` trim tracking, and API 30+ `ApplicationExitInfo` exit diagnostics.
- **2-Stage Impact & Phone-Drop Classifier (`DrivingEventDetector`)** — Combines peak G triggers from the ring buffer with gyroscope rotational tumble and pre/post GNSS speed change (Δv) to separate floor drops from collisions.
- **Bounded Offline Repository (`TripRepository`)** — 50 MB capacity cap with impact-preserving eviction, corrupt-file quarantine, Gzip idempotent chunking metadata, and JSON / CSV / GPX 1.1 export.

## Interactive Web Workbench (`workbench/`)

Open `workbench/index.html` locally for offline simulation & trip replay, or run `server.mjs` for USB live streaming and multi-device trip sync:

```bash
cd workbench
node --test tests/sim-engine.test.js tests/server.test.js
```

Stream live telemetry from an attached Android device over USB:

```bash
./workbench/launch-workbench.sh
```

For optional passcode-protected Cloud deployment with GCS persistence, configure `WORKBENCH_PASSCODE`, `WORKBENCH_SESSION_SECRET`, and `GCS_BUCKET` via environment variables at deploy time (never commit credentials).

## Quickstart & Testing (`android/`)

```bash
cd android
./gradlew :app:testDebugUnitTest :app:assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```
