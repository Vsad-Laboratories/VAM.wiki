> **Status: Planned**

VAM introduces its own logical software unit called a **VAM Package**.

## Package Format

VAM packages use:

```text
.vampkg
```

A `.vampkg` is a real package container, not simply a renamed shell script.

It may contain:

* manifest
* executable payload
* shell scripts
* configuration schema
* package files
* directories
* metadata
* declared resources

## Lifecycle

Conceptually:

```text
Source
  ↓
Build
  ↓
Validate
  ↓
Package
  ↓
Verify
  ↓
Install
  ↓
Configure
  ↓
Run
```

## Runtime

Packages execute through the VAM Runtime, which provides the package's declared environment, configuration, dependencies, paths, and capabilities.

The package system is still under active development.
