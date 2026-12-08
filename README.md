# Blind Assistant AI: Assistive Navigation & Object Perception System

**Version:** 2.0  
**Target Environment:** Android 11+ (physical testing completed on Android 12)  
**Test Device:** Physical Android smartphone with 4 GB RAM  
**Primary Framework:** Flutter 3.47+ / Dart 3.13+  
**AI / ML Engine:** TensorFlow Lite on-device YOLO11n (FP16)

---

## 1. Project Overview

**Blind Assistant AI** is an open-source assistive mobility research prototype designed to support environmental awareness for blind and low-vision users.

The application combines on-device object perception, directional obstacle guidance, voice interaction, and nearby-place discovery:

1. **Offline On-Device Object Detection:** Real-time obstacle detection using a YOLO11n FP16 TensorFlow Lite model.
2. **Monocular Distance Estimation:** Pinhole-camera geometry with real-world object-height priors and uncertainty gating. The app reports unknown distance when its geometric assumptions are not reliable.
3. **Directional Obstacle Guidance:** Temporal object tracking, directional classification, hazard prioritisation, and concise voice instructions.
4. **Coordinated Voice Guidance:** A serialized speech queue with urgent-warning preemption, guidance coalescing, and watchdog recovery.
5. **Nearby Place Discovery:** On-demand search using OpenStreetMap Overpass, with GPS-based place discovery.
6. **Interactive Map and Walking Routes:** Flutter Map with OpenStreetMap tiles, place markers, and optional OSRM pedestrian routes.
7. **Optional FastAPI Companion Server:** Developer telemetry, mDNS LAN discovery, and optional multimodal features such as BLIP scene captioning, RapidOCR text reading, and YOLO-World open-vocabulary search.

The core object-detection and obstacle-guidance workflow is designed to operate on-device without requiring an internet connection. Nearby-place discovery and map/routing features require network connectivity.

---

## 2. Real-World Device Testing & Performance

The Flutter application was successfully built into an Android APK and installed on a physical Android smartphone. The APK was also shared with other users.

### Device test environment

| Item | Result |
|---|---|
| Test environment | Physical Android smartphone |
| Android version tested | Android 12 |
| Device RAM | 4 GB |
| Intended Android compatibility | Android 11 and above |
| Flutter build | Successful |
| APK generation | Successful |
| APK distribution | Shared with other users |

### Reported runtime observations

| Metric | Observed result |
|---|---:|
| Object-detection latency | Approximately 5–6 ms |
| Detection frame rate | Approximately 20–25 FPS |
| Voice-guidance delay | Approximately 6–8 ms |
| Distance estimation | Generally close to measured physical distance |
| Distance mismatch in crowded scenes | Approximately 5–10% |
| Overheating | No overheating observed during testing |
| Battery behaviour | No significant battery issue observed during testing |

**Measurement note:** The latency figures above are the values reported during device testing. They are not presented as independently reproduced benchmark measurements. Detection/inference latency should be distinguished from the complete camera-to-guidance response time.

### Physical-device verification

The documented physical-device protocol contains 17 verification scenarios. All 17 were re-run and reported as passing on the test device.

| Test area | Passed | Total |
|---|---:|---:|
| App launch and permissions | 4 | 4 |
| Object detection and navigation | 6 | 6 |
| App lifecycle and voice commands | 4 | 4 |
| Maps, network fallback, and shutdown | 3 | 3 |
| **Overall** | **17** | **17** |

The verification covered:

- Cold launch and offline operation.
- Camera permission denial and permanent-denial recovery.
- Camera preview and on-device YOLO detection.
- Distance estimation and uncertainty gating.
- Left, centre, and right directional classification.
- Non-overlapping speech and urgent hazard preemption.
- Approaching-obstacle announcements.
- Camera background/resume lifecycle.
- Microphone permission handling.
- Voice-based nearby-place search.
- Next and Repeat voice commands.
- Interactive map and walking-route display.
- Offline place-search fallback.
- Navigation stop and camera release.

These results describe the tested device and test conditions; they do not establish certification or identical performance across all Android devices.

---

## 3. Repository Layout

```text
Blind-Asst-object-detection/
├── backend/                              # Optional FastAPI companion server
│   ├── app/                              # REST & WebSocket endpoints, mDNS, pipeline
│   ├── requirements.txt                  # Python dependencies
│   ├── evaluate_detector.py              # Precision, recall, and tensor evaluation
│   └── verify_models.py                  # TFLite model shape and quantization verifier
├── data/                                 # Indoor obstacle evaluation datasets & frames
├── docs/                                 # Technical documentation
│   ├── ARCHITECTURE.md                   # System architecture and pipeline specifications
│   ├── INSTALLATION_GUIDE.md             # Build and deployment steps
│   ├── ANDROID_PERMISSION_GUIDE.md       # Runtime permission design and recovery
│   ├── API_CONFIGURATION.md              # OpenStreetMap and OSRM configuration
│   ├── DEVICE_TESTING_GUIDE.md           # 17-step physical-device test protocol
│   └── KNOWN_LIMITATIONS.md              # Assistive boundaries, safety rules, and roadmap
├── frontend/                             # Flutter Android application
│   ├── android/                          # Native Android Gradle configuration
│   ├── assets/models/                    # YOLO11n TFLite model and labels
│   ├── lib/
│   │   ├── core/                         # Routing, theme, settings, providers
│   │   ├── features/                     # Navigation, places, settings, voice
│   │   ├── models/                       # Detection, bounding box, guidance, place models
│   │   └── services/                     # Detection, distance, guidance, TTS, GPS, routing
│   ├── test/                             # Automated unit and widget tests
│   └── pubspec.yaml                      # Dependencies and asset declarations
├── PROJECT_AUDIT.md                      # Codebase audit
├── IMPLEMENTATION_PLAN.md                # Master implementation plan
└── FEATURE_COMPLETION_CHECKLIST.md       # Engineering verification checklist
```

---

## 4. Quick Verification Commands

Run these commands from the `frontend` directory:

```powershell
# Check Dart / Flutter static analysis
flutter analyze

# Run automated unit and widget tests
flutter test

# Build a debug APK
flutter build apk --debug

# Build a release APK
flutter build apk --release
```

**Typical debug APK output location:**

```text
build/app/outputs/flutter-apk/app-debug.apk
```

The generated APK size depends on build mode, target architecture, and included assets.

---

## 5. Physical Android Phone Installation

1. Build the APK using the commands above.
2. Connect an Android phone through USB and enable USB debugging, or transfer the APK to the device.
3. Install using Android Debug Bridge:

```powershell
adb install -r "build\app\outputs\flutter-apk\app-debug.apk"
```

4. Follow the [17-step physical-device testing protocol](docs/DEVICE_TESTING_GUIDE.md).

---

## 6. Known Limitations

- Distance estimation uses monocular camera geometry and assumed object dimensions; it is not hardware depth sensing.
- Crowded scenes and objects with unusual dimensions can reduce distance-estimation accuracy.
- The baseline object-detection model does not reliably identify all mobility hazards, including stairs, curbs, drop-offs, transparent glass, and slippery surfaces.
- Low light and motion blur can reduce detection quality.
- Nearby-place search and pedestrian routing depend on network availability and third-party OpenStreetMap/OSRM services.
- GPS accuracy can vary, particularly indoors and in dense urban areas.

See [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md) for further details.

---

## 7. Assistive Safety Disclaimer

> [!CAUTION]
> **This project is an experimental assistive research prototype, not a certified mobility aid or life-safety navigation system.** It must never replace a white cane, guide dog, or attentive human companion. Object detection is probabilistic and monocular; obstacles and environmental hazards may be missed or detected too late. Testing and use must be conducted with appropriate safety precautions.
