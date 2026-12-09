# TODO 12 · Test Log and Reflection

Name: Reil John Estrada  Section: COM242  Date: 12/9/2026

Device or emulator used (name and API level): PIXEL 7 ANDROID 17.0
Does it have a map app? (yes / no / tested both): YES

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |  Details: Campus Tech Expo · Seats: 40 · National University Manila  | PASS |     
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Seats: 0 | PASS |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | ERROR | PASS |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | ERROR | PASS |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | ERROR | PASS |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled |  UNAVAILABLE AND DISABLED | PASS |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | OPEN MAPS  | PASS |

Screenshots attached (file names): 

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?

Opening Event Details uses an explicit Intent because I already know exactly which screen I want, 
my own EventDetailsActivity, so I name that class directly and Android opens it without choosing between apps.

2. Why does opening the venue use an **implicit** Intent?

Opening the venue uses an implicit Intent because my app doesn't know which map app the user has installed,
so I only describe the action (ACTION_VIEW with a geo: URI) and let Android find an app that can handle it, 
and I use a try/catch to show "No map app available." if none exists.

3. How does the receiver tell **0 seats** apart from **missing** seat data?

The receiver reads the seats with getIntExtra(IntentKeys.SEATS, -1), so a real 0 comes back as 0 and shows "Seats: 0", 
while a missing extra comes back as the default -1 and shows "Seats unavailable".


