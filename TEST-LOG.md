# TODO 12 · Test Log and Reflection

Name: ____________________  Section: ________  Date: ____________

Device or emulator used (name and API level): Android Emulator (API 36)
Does it have a map app? (yes / no / tested both): no

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it: All passed!

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Showed title, Seats: 40, and venue correctly | Pass |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Showed Seats: 0 | Pass |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Showed "Enter an event title" error | Pass |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Showed "Enter a whole number of 0 or more" error | Pass |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Showed error on seat input | Pass |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Showed fallbacks and disabled the map button | Pass |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | Showed Toast "No map app available." | Pass |

Screenshots attached (file names): None

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> 1. We use an explicit intent for Event Details because it's an activity inside our own app and we know the exact class name (`EventDetailsActivity.class`).
> 2. Opening the venue uses an implicit intent because we want Android to find any available map app on the device to handle the location URI.
> 3. We use `-1` as the default value in `getIntExtra()`. If the seats extra is `0`, it means zero seats were entered, but if it returns `-1`, it means the seat data was missing.
