# BeeTrack

BeeTrack is an employee monitoring, time-tracking and productivity-analytics
platform. The project is in its planning / scaffolding phase — code modules
will be added as each feature is implemented.

## Project Documentation

- **[Docs/BeeTrack_Features.md](./Docs/BeeTrack_Features.md)** — Full catalogue
  of BeeTrack feature modules (time tracking, attendance, productivity,
  screen monitoring, location tracking, integrations, etc.). The catalogue
  was derived from a survey of
  [maxeltracker.com/features](https://www.maxeltracker.com/features) and its
  sub-pages.

## Repository Layout

```
BeeTrack/
├── CLAUDE.md                  # This file — entry point for Claude / contributors
└── Docs/
    └── BeeTrack_Features.md   # Feature modules catalogue
```

## Notes for Claude / Contributors

- When asked about **what BeeTrack does** or **which feature modules exist**,
  consult `Docs/BeeTrack_Features.md` first — it is the single source of truth
  for the planned feature scope.
- When new modules are added, update `Docs/BeeTrack_Features.md` accordingly
  and keep the Table of Contents in sync.
- Source references in the features doc point to the public MaxelTracker
  pages used for inspiration; treat them as scope references, not as code
  to copy.
