# The SpectraGate Solution — Zero-Trust, Offline-First, Identity-Verified Attendance

> **Category:** System Design — Core Solution  
> **Philosophy:** *"We verify the Human, not the Device. The Phone is just a camera and a radio; the Server is the Judge."*

---

## Overview

SpectraGate is a 4-component attendance protocol that solves every attack vector documented in the previous problem analyses. It does not patch the old systems — it replaces the underlying architecture. Each component in the system exists to close a specific, proven vulnerability.

---

## System Components

### Component 1: The QR Board — Session-Scoped Identity Anchor

The QR Board is a display (projector, smart TV, monitor) in the classroom showing a QR code for the current class session.

**How it works:**

When an attendance session is configured — either by the system scheduler (for recurring timetabled classes) or manually by the teacher (for ad-hoc sessions) — the backend generates a **session QR payload** and pushes it to the QR Board display.

The QR payload is a signed, hashed token containing:

```json
{
  "class_id": "CS101",
  "room_id": "LH-A",
  "session_date": "2026-03-06",
  "session_start": "09:00:00",
  "grace_period_end": "09:30:00",
  "session_token": "a7f3...c291"
}
```

**This is not a time-bomb QR.** The QR does not change every few seconds. It is stable for the duration of the grace period. A student who walks in at 09:05 and scans sees the same QR as a student who scans at 09:25. The QR board is a fact display, not a ticking clock.

**What makes it secure is not refresh rate — it is session scope:**
- A new, unique `session_token` is generated for every class session.
- The token is cryptographically signed. It cannot be forged or guessed.
- Once the grace period closes, the session expires server-side. The QR is now dead — scanning it returns a rejection, regardless of what it contains.
- There is no "old session" a student could use. The screenshot from Monday's CS101 is worthless for Wednesday's CS101 because the `session_token` is different and the server knows it.

**The QR changes** when the class changes. Not every 5 seconds — **every session.** This is the right boundary.

---

### Component 2: The Student Smartphone — A Camera and a Radio, Nothing More

The student's phone runs the SpectraGate app. The app has one job: **collect the required signals and transmit them to the Class Hub.** It does not make attendance decisions. It does not validate identity. It does not judge anything. It collects and sends.

**The student workflow:**

**Step 1 — Scan the Session QR**
The student opens the app and points the camera at the QR Board. The app reads the session token. This confirms the student is physically pointing a camera at the specific classroom display.

**Step 2 — Declare Identity**
The student enters their Roll Number. This tells the server which stored photo to retrieve for comparison. The app does not look up the photo — the claim is just a number entered by the student. Verification happens on the server.

**Step 3 — Biometric Capture (Liveness Proof)**
The app activates the **front camera** and prompts the student to prepare for a selfie. The app uses the device's native biometric framework — the same sensor stack that powers Face ID on iPhone and 3D face unlock on flagship Android devices.

> This is not a standard photo. The sensor captures depth data, detects micro-movements, and confirms the subject is a live, three-dimensional face. A printed photo, a video on another screen, or a mask cannot pass this check on a modern device.

No gallery uploads are accepted. The image is captured live, in-session, at the moment of submission.

**Step 4 — Bluetooth Transmission to Class Hub**
The packaged payload — `{ session_token, roll_number, selfie_frame }` — is transmitted via **Bluetooth to the Class Hub** in the room.

> **The internet is not required from the student's side.** No cellular signal. No Wi-Fi connection. The app fires the packet regardless of connectivity. This is the core of the offline-first design.

**Optional accelerator:** If the classroom has Wi-Fi or the student has a mobile data connection, the app can optionally transmit directly to the server for faster processing. But this is never required. The Bluetooth path is always available and always sufficient.

> **"What if the server is down?"** — The Class Hub handles this. The Hub has built-in local storage and holds all incoming attendance packets in a queue. When the server comes back online — whether that is in 2 minutes or 2 hours — the Hub automatically flushes the buffer and syncs every queued submission. The student's app receives the verdict as soon as the sync completes. No data is lost, no resubmission is required, and the student does not need to do anything.

**No phone? No problem:**
If a student does not own a smartphone or their device is unavailable, they may use a classmate's device. The identity claim (Roll Number + Selfie) is what ties the attendance entry to a specific student — not the device. Since the session QR is stable across the grace period, the device used to scan is irrelevant. The server verifies the face, not the hardware. Device-sharing is an explicit, designed-in feature, not a loophole.

> **"But isn't that just proxy attendance?"** — No. Here's why: borrowing a device to submit attendance still requires the absent student's face to pass the AI comparison. A classmate's face will not match the absent student's stored photo. The face verification happens on the *server*, not the device. Additionally, the app captures the device's GPS coordinates at the moment of submission — the server cross-references that the coordinates fall within the campus boundary. So even if a student borrowed a phone and handed it to someone else outside the building, the location check would reject it. You need the right face *and* you need to be physically on campus. A device is just a camera.

---

### Component 3: The Class Hub — The Offline Relay

The Class Hub is a low-cost device (a Raspberry Pi, a classroom laptop, or any Bluetooth-enabled device with network access) positioned in the classroom.

**Its role is simple:**
- Receive Bluetooth payloads from student devices.
- Buffer them locally if the server is temporarily unreachable.
- Forward them to the SpectraGate cloud backend.

The Class Hub acts as the **connectivity bridge**. Students don't need internet. The Hub does. And the Hub is a single, stable device in a controlled location — network reliability is much easier to guarantee for one device than for 200 simultaneously.

**What if the QR Board is not working?**
The QR Board is a display device — a projector, TV, or dedicated screen — and hardware can fail. When it does, the session does not collapse. Any teacher or staff member with admin panel access can open the session management panel on any authorized device (their own laptop, a department tablet, or a spare classroom screen) and activate or continue a session for that specific room. The admin panel is a web interface, not tied to any single piece of hardware. The QR can be displayed on any screen in the room, or the teacher can share it directly on the institution's internal portal for students to access momentarily. Operational continuity is not dependent on any single physical board.

---

### Component 4: The Server — The Judge

This is where all decisions are made. The server receives the payload from the Class Hub and performs a sequential verification chain:

#### Verification Step A — Session Validity
- Is `session_token` a known, active session?
- Is the current timestamp within the grace period window?
- **Fail condition:** Session expired, unknown token, or token already used for this Roll Number (prevents double-submission).

#### Verification Step B — Identity Claim Resolution
- Retrieve the stored ID photo associated with `roll_number`.
- This is a database lookup by primary key — it is fast and deterministic.
- **Fail condition:** Roll Number does not exist in the enrolled roster for this class.

#### Verification Step C — 1:1 Face Comparison
- Compare the submitted `selfie_frame` against the retrieved ID photo.
- This is a **1:1 match**, not a 1:N search. The system is not scanning the selfie against 10,000 photos. It is comparing exactly two images.
  - **1:N search** (used in surveillance): slow, error-prone, high false-positive rate.
  - **1:1 verification** (used in SpectraGate): fast, accurate, purpose-specific.
- The server's AI model is trained for this exact task. Accuracy target: **99.9%** true-match rate.
- **Fail condition:** Face does not match the stored photo beyond the confidence threshold.

#### Verdict
- ✅ **All three checks pass** → Attendance recorded as **Present** or **Late** based on timestamp.
- ❌ **Any check fails** → Attendance recorded as **Rejected** with the specific failure reason logged. The teacher is optionally notified.

The verdict is returned to the student's app once connectivity is restored (if they were offline during submission). The student sees the result without any manual action required.

---

## The Grace Period Logic

The server enforces strict time-window rules, configured per institution:

| Submission Time | Status |
|---|---|
| Within first 10 minutes of session start | ✅ **Present** |
| 10–30 minutes after session start | ⚠️ **Late** |
| After 30 minutes | ❌ **Rejected — Absent** |

Even if the face matches perfectly, a submission 45 minutes into a 30-minute grace window is rejected. Time-fencing is non-negotiable and entirely server-enforced. No override is possible from the student side.

---

## Why This Architecture Cannot Be Gamed

| Attack Vector | How SpectraGate Blocks It |
|---|---|
| Photo/screenshot of QR forwarded to a friend | Session token is tied to biometric proof. Scanning QR alone is not attendance — face match is required. |
| GPS spoofing | No GPS dependency. Physical proximity is proven by QR scan (must physically see the board) + Bluetooth range (must be in the room). |
| App modification / API scripting | The app sends raw data only. Forging a valid `selfie_frame` that passes AI face match against a specific student's stored photo is not feasible. |
| Buddy scanning (someone else scans for you) | Face must match the Roll Number claimed. A different face = rejection. |
| Replay attack (reuse old selfie) | Liveness detection at capture time. Session tokens are single-use. |
| Dead zone / no internet | Bluetooth-first. Internet not required for submission. |
| Late submission after class | Server-enforced time fence. No grace period extension possible from the client. |

---

## Session-Based Granularity

Attendance in SpectraGate is not daily — it is **per class session**.

- Morning Physics and afternoon Math are independent sessions with independent QR tokens.
- Scanning once does not grant attendance for multiple classes.
- A student who is present for Physics but skips Math is accurately recorded for both.

This reflects academic reality: attendance percentages matter per subject, not per calendar day. A student who is 100% present in CS101 but 60% present in Physics needs Physics-specific intervention — not a shared daily average.

---

## What SpectraGate Does Not Do

- **Does not store biometric templates.** The selfie is used for a single comparison event server-side. The stored reference is a standard student ID photograph — not a facial geometry encoding or biometric hash.
- **Does not track location continuously.** There is no background monitoring. The phone is not a tracking device.
- **Does not require proprietary hardware.** Any Bluetooth-enabled device can act as a Hub. Any modern smartphone runs the app.
- **Does not require internet at the student level.** Connection is needed at the Hub level only.

---

## Analytics Output

Once attendance data is on the server, it becomes structured and queryable.

**Student view:**
- Live attendance percentage per subject.
- History of all sessions: present, late, absent, rejected.
- Threshold alerts: "You are at 72% in CS101. Minimum required: 75%."

**Teacher/Admin view:**
- Real-time session feed: see verifications coming through as students submit.
- Proxy detection log: all face-mismatch events are flagged with the submitted photo for review.
- Export: semester-end Excel/CSV with per-student, per-subject attendance percentages.

---

## Business Model — How SpectraGate Generates Revenue

SpectraGate is sold to institutions as a **bundled infrastructure package** with a recurring monthly subscription. There are no surprise costs — institutions know exactly what they are getting and what they are paying.

**The Bundle:**

| Component | What It Is |
|---|---|
| **QR Boards** | Physical display units (or software license for existing screens) sold per classroom. One-time hardware cost or lease option. |
| **Student & Admin Apps** | The SpectraGate mobile app (iOS + Android) and the web-based admin panel. Included in the subscription. |
| **Server Quota** | Cloud processing capacity sized to the institution's student count — e.g., up to 500 students, 1,000 students, 5,000 students. The quota covers all face verification compute, data storage, and analytics. |

**Pricing Structure:**

Institutions choose a tier based on their student enrollment:

- **Starter** — up to 500 students, suitable for small colleges and private schools.
- **Standard** — up to 2,000 students, suitable for mid-size universities and multi-branch school groups.
- **Enterprise** — 2,000+ students, custom pricing, dedicated support, and optional on-premise server deployment.

Each tier is a **monthly subscription** that covers the server quota + app access + software updates + support. The QR Boards are either purchased outright (one-time) or included as a leased hardware component in higher tiers.

**Why this model works for institutions:**
- No large upfront IT infrastructure investment.
- Predictable monthly cost that scales with enrollment.
- Hardware, software, and server are from one vendor — one support contact, one invoice.
- Institutions that already have screens (projectors, smart TVs) can skip the hardware purchase and just run the board software on existing displays.

---

*Previous: [Static QR Codes ←](./Static-QR-Codes.md)*
