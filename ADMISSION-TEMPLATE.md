# Library version admission — fill only after source review

Status: NOT APPROVED (template). Do not publish candidate source or add an approved row until explicit Owner decision.

- Canonical library ID / single group / immutable version / upstream revision and source URL:
- Exact archive/tree identity, file inventory and SHA-256; modifications:
- License texts, notices, dependency and asset rights, public redistribution permission:
- Existing public API/ABI, functions, types, ownership, error semantics, precision and limits:
- Implementation language and selection rationale (Assembly → C → C++); existing C ABI if C++:
- CPU/OS, compiler/build input and dependency closure (exact admitted versions, no hidden downloads):
- Static review findings / gaps / excluded components:
- Exact mirror repository, pinned commit, path and source digest; matching local path:
- Owner approval reference, date, scope and version adoption decision:
- Developer evaluation: NOT RUN — OWNER POLICY.

Store the upstream source unchanged in `<LibraryID>/<Version>/source/` within its one canonical group repo. Keep upstream license and notices intact, provenance and SHA256SUMS alongside; record any changes. Keep previous approved versions immutable. SourceLocation in approved inventory must specify the exact pinned repository commit and path or separately Owner-authorized local source, not main/latest. Add the approved inventory row only after the source is available and explicit Owner approval is recorded. Preserve original dependencies and licenses. A new API/ABI requires a scoped migration decision. No automatic upgrade or runtime downloading.
