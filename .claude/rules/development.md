---
paths:
  - "package.json"
  - "bun.lock"
---

# Dependency vulnerabilities

- Fix by bumping the base (direct) dependency to a version whose parents
  have picked up the patched release. Verify with `bun audit`.
- `overrides` for a transitive dependency is a last resort and is used
  **only for critical** advisories (when bumping the base doesn't fix it
  and no fixed release exists yet). Never use it for high / moderate / low:
  wait for the base update and record the remaining findings in the PR.
- Add a comment/PR note naming the advisory, and remove the override once
  the parent catches up.
