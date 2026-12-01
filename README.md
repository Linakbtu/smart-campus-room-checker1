# Smart Campus Room Availability Checker

Checks whether a campus room can be booked for a time slot. Fictional data only.

## Setup
```
npm ci
npm run dev
```

## Checks
```
npm test          # Vitest unit tests
npm run typecheck
npm run lint
npm run build
```

## Rules (AC1–AC6)
AC1 start in the future · AC2 duration > 0 and ≤ 120 min · AC3 overlap = unavailable ·
AC4 blocked room = unavailable · AC5 clear result, bookings unchanged · AC6 invalid input gives understandable feedback.

## Workflow
Issue → branch (`fix/...`) → commit `(#issue)` → pull request → review → CI green → merge. No direct pushes to `main`.
