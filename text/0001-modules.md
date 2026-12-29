# 0001 · Local modules and libraries

Proposed. A reusable numeric library should have one public surface without concatenating files. Map a declared module name to a relative source under the manifest root. Reject absolute paths, parent traversal, escaping symlinks, duplicate names and import cycles. Resolve dependencies offline, sort canonical names and visit dependencies before users. Start with functions only and no global initialization. A pub modifier exports a declaration. Everything else stays private.

Proposed manifests declare package, version, entry and exact local dependency paths. A lock records canonical package identities and content digests. Verify before compiling and reject mismatches offline. Search paths from environment variables would undermine reproducibility. Existing single files remain valid. Implement graph tests before cross-module calls.

A registry requires authenticated publishing, per-package authorization, immutable version digests, signed metadata, revocation, rollback protection and incident handling. No network resolution until review. Future records, tagged optional and result values, constrained generics with explicit declaration bounds and local inference require separate proposals.
