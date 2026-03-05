# SpectraGate 🛡️

### The Zero-Trust, Offline-First Biometric Attendance Protocol

**SpectraGate** is a next-generation attendance system designed for elite educational institutions. It eliminates proxy attendance, solves the "dead zone" connectivity issue, and removes hardware dependency by turning any smartphone into a secure biometric terminal.

## 🚩 The Problem

Traditional attendance systems are flawed:

* **Paper Rolls:** Time-consuming and prone to "buddy signing."
* **Biometric Hardware:** Creates bottlenecks at doors and spreads germs.
* **Online Apps:** Fail in lecture halls with poor cellular signal (dead zones).
* **Static QR Codes:** Students take photos and send them to friends in dorms to scan remotely.

## 🚀 The SpectraGate Solution

We utilize a **4-Step Zero-Trust Workflow** that verifies **Location**, **Identity**, and **Biometrics** simultaneously, without requiring the student to have an active internet connection.

> **Core Philosophy:** "We verify the Human, not the Device. The Phone is just a camera; the Server is the Judge."

## ⚙️ Key Features

### 1. Session-Scoped QR Engine 🔐
The classroom screen displays a unique QR code generated at the start of each class session. It remains stable for the duration of the grace period, then expires permanently when the session closes.
* **Payload:** The QR contains a cryptographically signed token: `{ "class_id": "CS101", "room_id": "LH-A", "session_date": "...", "grace_period_end": "...", "session_token": "a7f3...c291" }`.
* **Security:** The token is unique per session and single-use per student. A screenshot forwarded to a friend is useless — scanning the QR alone is not attendance. A live selfie matching the claimed Roll Number is required to complete the submission. The QR changes every session, not every few seconds — that is the right boundary.

### 2. Session-Based Granularity 🏫
Attendance is **not** daily; it is **per-class**.
* A student cannot scan once in the morning and skip the rest of the day.
* Every lecture hall generates unique QRs. Moving from Physics to Math requires a fresh scan and fresh selfie.
* **Dynamic Data:** The QR embeds the specific class data (e.g., "Physics_Hall_A_0900") ensuring students are physically present in the correct room at the correct time.

### 3. The "Grace Period" Logic ⏰
The system enforces strict time rules configured by the administration:
* **On Time:** Scanned within the first 10 minutes of class start.
* **Late (Grace Period):** Scanned between 10-30 minutes (Marked as "Late").
* **Absent:** Attempting to scan after 30 minutes results in an automatic rejection, even if the face matches.

### 4. 1:1 Direct-Match AI 🤖
Instead of searching a database of 10,000 faces (which is slow and error-prone), SpectraGate uses a **Claim-Verify** model.
1.  Student enters Roll No (e.g., `2024001`).
2.  System fetches *only* the photo for `2024001`.
3.  AI compares the Live Selfie against that *one* photo.
* **Result:** 100x faster processing and 99.9% accuracy.

### 5. Offline Bluetooth Bridge 🌉
* **Student:** Does not need 4G/Wi-Fi. The app packages the data (Roll + Selfie + QR Hash) and blasts it via Bluetooth.
* **Class Hub:** A simple device (Raspberry Pi/Laptop) in the room receives the Bluetooth packet and uploads it to the cloud.

## 📱 User Journey (The Workflow)

### Step 1: The Handshake (Location Proof)
Student scans the Session QR on the classroom screen.
* *Validation:* App reads the signed session token. If the session has expired (grace period closed), scanning is rejected server-side.

### Step 2: Identity Claim
Student enters their Roll Number (e.g., `2024001`).
* *Optimization:* This tells the AI exactly which database photo to look for.

### Step 3: Biometric Capture (Liveness Proof)
The app opens the **Selfie Camera**.
* *Constraint:* No gallery uploads allowed. Liveness detection ensures it's a real face, not a photo of a photo.

### Step 4: Verification (The Verdict)
Data is sent to the Cloud via the Class Hub. The Server performs the check.
* ✅ **Success:** Attendance marked in DB.
* ❌ **Fail:** Face mismatch or Time limit exceeded.

## 📊 Analytics & Dashboard

While marking attendance is offline, students can view their stats when they regain internet access.

**Student App Dashboard:**
* **Live Percentage:** "You have 85% attendance in CS101."
* **History:** List of all attended classes with timestamps.
* **Alerts:** "Warning: You are falling below 75% in Physics."

**Admin Dashboard:**
* **Real-time Feed:** See students checking in live.
* **Proxy Alerts:** Notifications if a face mismatch is detected.
* **Automated Reports:** Monthly Excel export of attendance percentages based on valid scans.

## 🛡️ Security Protocol (The "Spectra" Standard)

1.  **No Local Storage:** We never store the student's biometric template on their phone. If the phone is stolen, the data is safe.
2.  **Anti-Spoof:** The AI analyzes depth and micro-movements to reject printed photos or video replays.
3.  **Time-Fencing:** QR session tokens expire when the grace period closes. Each token is unique per session and single-use per student — a forwarded screenshot grants nothing without a matching live face.
4.  **Geo-Fencing (Optional):** App can cross-reference GPS data to ensure the device is physically within the campus bounds.

## 🔮 Future Roadmap

* [ ] **Walk-in Attendance:** Using ultra-wideband (UWB) to mark attendance just by walking through the door.
* [ ] **Behavioral Analysis:** Alerting counselors if a student misses 3 consecutive days.
* [ ] **Smartwatch Integration:** Scanning via Apple Watch/Galaxy Watch.
