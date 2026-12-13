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

Mamun Ahmed speaks to the systems architecture and low-level engineering:

- Built a teleoperated rescue robot (~5,500 lines across embedded C, Python, TypeScript) with a four-tier architecture: Arduino UNO firmware, Raspberry Pi 4 (three supervised processes), local Wi-Fi, and a React operator dashboard.
- Wrote non-blocking cooperative firmware on the ATmega328P (2 KB SRAM) with a hardware dead-man timer that guaranteed motor shutdown within 2 seconds of communication loss — safety enforced at the lowest tier, independent of all software above.
- Implemented dual command validation: the Pi server validated every command before forwarding, and the Arduino independently re-validated before actuating — no single point of failure could move the motors unsafely.
- Built a process supervisor that monitored and auto-restarted child services, with health checks and crash recovery.
- Wrote 187 automated tests (all passing) and produced production-grade deployment automation.
- Demonstrated the kind of layered, safety-first systems thinking that his OS and architecture coursework laid the groundwork for.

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

Nargis Parvin speaks to the software engineering process and design discipline:

- For his capstone Integrated Design Project, Chinmoy built a teleoperated rescue robot (~5,500 lines across C, Python, TypeScript) — what stood out was the disciplined SE process, not just the ambition.
- Produced professional-grade documentation: a methodology report, a 100+ page software architecture document (every interface contract and design decision with rationale), an operator manual, and a comprehensive test report.
- Decomposed the system into four independent failure domains communicating through explicitly defined protocol contracts mirrored across three languages — textbook separation of concerns applied to a real system.
- Applied design patterns from coursework concretely: monitor pattern for process supervision, chain-of-validation for dual command checking, publisher-subscriber for telemetry broadcast.
- Built a full-stack React dashboard with real-time mapping, WebRTC two-way audio, browser-based AI person detection, victim marking, and offline operation — each feature integrated end-to-end from hardware to UI.
- Wrote 187 automated tests (all passing), documented 13 tracked issues with severity ratings, and planned hardware, integration, network, and failure-injection test scenarios.
- The entire system ran offline over local Wi-Fi with no cloud dependencies — he solved every problem locally rather than relying on third-party services.
