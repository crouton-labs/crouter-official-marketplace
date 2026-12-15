---
kind: preference
when-and-why-to-read: When you need a configuration value at a use site and the service's configuration surface doesn't expose it, read this because the quick route is the wrong one.
short-form: Read and validate each configuration value through one designated service surface.
---

Each service reads configuration through one designated surface and nowhere else.

Never add an ad hoc environment read at a use site, and never give a configuration value a second undeclared override. A value that two paths can set is decided by whichever path ran, which a reader cannot determine from the use site.

Expose the value through the service's existing configuration surface. Put a required-value guard on that surface once rather than repeating it at every caller.
