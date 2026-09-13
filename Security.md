Security is a core VAM design requirement.

VAM separates **package trust** from **runtime safety**.

## Package Trust

Trust determines whether a package should be accepted.

Relevant mechanisms include:

* authenticity
* signatures
* integrity verification
* trusted repositories
* version verification

## Runtime Safety

Runtime safety controls what an installed package can do.

Planned mechanisms include:

* declared capabilities
* controlled privilege operations
* execution boundaries
* controlled paths
* runtime context

## Principles

* No unnecessary privileges
* Explicit capabilities
* Verification before execution
* Minimal trust assumptions
* No telemetry by default
* No silent security decisions

VAM does not claim that arbitrary software can be made absolutely safe. Security boundaries must be explicit and reviewable.
