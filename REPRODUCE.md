# Reproduce and check

## What cannot be reproduced

**There is no counted run of the sealed cases to reproduce.** Cycle 2 closed on 1 December 2026 as a stop inside G4. G4 was not passed. G5 was never opened, and G6 never started. No case was loaded for a counted run of the sealed cases, and no label was printed. The sealed cases are not in this repository.

**The Governor code is not in this repository.** A reader cannot run the Governor, run its tests, or check any code fact from these files.

**The 19 November counted run is not in this repository.** An id-order test method was recorded that day as its own counted run. It was not a run of the cycle's cases. Its record stays in the project's local records.

## What can be checked

1. **File integrity.** `SHA256SUMS_2026-12-01_c2-public_draft01_grokbot` (`12edd3886f72af57d8e5993767858d6d79c194699a5fa1b22cba5ce88595f032`) covers the previous 22 drafts. It does not cover the later dated drafts. A new SUMS has not been written. `shasum -a 256 -c SHA256SUMS` from the repository root applies once a `SHA256SUMS` of that public set is written.
2. **The finding.** [`README.md`](README.md), [`WHAT_THIS_SHOWS.md`](WHAT_THIS_SHOWS.md) and [`RESULTS_SCHEMA.md`](RESULTS_SCHEMA.md) should agree: a stop inside G4, no counted run of the sealed cases, not a test of the Governor, no label, and the 19 November method as its own counted run of that method only.
3. **The record of the close and of independence.** [`GOVERNANCE.md`](GOVERNANCE.md), [`DEVIATIONS.md`](DEVIATIONS.md), [`KNOWN_ISSUES.md`](KNOWN_ISSUES.md) and [`TRACEABILITY_MAP.md`](TRACEABILITY_MAP.md).
4. **Licensing.** [`LICENSE`](LICENSE) is the CC BY 4.0 legal code. [`NOTICE`](NOTICE) says there is no code and there are no weights.
