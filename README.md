# cost·per·time

> **A precision timer that answers the real question: what did this actually cost?**

```
⏱ stopwatch   ⏳ countdown   💸 real-time cost tracking   🔗 shareable links
```

---

## What is it?

**cost·per·time** is a single-file, zero-dependency web app that runs a stopwatch or countdown timer — and simultaneously tracks how much money is being spent in real time, priced by the minute, hour, or day.

No accounts. No servers. No install. Open the file, set your rate, hit start.

---

## Real-World Examples

### 🏢 Meeting cost tracker

Your company pays the CFO $180/hr, two engineers at $120/hr each, and a PM at $90/hr. That's **$510/hr** combined. Set the rate, start the timer when the meeting begins. By the time it hits 42 minutes you'll see **$357** ticking up on screen — and suddenly everyone wants to wrap up.

### 🔧 Freelancer billing clock

You charge clients $95/min for on-call support. Open cost·per·time on your second monitor, enter your rate, note the ticket number. When the call ends, the exact billable amount is already calculated. No mental math, no disputes.

---

## Why cost·per·time is different

Most timers count time. This one counts **money**.

| Feature                   | Typical countdown timer | cost·per·time |
| ------------------------- | ----------------------- | ------------- |
| Counts time               | ✅                      | ✅            |
| Real-time cost display    | ❌                      | ✅            |
| Shareable live link       | ❌                      | ✅            |
| Tamper-evident sharing    | ❌                      | ✅            |
| Countdown + stopwatch     | Sometimes               | ✅            |
| Zero install / serverless | Sometimes               | ✅            |
| Works fully offline       | Rarely                  | ✅            |
| State encoded in URL      | ❌                      | ✅            |

The shareable link is the killer feature: **the entire timer state — mode, rate, start time, duration, label — is encoded directly in the URL**. No backend, no database. Anyone with the link opens a perfectly synchronized live timer in their browser.

---

## The Algorithm — How State Lives in a URL

This is the most unusual part of cost·per·time. There is no server, no WebSocket, no shared database. Yet two people on opposite sides of the world can open the same link and see the same timer counting in sync. Here's exactly how it works.

### 1. Absolute time anchoring

Instead of storing "how much time is left," the app stores **a fixed UTC Unix timestamp** representing the moment the timer ends (countdown) or began (stopwatch).

```
Countdown  →  ts = Math.floor((Date.now() + remainingMs) / 1000)
Stopwatch  →  ts = Math.floor((Date.now() - elapsedMs)  / 1000)
```

When anyone opens the link, their device computes:

```
remaining = ts * 1000 − Date.now()   // countdown
elapsed   = Date.now() − ts * 1000   // stopwatch
```

Because every device has its own clock synchronized to real wall time, the timer is automatically in sync — no server coordination required.

### 2. Token structure

All state is packed into a single URL parameter `?d=` using a compact custom token format:

```
<mainSeg>[.<durSeg>][-<noteSeg>]<globalCk>

mainSeg  →  Base62(numStr) + innerChecksum
numStr   →  [mode:1][ts:10][unit:1][priceCents:N]
durSeg   →  Base62(totalDurationSeconds)   // countdown only
noteSeg  →  Base62(UTF-8 bytes of label)   // if label set
globalCk →  single Base62 character checksum over entire body
```

Example decoded numStr:

```
2  0001742308  2  1800
│  │           │  └─ price = $18.00 (stored as integer cents)
│  │           └──── unit index: 2 = per hour
│  └────────────── Unix timestamp (10 digits, fits until year 2286)
└────────────────── mode: 2 = countdown, 1 = stopwatch
```

### 3. Base62 encoding

All numeric values are encoded in Base62 (digits + lowercase + uppercase = 62 chars), keeping URLs short, URL-safe, and human-copyable without percent-encoding.

```
Alphabet: 0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ

Encode: repeatedly divide by 62, map remainders to alphabet chars
Decode: treat each char as a digit in base 62, sum positionally
```

The price is stored as **integer cents** (e.g. `$12.50` → `1250`) to eliminate all floating-point representation issues before encoding.

The note/label is encoded by treating its UTF-8 byte sequence as a big-endian integer, then Base62-encoding that integer. Full Unicode is supported.

### 4. Two-layer tamper detection

A single-character Base62 checksum is derived by summing all character codes of the payload string, modulo 62, then indexing into the alphabet:

```js
const ckOf = (s) =>
  B62[s.split("").reduce((a, c) => a + c.charCodeAt(0), 0) % 62];
```

Two checksums are applied:

| Layer                   | Covers                  | Purpose                                |
| ----------------------- | ----------------------- | -------------------------------------- |
| **Inner** (`innerCk`)   | The raw `numStr` digits | Catches numeric-field corruption       |
| **Global** (`globalCk`) | Entire token body       | Catches any edit anywhere in the token |

If anyone modifies the URL parameter — even one character — the global checksum fails, and the app shows an "Invalid link" screen instead of silently running a corrupted timer. No cryptographic key is needed; the goal is integrity detection, not authentication.

### 5. Rendering loop

The visible timer runs via `requestAnimationFrame` for smooth 60fps updates with no `setInterval` drift:

```
tick(now):
  if stopwatch → display = elapsed + (now − startTs)
  if countdown → display = max(0, elapsed − (now − startTs))

  costMs = display (stopwatch)  OR  cdTotal − display (countdown)
  cost   = (costMs / unitMs) × pricePerUnit

  schedule next tick
```

`performance.now()` (not `Date.now()`) is used inside the RAF loop for monotonic, drift-free sub-millisecond timing. `Date.now()` is only used once — when computing the anchor timestamp at link-generation time.

---

## Quickstart

```bash
# No install required — just open the file
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8080
# visit http://localhost:8080
```

To share a live timer:

1. Set your mode, rate, and optional label
2. Click **Share link** — the URL is copied to clipboard
3. Paste anywhere — the recipient opens a synchronized live timer

---

## File structure

```
index.html   ← the entire app (HTML + CSS + JS, ~600 lines, zero dependencies)
README.md    ← you are here
```

---

## Browser support

Any modern browser with `BigInt`, `requestAnimationFrame`, `TextEncoder`, and `Clipboard API` support. Chrome 67+, Firefox 68+, Safari 14+, Edge 79+.

---

## License

MIT © 2026 [LittleFox](https://github.com/foxbinner) — see [LICENSE](LICENSE) for details.

---

_Built for people whose time has a price tag._
