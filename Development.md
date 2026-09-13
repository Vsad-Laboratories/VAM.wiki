VAM follows a controlled, goal-based development process.

## Development Cycle

```text
SPEC
 ↓
DESIGN
 ↓
QUESTIONS
 ↓
IMPLEMENT
 ↓
COMPILE
 ↓
TEST
 ↓
REVIEW
 ↓
CLEANUP
 ↓
COMMIT
```

## Rules

* One major goal at a time.
* Keep modules focused.
* Do not invent unresolved architecture.
* Avoid unnecessary dependencies.
* Test continuously.
* Review the complete diff.
* Keep commits logically scoped.
* Do not mix unrelated changes.

## Branches

Development uses goal branches:

```text
main
└── goal/<number>-<short-name>
```

Example:

```text
goal/002-error-result-model
```

`main` is the integration branch.

See `AGENTS.md` in the repository for the complete engineering discipline.
