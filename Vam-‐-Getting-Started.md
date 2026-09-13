# VAM — Getting Started

**VSAD Arch Manager (VAM)** is a lightweight, professional system-management and utility platform for **Arch Linux and Arch-based distributions**.

VAM is being developed by **VSAD — Vortex Systems and Defenses**.

> **We Build the Future.**

---

## What is VAM?

VAM provides a unified interface for managing and operating system utilities through a native CLI and TUI.

Instead of maintaining many unrelated scripts and commands, VAM provides a structured platform where system utilities can be discovered, verified, configured, executed, and managed through a consistent interface.

VAM is designed around:

* **Lightweight engineering**
* **Security**
* **Reliability**
* **Modularity**
* **Offline-first operation where practical**
* **Professional CLI and TUI interfaces**
* **Controlled package execution**
* **Clear system boundaries**
* **Long-term maintainability**

VAM is **not** intended to replace `pacman`, the Arch package system, a desktop environment, or a window manager.

---

## The VAM Architecture

At its foundation, VAM follows a deliberately small architecture:

```text
                    VAM
                     │
              ┌──────┴──────┐
              │             │
             CLI           TUI
              │             │
              └──────┬──────┘
                     │
                 VAM CORE
                     │
          ┌──────────┼──────────┐
          │          │          │
       Engine     Config      System
          │                   Interface
          │
       Runtime
          │
       Packages
```

The project is developed incrementally.

Each major capability is introduced through a defined **Goal**, reviewed, tested, and integrated before the next major subsystem is built.

---

## Current Development Status

VAM is currently under active development.

The project is being built incrementally rather than attempting to implement the entire platform at once.

Current development includes:

* Rust application foundation
* CLI boundary
* Application/core boundary
* Configuration boundary
* Diagnostic boundary
* Error/result model
* Automated GitHub CI
* Formal architecture documentation
* Package-system specification
* Security model specification
* Repository specification
* TUI specification

Some documented systems are **specifications for future development**, not currently implemented functionality.

Always distinguish between the documented architecture and the currently implemented code.

---

## How VAM is Developed

VAM follows a strict engineering workflow:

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
  ↓
NEXT MODULE
```

Each development Goal should remain:

* narrowly scoped
* independently testable
* architecturally reviewable
* documented
* committed as a coherent unit

Large features are decomposed instead of being implemented as one uncontrolled change.

---

## Development Goals

VAM uses numbered Goals to organize development.

Example:

```text
goal/001-vam-foundation
goal/002-error-result-model
goal/003-...
```

A Goal defines:

* objective
* scope
* architecture requirements
* implementation requirements
* testing requirements
* security requirements
* documentation requirements
* Git requirements
* definition of done

The Goal specification is the contract for that development stage.

---

## Repository Structure

The repository is organized around the project architecture and engineering process.

```text
VAM/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── cli.rs
│   ├── error.rs
│   ├── config.rs
│   └── log.rs
│
├── Goals/
│   ├── GOAL-001.md
│   └── GOAL-002.md
│
├── .github/
│   └── workflows/
│
├── Architecture.md
├── Package.md
├── Security.md
├── CLI.md
├── TUI.md
├── Repository.md
├── Configuration.md
├── AGENTS.md
├── Cargo.toml
└── README.md
```

The exact structure will evolve as implementation progresses.

---

## Building VAM

VAM is written in **Rust**.

For development, clone the repository and enter the project directory:

```bash
git clone https://github.com/Vsad-Laboratories/VAM.git
cd VAM
```

Build the project:

```bash
cargo build
```

Run the test suite:

```bash
cargo test
```

Check formatting:

```bash
cargo fmt --all -- --check
```

Run Clippy:

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

Run VAM:

```bash
cargo run
```

Basic commands currently include:

```bash
cargo run -- help
cargo run -- version
```

---

## Continuous Integration

VAM uses GitHub Actions to independently verify the Rust project.

The CI pipeline checks:

* formatting
* compilation
* tests
* Clippy
* release compilation
* basic CLI execution

This means a development branch is expected to pass automated verification before integration into `main`.

---

## VAM Packages

One of VAM's future core capabilities is the **VAM Package** system.

VAM packages use the custom:

```text
.vampkg
```

format.

A `.vampkg` is a real VAM package container that can contain things such as:

* package metadata
* executable payloads
* shell scripts
* configuration schemas
* package files
* directories
* declared resources

The package system is designed around verification, controlled extraction, declared capabilities, dependencies, lifecycle management, and safe execution.

The VAM Package system is **not simply a renamed shell script**.

See the package architecture documentation for the complete specification.

---

## VAM Runtime

VAM packages are intended to execute through the **VAM Runtime** rather than being treated as arbitrary scripts.

Conceptually:

```text
VAM Runtime
│
├── Environment
├── Declared Paths
├── Declared Capabilities
├── Configuration
├── Dependency Context
└── Package Entrypoint
```

This provides VAM with a controlled execution context and creates a foundation for package security and lifecycle management.

---

## Security Philosophy

VAM treats security as an architectural concern rather than an afterthought.

Two major concepts are separated:

### Package Trust

Determines whether a package should be trusted.

Examples include:

* source authenticity
* signatures
* integrity verification
* repository trust
* version verification

### Runtime Safety

Determines what a package is allowed to do when executed.

Examples include:

* declared capabilities
* controlled privilege operations
* execution boundaries
* filesystem restrictions
* controlled runtime context

VAM does not claim that a package can be made mathematically or absolutely safe simply by placing it inside a package format.

Security decisions must be explicit and reviewable.

---

## Development Philosophy

VAM is intentionally being built slowly.

The project prioritizes:

1. **Correctness**
2. **Security**
3. **Reliability**
4. **Maintainability**
5. **Performance**
6. **Resource efficiency**
7. **Feature breadth**

A feature that is impressive but poorly engineered is not considered an improvement.

VAM should remain lightweight without becoming fragile.

---

## Contributing

VAM is being developed publicly.

Development is organized around documented architecture and Goals rather than uncontrolled changes.

Before contributing:

1. Read the project documentation.
2. Understand the relevant architecture.
3. Check existing Goals and issues.
4. Keep changes narrowly scoped.
5. Add tests where appropriate.
6. Run the required verification commands.
7. Do not introduce architecture that has not been approved.
8. Do not include secrets or unrelated files.

Community packages and future extensions will follow the repository's package and security requirements.

---

## Project Status

**Development status: Active**

VAM is not yet a finished production platform.

Documentation may describe planned architecture that has not yet been implemented.

For the most accurate understanding of the current implementation, inspect:

* the source code
* the active Goal specification
* Git history
* CI results

rather than assuming every documented future feature already exists.

---

## Documentation

Start with:

* **Architecture** — VAM's core architecture and module boundaries
* **Package** — `.vampkg` and package-system design
* **Security** — trust, capabilities, privilege, and security model
* **CLI** — command-line interface
* **TUI** — terminal user interface
* **Repository** — repository and distribution architecture
* **Configuration** — configuration system
* **Goals** — incremental development specifications

---

## VSAD

**VAM is a VSAD project.**

**VSAD — Vortex Systems and Defenses**

> **We Build the Future.**
