# Handover

Where the work on `<project>` stands, for the next session. Describes a
moment; where it contradicts the code, the code is right. At most 300 lines:
`/push` rewrites it and never appends.

Elsewhere: lasting rules and traps in `CLAUDE.md`, the history in
`CHANGELOG.md`, the user's lasting decisions in `docs/DECISIONS.md` - read
that one only when a task touches it (`grep -n <topic> docs/DECISIONS.md` or
one section), not at session start.

## State

- Version: `<version>`, `<date>`
- Not deployed yet: <versions after the deployed one, each with its prod
  steps (migrations, collectstatic, recomputation) - or "none">
- What the app does today: <two or three sentences>

## Open

- <open points, known bugs, sensible next steps>

## Dev instance

- <unapplied migrations, seeded test data, settings that matter>
