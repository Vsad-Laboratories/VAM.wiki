> **Status: Planned**

VAM will use repositories to distribute and verify VAM Packages.

## Repository Model

```text
             VAM Repository
                    │
          ┌─────────┴─────────┐
          │                   │
     Official             Community
      Packages              Packages
```

### Official Repository

Controlled by VSAD and intended for trusted, maintained VAM packages.

### Community Repository

Allows external developers to contribute packages under defined requirements.

## Package Flow

```text
Developer
   ↓
Package Build
   ↓
Validation
   ↓
Review
   ↓
Repository
   ↓
VAM
   ↓
Verification
   ↓
Installation
```

Repository security, signatures, trust configuration, caching, and review policy are still under development.
