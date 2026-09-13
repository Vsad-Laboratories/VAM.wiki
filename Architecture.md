VAM is built as a modular native application.

## Core Structure

```text
                VAM
                 │
          ┌──────┴──────┐
          │             │
         CLI           TUI
          │             │
          └──────┬──────┘
                 │
              VAM Core
                 │
       ┌─────────┼─────────┐
       │         │         │
    Engine     Config    System
       │
    Runtime
       │
    Packages
```

## Design Principles

VAM prioritizes:

1. Correctness
2. Security
3. Reliability
4. Maintainability
5. Performance
6. Resource efficiency

## Module Discipline

Each subsystem should have:

* a defined responsibility
* clear ownership
* controlled dependencies
* testable boundaries
* documented interfaces

VAM avoids unnecessary abstraction and speculative architecture.

For the detailed engineering specification, see `Architecture.md` in the repository.
