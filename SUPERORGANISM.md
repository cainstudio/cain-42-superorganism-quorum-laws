# Superorganism evidence — what is claimed, what is not

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**Official identity (owner directive 2026-11-26):** CAIN-42 is an AGI–RSI superorganism — a governed collective intelligence running on a Byzantine trust fabric. Every agent in a trust domain sees what every other agent is doing through one governed shared memory, with verified writes, visible uncertainty, and no authority from memory.

**Scope that must travel with the name:** superorganism capability is **not supported by E155** (sealed, preregistered); **E356 supports only governed collective correctness under Byzantine error at matched label cost**. It does not support general research superiority: E79, E155 and E157 are negative or bounded.

## The seven conditions and their falsifiers

| # | Condition | Evidence | Falsifier |
|---|---|---|---|
| C1 | A strict majority of honest oracles, **n > 2m**, is what a governed colony needs | E356, E359, E360 | a panel with n > 2m yielding a wrong rule on the independent audit |
| C2 | The cost is real: ~20 rows is enough, but budget cannot fix a lost quorum | E360, E361 | a budget-only change recovering a lost quorum |
| C3 | Boundary-targeted collusion obeys the same law | E362 | a targeted coalition beating a majority that should outvote it |
| C4 | The **audit** needs its own independent majority | E363, E423-N | a captured audit confirming a wrong rule as correct |
| C5 | Drift defence needs a class certificate **plus** a rotating sweep | E353, E354, E358, E364, E369 | an out-of-class change that survives both layers forever |
| C6 | Scope: collective correctness under Byzantine error, **not** general research superiority | E79, E155, E157 | a colony beating a single researcher on an external task |
| C7 | Independence at **every layer** — data, audit, anchor | E366, E367, E368 | a shared fault at one layer that the colony survives without new evidence |

## What fails, and is kept here

- **E155** — the superorganism name test, sealed, did **not** support the general claim. It remains in this repository as a negative.
- **E366 / E368-A / E371-A** — a 5% shared honest fault destroys the colony even with zero colluders.
- **E372-U** — common-mode error is unidentifiable from labels alone; a coherent claim is not evidence of truth.
- **E379-M** — the colony is most confident exactly when it is wrong.
- **E389** — a common-mode failure takes every honest witness at once.

## One governed memory

The memory line (E380-M … E421-D, KSR-1 … KSR-34) tests the second half of the identity. The sealed result is narrower than the slogan:

- one memory removes the **content boundary** and the duplicate work;
- at equal content the colony does **not** raise the ceiling (E425-L parity 3/3, E424-N);
- a **signed record proves authorship, not truth** (E422-N, E423-N, E428-N, E429-N);
- a persistent lie is not repairable by re-reading (PPS-1); only source independence helps.

## How to check any claim here

1. Find the bundle in [INDEX.md](INDEX.md).
2. Clone this repo, `pip install cryptography`, run `python3 verify_all.py <bundle>`.
3. Compare the bundle's Merkle root with its seal in [SEAL_INDEX.json](SEAL_INDEX.json).

A seal certifies that CAIN-42 re-ran the bundle's verifier and the IP guard at sealing time. It is **not** a third-party audit, not proof the claim is true, and external reviewer attestations remain **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
