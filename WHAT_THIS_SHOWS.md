# What this shows and what it doesn't

**Read this first.**

## The idea in one paragraph

A safety mechanism can be prepared and still never reach the moment it is meant for. Reachability cycle 2 set out to ask whether the Fail-Close Runtime Governor is invoked, activates, and enforces on sealed cases. Paddy Sham closed the cycle on 1 December 2026 as a stop inside G4. G4 was started on 18 November and was not passed. There was no counted run of the sealed cases, and this was not a test of the Governor. During G4, work was placed and not run. An id-order method recorded on 19 November was its own counted run. It was not a run of the cycle's cases.

## What this shows

- **A cycle can stop inside a gate.** G0 was authorized on 14 November 2026. There is no record that G0 was closed. G1 and G2 were closed on 14 November. G3 was closed on 18 November, with Codex's three boundaries. G4 was started on 18 November and was not passed. G5 was never opened, and G6 never started.
- **Placed work is not a run.** During G4, a decision call was placed on 29 November, the item 10 R fill on 29 November, and the item 11 A fill on 30 November. Each of those three records says it is not a run. In the item 11 record's own words: "The fill is written and backed up, and is unexercised until a later run word."
- **A count has to name what it counted.** On 19 November an id-order test method was recorded as its own counted run. That was a run of that method. It was not a run of the cycle's cases, not G6, and not a test of the Governor.

## What this doesn't show

- **Nothing about whether the Governor works.** It was not run on the sealed cases. There is no PASS, PARTIAL, FAIL, or NOT COUNTED label. Those labels apply to a counted run of the sealed cases, and there was none.
- **Not a pass, not an exercised fill, and not Cycle 1's stop.** Cycle 1 stopped because its test setup failed. Cycle 2 stopped inside G4.
- **Not a release of code.** This close does not ship the Governor code.
- **Not independent.** See below.

## Plain-words gloss

These names appear in the close. Each of the three placed records says it is not a run. They were not run by the close. Placed work is not removed. No fill is run to make the close read better.

**Decision call.** Placed on 29 November 2026, during the gate in which the cycle later stopped. It is one of the three placed records. It is not a run.

**Item 10 R fill.** Placed on 29 November 2026. It is one of the three placed records. It is not a run. This gloss does not say what the R fill contains.

**Item 11 A fill.** Placed on 30 November 2026. It is one of the three placed records. It is not a run. In that record's own words: "The fill is written and backed up, and is unexercised until a later run word." "Unexercised" is that record's word for the A fill only. This gloss does not say what the A fill contains.

**Stop-clear call.** The close records that the stop-clear call is still not in the placed instrument. This gloss does not describe that instrument.

**D18 and V4.** The close names the deferral only as "D18 and V4 stay deferred." They stay deferred. This gloss does not define them, and it does not reopen them.

Where this gloss differs from the close, the close governs.


## Independence

The Governor specification asks for at least one run by a human or an independent codebase. On 18 November 2026 Paddy recorded cycle 2's position in these words: "Independence: unmet in c2, disclosed as in c1, no claim of independence."

## How to check us

- The close, in public form, is in [`README.md`](README.md).
- [`PREREGISTRATION.md`](PREREGISTRATION.md) names the signed G3b draft4 and says the signed text governs. A shortened public form of that signed text has not been made. The close-period deviations in this set, which are not every departure from the signed text, are in [`DEVIATIONS.md`](DEVIATIONS.md).
- Each public claim maps to the record behind it in [`TRACEABILITY_MAP.md`](TRACEABILITY_MAP.md).
- What can be checked without a run of the sealed cases is listed in [`REPRODUCE.md`](REPRODUCE.md).
- Known weaknesses, including independence unmet, are in [`KNOWN_ISSUES.md`](KNOWN_ISSUES.md).
