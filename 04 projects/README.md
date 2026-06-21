# 04 projects

Bounded work. Has a start and an end.

One file per project. Use frontmatter to track status, start date, target date, and the people and resources involved.

When a project ships or gets dropped, move the file to `07 archive/`.

## Example frontmatter

```yaml
---
name: Launch the workspace freebie
status: active
started: 2026-06-20
target: 2026-06-25
people: [[06 resources/people/co-founder]]
tags: [website, freebie]
---
```

## Status values

- `idea` — captured but not started
- `active` — current work
- `paused` — on hold
- `done` — shipped, ready to archive
- `dropped` — abandoned, ready to archive
