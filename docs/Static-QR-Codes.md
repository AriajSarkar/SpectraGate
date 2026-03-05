# Static QR Codes — Security Theater in a Rectangle

> **Category:** Legacy System Analysis  
> **Relevance:** QR-based attendance is widely promoted as a "contactless, modern" solution. Without identity binding and liveness verification, it is not a solution — it is a static password printed on a whiteboard.

---

## Overview

The QR code attendance system was born from a reasonable idea: project a unique code for each class, require students to scan it to mark attendance. It is contactless, fast, and feels high-tech. In practice, a QR code without accompanying identity verification is one of the weakest attendance mechanisms that exists — arguably weaker than a paper register, because it creates a false sense of security.

---

## What "Static" Means — and Why It Matters

A **static QR code** is a QR that contains a fixed payload — a URL, an attendance session ID, or a class code — that does not change. It may be displayed for the duration of a single class (60–90 minutes) or, in the worst deployments, printed and taped to a desk permanently.

**The problem is not the QR format. It is the lifecycle of the code.**

Any QR code that can be:
- Photographed,
- Shared,
- Replayed,
- Or scanned from a screen in a different location

...is not proof that the person who submitted the attendance was physically present. It is proof that someone, somewhere, had access to the image.

---

## The Problems

### 1. The "Photo and Forward" Attack — The Simplest Hack in Existence

This attack requires no technical knowledge. It requires only a messaging app.

**The attack sequence:**
1. Student A sits in the lecture hall. The QR code is projected on the screen.
2. Student A takes a screenshot of the QR code. This takes 1 second.
3. Student A sends the screenshot to Student B via WhatsApp, Telegram, or Instagram DM.
4. Student B is in their dorm, at a café, or at home. They open the image on their screen.
5. Student B opens the attendance app and scans the QR code from Student A's screenshot (or from their own screen displaying the forwarded image).
6. Student B is now marked present for a class they never attended.

This attack is **invisible to the teacher**, **undetectable by the system**, and **takes under 30 seconds** from start to finish. It requires no hacking, no tools, and no special knowledge.

**In group chats:**
When a class has 200 students, a single QR screenshot shared in a group chat allows dozens of absent students to mark themselves present simultaneously. The attack scales to the entire class with one message.

---

### 2. No Identity Binding — The QR Doesn't Know Who Is Scanning

A QR code is a piece of data. It has no concept of identity. It does not know if the person scanning it is enrolled in the course, is a student at the institution, or is a different person entirely.

**What a standard QR scan actually proves:**
- ✅ Someone scanned this code.
- ✅ That scan happened at some time.
- ❌ It does NOT prove who scanned it.
- ❌ It does NOT prove where the scan occurred.
- ❌ It does NOT prove which device performed the scan.

Without identity verification layered on top of the scan, a QR attendance system is just a more elaborate way to get an anonymous "I was here" token. It proves nothing about the individual.

**The fix requires identity binding** — associating the scan event to a specific, verified student identity. SpectraGate binds the QR scan to a Roll Number declaration, which is then immediately cross-referenced against a live selfie taken at the moment of scanning.

---

### 3. Persistence Attacks — The QR That Never Dies

Many institutions generate one QR per class session and display it for the full lecture (60–90 minutes). Some generate one per week or per day.

**What a persistent QR enables:**
- A student who attended Monday can forward the QR to a friend who missed Wednesday — if the system reuses codes.
- The screenshot taken during Week 2 can be forwarded to students who arrive late and the code is still valid for 20 more minutes.
- If the teacher forgets to close the attendance session, the code remains active after class ends — allowing students who never attended to scan hours later from anywhere.

**Even "session-scoped" QRs remain valid for the full session duration.** A 90-minute validity window is a 90-minute attack window.

---

### 4. No Liveness Detection — A Photo of a Screen Is Enough

Static QR systems do not verify that the scanning device is in the same physical location as the code being scanned. They do not verify that the scan is happening in real time. They do not verify that the person holding the phone is a live human.

**Beyond photo forwarding:**
- A student can display the forwarded QR screenshot on their laptop screen.
- Another student in the dorm can use the attendance app to scan across the room from the laptop screen.
- The system receives a valid scan from an unrecognized device in an unrecognized location and marks it as present.

**Advanced persistence:**
Once a QR code image is captured, it can be stored, archived, and reused — in theory — across multiple sessions if the system has poor session management. A student who attends the first class of the semester and captures every QR from then on could potentially build an archive of "attendance tokens" for later use.

---

### 5. The False Confidence Problem

Perhaps the most dangerous aspect of static QR systems is that they **look secure** to administrators.

- "We use QR codes now, so proxy attendance is solved."
- "Students scan individually on their phones — there's no way to cheat."
- These statements are made by people who never tested the system's actual resistance to the obvious attacks.

An institution running a static QR system is investing time and money into a system that provides the administrative experience of modern technology while offering the actual security of a paper register hidden behind an app icon.

**Security theater** is more dangerous than acknowledged insecurity, because it stops the search for better solutions.

---

## What a QR System Actually Needs to Be Secure

A QR code can be a valid component of a secure attendance system — SpectraGate uses QR codes. But the QR alone is never the security mechanism. It is the **location proof trigger** — the signal that says "a student is pointing their phone at this room's display right now."

For a QR to be meaningful, it must be combined with:

1. **A session-scoped unique hash** — generated per class, not reusable across sessions.
2. **Time-bound validity** — the hash expires when the session's grace period closes. No late submissions.
3. **Identity binding** — the student must declare who they are (Roll Number) at the moment of scan.
4. **Biometric verification** — a live selfie captured by the front camera confirms the declared identity is physically present.
5. **Server-side verdict** — all four signals are evaluated together on the server. No single signal grants attendance alone.

**SpectraGate implements all five.** A static QR system implements only the first, partially.

---

*Previous: [Online Apps ←](./Online-Apps.md) | Next: [The SpectraGate Solution →](./SpectraGate-Solution.md)*
