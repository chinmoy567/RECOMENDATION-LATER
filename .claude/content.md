# Referee–Course Mapping

Courses each referee taught Chinmoy, with grades earned.

---

## Arif (Dr. Arif)

| Course Code | Course Name                          | Grade |
|-------------|--------------------------------------|-------|
| CSE 412     | Machine Learning Sessional           | A-    |
| CSE 429     | Computer and Cyber Security          | A-    |
| —           | Artificial Intelligence              | A     |
| —           | Data Mining                          | A     |
| CSE 442     | Data Mining Sessional                | A+    |

---

## Mamun (Dr. Mamun Ahmed)

| Course Code | Course Name                                  | Grade |
|-------------|----------------------------------------------|-------|
| CSE 221     | Computer Algorithms and Complexity           | A+    |
| CSE 224     | Digital Logic Design Sessional               | A+    |
| CSE 312     | Operating System Sessional                   | A+    |
| CSE 322     | Data Communications Sessional                | A+    |
| CSE 314     | Database Management System Sessional         | A+    |
| CSE 315     | Computer Architecture and Design             | A+    |

### Referee-Specific Content (Mamun)

**Rescue Robot Capstone Project — Mamun's Perspective (systems architecture & embedded depth)**

Source: GitHub repo `baiust999/robort-code-from-pi` (241 commits, ~5,500 lines of code)

Mamun Ahmed, having taught OS, algorithms, architecture, and data communications, speaks to the **systems engineering depth** of the project:

- **Four-tier architecture**: Chinmoy designed a teleoperated rescue robot for search-and-rescue operations over local Wi-Fi, spanning an Arduino UNO microcontroller, a Raspberry Pi 4 running three supervised Python processes, a local wireless network, and a React operator dashboard — roughly 5,500 lines of original code across embedded C, Python, and TypeScript.

- **Embedded firmware on extreme constraints**: The Arduino firmware ran a fully non-blocking cooperative `millis()` scheduler on the ATmega328P's 16 MHz processor with only 2 KB of SRAM (8,204 bytes flash — 25% of capacity, 377 bytes SRAM — 18%). Six periodic tasks: motor ramping (10 ms), safety supervisor (10 ms), HC-SR04 ultrasonic (50 ms), DHT11 temp/humidity + MQ-136 gas (2,000 ms), telemetry (500 ms), heartbeat (1,000 ms). No `delay()` anywhere in the main loop.

- **Hardware dead-man safety timer**: Guaranteed motor shutdown within 2 seconds of communication loss, independent of all software above it. The lowest tier that can still act holds the final safety authority. Boot state is pre-expired — if no host command arrives within 2 s of power-on, PANIC fires. Recovery is automatic when commands resume.

- **Four-stage command validation on Arduino**: Frame length check → opcode whitelist → numeric range clamp (0–255 for motors, 0–180 for servos) → state gate (motion rejected unless READY or ACTIVE). Invalid commands get NACK with specific error codes (ARG_MISSING, ARG_INVALID, ARG_RANGE, REJECTED, UNKNOWN).

- **Dual command validation (defence-in-depth)**: The Pi server (P1) clamped speeds, checked sequence numbers, and validated roles before forwarding over UART. The Arduino firmware independently re-validated before actuating. No single point of failure could send an unsafe command to the motors.

- **Process supervision**: P3 watchdog spawned and monitored P1 (control server) and P2 (media server). Health checks every 10 s with 5 s timeout; 3 consecutive misses trigger SIGKILL; 10 s cooldown before respawn. Exit code contract: code 0 = lock held by peer, code 2 = handshake failure, code 3 = invalid config (not restarted). `adopt(pid)` reattaches to surviving orphans after P3 restart. systemd Restart=on-failure as the outer layer.

- **Serial bridge with exclusive access**: `O_EXCL` on the serial port + `flock` on `/run/robot/p1.lock`. Startup handshake: DTR reset → 2 s boot wait → flush → send STOP 3 times at 200 ms intervals → send STATUS → wait up to 5 s for READY token or valid telemetry frame.

- **Hand-parsed NMEA GPS reader**: No `pynmea2` library — hand-written parser for GPRMC and GPGGA sentences with XOR checksum verification. `ddmm.mmmm` to signed decimal degrees conversion. Track points recorded only when the robot has moved ≥10 m (equirectangular distance approximation). GeoJSON export per session.

- **Ring buffer for telemetry replay**: 300 snapshots at 200 ms (60 seconds of history) in memory. On WebSocket reconnection, `resume_from` returns a `recovery_batch` with `gap_ms`. Dashboard does not draw replayed entries.

- **Structured telemetry logging**: 19-column CSV at 1 Hz (not the 200 ms broadcast rate — estimated 3.2 MB/hour for the full stream). `logrotate` with `copytruncate`. Writer re-emits the header when file is empty after rotation. Alert flags packed into a bitfield (9 conditions including temperature, gas, range, GPS loss, Wi-Fi warn/critical).

- **Production-grade deployment**: Idempotent `install.sh` creates a `robot` user (groups: dialout, video, audio), copies code to `/opt/robot`, builds a venv, copies config templates to `/etc/robot/`, enables `robot-watchdog.service`. Config files: `p1.env`, `p2.env`, `p3.env`, `thresholds.json`.

- **187 automated pytest tests, all passing**: Covering command validation (13), mission state (9), mock deadman (10), ring buffer (9), telemetry parsing (8), talkback (33+10), controller access (25), shared capture (5), resilient audio (4), offline map (2), GPS track (4), telemetry log (5), ICE config (5), WiFi signal (9), victim log (16), victim rotation/new-mission (8), question clear (1), voice message (13+1).

- **Mock hardware for development**: `MOCK_HARDWARE=1` mode with `MockArduino` that reimplements the firmware protocol rather than stubbing it. Full development without the physical robot.

---

## Nargis (Dr. Nargis Parvin)

| Course Code | Course Name                                          | Grade |
|-------------|------------------------------------------------------|-------|
| CSE 213     | Object Oriented Programming Language                 | A+    |
| CSE 214     | Object Oriented Programming Language Sessional       | A+    |
| CSE 301     | Integrated Design Project                            | A+    |
| CSE 317     | Software Engineering and Design Patterns             | A+    |
| CSE 318     | Software Engineering and Design Patterns Sessional   | A+    |

### Referee-Specific Content (Nargis)

- **Best batch coordinator**: Dr. Nargis Parvin was the batch coordinator for Chinmoy's batch — widely regarded as the best coordinator.
- **Knows Chinmoy from the very beginning**: She has known Chinmoy since he first got admitted to the university and attended his very first class. Their acquaintance spans the entire duration of his undergraduate studies.

**Rescue Robot Capstone Project — Nargis's Perspective (software engineering methodology & full-stack integration)**

Source: GitHub repo `baiust999/robort-code-from-pi` (241 commits, ~5,500 lines of code)

Nargis Parvin, having taught Software Engineering & Design Patterns and the Integrated Design Project, speaks to the **software engineering methodology, design pattern application, and full-stack integration**:

- **Professional-grade documentation**: Chinmoy produced a full methodology report (CAPSTONE_METHODOLOGY_FINAL.md), a detailed software architecture document (SOFTWARE_ARCHITECTURE.md — over 100 pages specifying every interface contract, failure mode, and design decision with rationale), an operator manual (OPERATOR_MANUAL.md), and a comprehensive test report (TEST_REPORT.md). Each written to a standard expected from a professional engineering team.

- **Modular decomposition with separation of concerns**: Four independent failure domains: Arduino firmware (real-time motor/sensor control), Pi control server P1 (command relay, telemetry, GPS), Pi media server P2 (WebRTC video/audio, two-way talk), React dashboard (operator interface). Each component communicates through explicitly defined protocol contracts.

- **Protocol contracts mirrored across 3 languages**: Wire protocol defined in `pi/common/protocol.py` and hand-mirrored in `arduino/protocol.h` (C) and `dashboard/src/lib/protocol.ts` (TypeScript). UART protocol: ASCII lines, single-character opcodes (F/R/L/G/S/H/P/T/?), telemetry as 8-field semicolon-separated CSV every 500 ms. WebSocket: 6 client message types, 8 server message types. WebRTC: POST-based SDP exchange (no trickle ICE).

- **Design patterns applied concretely from coursework**:
  - **Monitor pattern**: P3 process supervisor with health checks (every 10 s, 5 s timeout, 3 misses → SIGKILL) and automatic restart with cooldown. Per-child states: SPAWNING → MONITORING → COOLDOWN → STOPPED.
  - **Chain-of-validation pattern**: Command pipeline where Pi server validates (role check, direction lookup, speed/angle clamp, sequence number check) and Arduino firmware independently re-validates (4-stage: length → opcode → range → state gate) before actuation.
  - **Publisher-subscriber**: WebSocket telemetry broadcast at 200 ms cadence via `asyncio.gather` over all connected clients. `broadcast()` uses `return_exceptions=True` so one slow socket does not delay others.
  - **Observer pattern**: Controller slot with takeover — newest authorized claim takes control, previous holder demoted to observer. KeyGate with 5-wrong-key lockout for 5 minutes.

- **Full-stack React dashboard integration**:
  - React 19 + TypeScript + Vite 8 + Tailwind CSS 4
  - Real-time mapping: Leaflet + react-leaflet with offline Protomaps vector tiles via `pmtiles` and `protomaps-leaflet`
  - Live sensor telemetry with configurable alert thresholds (temperature amber ≥50°C/red ≥70°C, gas amber ≥450/red ≥600, range amber ≤30cm/red ≤20cm)
  - Two-way audio communication with victims through WebRTC (mono Opus at 32 kbps, 60 ms packets)
  - Tap-to-answer interface for victims who cannot speak (2–4 answers, max 40 chars each, 5-min timeout)
  - Browser-based AI person detection using MediaPipe Tasks Vision (EfficientDet-Lite0, score ≥0.4, ≤5 boxes, ≤5 fps, auto-off if inference >150 ms)
  - Session recording (video + both sides of conversation) to operator's device
  - Victim marking with GPS coordinates, servo angles, and notes (up to 280 chars)
  - Repeating voice-message system (up to 30 s recorded, ≤1 MB upload, in-memory only)
  - Wi-Fi signal monitoring with hysteresis-based alerts (amber ≤−70 dBm, red ≤−80 dBm, 3 dB hysteresis). "NO SIGNAL" if no telemetry for 1 s.
  - WebSocket reconnect with backoff (1 s to 30 s). Heartbeat every 500 ms from controller. StrictMode guard via `isCurrent()`.
  - All state in one `useControlSocket()` hook with no context providers (documented divergence from original plan).
  - Three-column layout at 22:52:26 fr.

- **Offline-first design**: Entire system runs over local Wi-Fi with no cloud dependencies. Offline maps via PMTiles file. Only external dependency is OSM tile service (non-critical). Required solving every networking and media problem locally.

- **Testing rigour**:
  - 187 automated pytest tests, all passing (grown incrementally from 116 → 121 → 130 → 146 → 156 → 172 → 173 → 187 across dated addenda)
  - Browser checks in headless Chromium on Pi against mock hardware: 34/34 tap-to-answer, 17/17 victim mark deletion, 13/13 question clear, 21/21 voice message, 24/24 WebRTC voice loop
  - Session recording checks with ffprobe/ffmpeg for tone and duration verification
  - Comprehensive test plan: hardware validation (H1–H15), dashboard integration (I1–I30), network performance (N1–N8), failure injection (F1–F10), field test (6-step simulated rescue scenario)
  - 13 tracked issues with severity ratings and fix status (most high/medium severity, most fixed)
  - `tsc --noEmit` and `oxlint` for dashboard type checking and linting
  - E18 person-detector evaluation with IoU@0.50 object-level scoring (102 harness tests in `tools/eval/tests/`)

- **Known limitations openly documented** (shows engineering maturity):
  - Manual protocol mirroring across 3 languages
  - Controller key sent unencrypted over HTTP/WS (no per-operator accounts)
  - Gas readings uncalibrated (raw ADC)
  - No redundant Pi (single point of supervision)
  - WebGL-dependent AI detection cannot run in headless Chromium on Pi
  - Performance figures mostly design estimates, not measured field data
