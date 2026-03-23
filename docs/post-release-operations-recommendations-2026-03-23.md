# Post-Release Operations Recommendations

> Date: 2026-03-23  
> Scope: operational follow-up for the public repository `canxia-hub/openclaw-memory-bridge-oss`

---

## 1. Immediate actions (within 24 hours)

### 1.1 Rotate publishing credentials
Even if no secret was found in the published repository, any credential used during the release process should be rotated as a hygiene measure.

Recommended actions:
- rotate the GitHub publishing token or credential
- remove stale credential-manager entries if they are no longer needed
- verify that future pushes use the intended account only

### 1.2 Verify public repository content manually
Human-review the repository landing page and these files:
- `README.md`
- `ANNOUNCEMENT.md`
- `SOURCE_ATTRIBUTION.md`
- `THIRD_PARTY_NOTICES.md`
- `RISK_DISCLOSURE.md`
- `SECURITY.md`
- `docs/public-release-security-audit-2026-03-23.md`

Checklist:
- no local paths
- no private names or identifiers
- no runtime logs
- no screenshots or private media
- no credentials or tokens

### 1.3 Freeze direct publication from the private workspace
Do not push public updates directly from the live private OpenClaw workspace.

Rule:
> all future public releases should be made from a dedicated sanitized export repository only.

---

## 2. Short-term maintenance (within 7 days)

### 2.1 Add a release tag or GitHub Release
Recommended:
- create a release/tag such as `v0.1.0`
- summarize scope, risks, and non-goals
- link to the architecture doc and security audit

### 2.2 Open a maintenance checklist issue
Create a pinned issue covering:
- path/secrets scan before every release
- provenance review for new docs/examples
- human review requirement before merging public updates
- confirm no new runtime/private material entered the export repo

### 2.3 Review examples for minimality
Ensure future examples remain:
- sanitized
- generic
- reproducible
- detached from private runtime conventions where possible

---

## 3. Medium-term maintenance (within 30 days)

### 3.1 Separate implementation from specification
If the project grows, keep this repository primarily for:
- docs
- specs
- templates
- examples

If implementation code is added later, consider a separate repository or a clearly separated `/implementation` area.

### 3.2 Add contribution boundaries
Recommended future additions:
- contribution policy for AI-generated content
- review checklist for publication hygiene
- policy for handling upstream attribution changes

### 3.3 Repeat release-security audit before every push
Before each public update, re-run at least:
- secret scan
- path scan
- identifier scan
- manual diff review
- commit-history sanity check

---

## 4. Ongoing governance rules

### Rule A: no direct publication from private runtime
Never publish directly from a live private workspace.

### Rule B: no bridge-layer drift
Do not let:
- Working Memory
- archive
- candidate
- episode-like summary
- context packet

turn into a second long-term truth source.

### Rule C: human review stays mandatory
Agent-generated content can accelerate drafting, but final public release decisions must remain human-reviewed.

### Rule D: keep provenance updated
If more upstream methods, tools, or code influence the project, update:
- `SOURCE_ATTRIBUTION.md`
- `THIRD_PARTY_NOTICES.md`
- `LICENSE` or sub-licenses where required

---

## 5. Recommended completion criteria

This memory-system reform can be considered operationally complete when all of the following are true:

- public repo exists and is accessible
- public repo history is sanitized
- no known secrets or private identifiers are published
- release documentation is complete
- provenance and license notes are present
- risk disclosure is explicit
- future publication path is clearly separated from the private workspace

---

## 6. Conclusion

The memory-system transformation is complete as a documented, published, and sanitized design package.

The remaining work is no longer architecture work.
It is release hygiene, maintenance discipline, and future change control.
