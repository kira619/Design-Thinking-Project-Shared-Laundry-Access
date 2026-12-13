# Shared Laundry Access – Heads-up prototype v1

Clickable prototype for the course *Design Thinking: From Opportunity to App* (INB-M, FH Südwestfalen, winter term 2026/27).

**Live demo:** https://kira619.github.io/Design-Thinking-Project-Shared-Laundry-Access/

## What it shows
The core flow of **Heads-up**, a reminder app for shared dormitory laundry rooms:

1. Scan a washer and start a load (two reminders: 5 min before and at the estimated end)
2. Countdown to the estimated end
3. Reminder before the cycle ends
4. "I've emptied it" – the washer shows as free for the next resident

Residents waiting for a washer can nudge the owner of a **registered** load anonymously, or **report** a washer without a registered load (visible to everyone; the owner cannot be notified).

## What is faked
- QR scan is a button; the clock runs 60× faster (+5 min, pause, reset)
- The REST API is a mock inside the page (no server); each viewer has their own data and a reload resets it
- End time = start + programme time (an estimate – no machine sensors)
- Reminders are in-app alerts from a client-side timer (no push)
- Other residents are simulated; all data is invented

## API (mock)
| # | Endpoint | Method | Purpose |
|---|---|---|---|
| ① | /machines | GET | room status |
| ② | /machines/{id} | GET | washer + programmes |
| ③ | /loads | POST | register my load (409 if the washer already has one) |
| ④ | /loads/{id} | GET | countdown, nudge count (polled) |
| ⑤ | /loads/{id} | PUT | mark collected (409 before the estimated end) |
| ⑥ | /loads/{id} | DELETE | cancel |
| ⑦ | /machines/{id}/reports | POST | report an unregistered washer |
| ⑧ | /loads/{id}/nudges | POST | someone is waiting (registered loads only; 429 within 10 min) |

Single self-contained `index.html` – no build step.
