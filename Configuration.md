> **Status: Planned**

VAM uses a schema-driven configuration model.

## Concept

A package declares its configuration schema.

```text
Package
   ↓
Configuration Schema
   ↓
VAM
   ↓
Validation
   ↓
User Configuration
   ↓
Package Configuration
```

## Goals

* predictable configuration
* validation before use
* consistent user experience
* package-owned configuration
* TUI-compatible controls
* versionable schemas

Configuration should remain independent from unrelated package implementation details.

The complete configuration specification is maintained in `Configuration.md`.
