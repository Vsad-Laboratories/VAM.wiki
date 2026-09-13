# TUI Guide

> **Status: Planned / Early Development**

The VAM TUI is the primary interactive interface for users who prefer keyboard-driven system management.

## Navigation

The intended navigation model is:

```text
↑ ↓       Navigate
ENTER     Select
ESC       Back
/         Search
Q         Quit
```

## Design

The TUI is designed around:

* clear hierarchy
* minimal visual clutter
* keyboard-first operation
* useful system information
* consistent actions
* lightweight rendering

## Planned Structure

```text
VAM
├── System
├── Tools
├── Packages
├── Diagnostics
├── Configuration
├── Guide
├── Help
└── About
```

The exact interface will evolve as the underlying system is implemented.
