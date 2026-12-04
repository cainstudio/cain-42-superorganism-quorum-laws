# cain-42-superorganism-quorum-laws

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Superorganism laws: quorum n>2m, independence at every layer, Byzantine collectives, colony scaling.

**344 OMEGA-sealed evidence bundles** (every superorganism-relevant bundle present locally except one withheld for a placeholder secret shape). Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it in under 60 seconds

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-superorganism-quorum-laws && cd cain-42-superorganism-quorum-laws
pip install cryptography
python3 verify_all.py            # 60 s: hash every file, check every Merkle root against its OMEGA seal,
                                 # re-run every fast verifier, then a random sample of slow ones
CAIN_AUDIT_SEED=my-seed python3 verify_all.py   # you choose the random sample
python3 verify_all.py --full     # re-run every bundle verifier (slow ones take minutes; see VERIFY_TIMING.json)
python3 verify_all.py ksr28      # one bundle, full
```

`verify_all.py` is ~200 lines of standard-library Python that you can read before running. It never modifies the repo: every verifier runs in a temporary copy. Our own run is in `REFERENCE_RESULTS.json`, so you can compare yours with ours. Failures are printed with their published explanation, not hidden. The last line reads `UNEXPLAINED FAILURES: 0`, or names each unexpected failure.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`cmj-colony-merge-2026-11-28`](bundles/cmj-colony-merge-2026-11-28/) | OMEGA-000000728 | 2026-11-28 |
| [`e454n-vote-action-binding-2026-11-27`](bundles/e454n-vote-action-binding-2026-11-27/) | OMEGA-000000705 | 2026-11-27 |
| [`e451m-dominant-oracle-2026-11-27`](bundles/e451m-dominant-oracle-2026-11-27/) | OMEGA-000000704 | 2026-11-27 |
| [`e452n-colony-vote-receipt-2026-11-27`](bundles/e452n-colony-vote-receipt-2026-11-27/) | OMEGA-000000687 | 2026-11-27 |
| [`e452m-surface-convergence-2026-11-27`](bundles/e452m-surface-convergence-2026-11-27/) | OMEGA-000000686 | 2026-11-27 |
| [`e449m-asymmetric-gap-2026-11-27`](bundles/e449m-asymmetric-gap-2026-11-27/) | OMEGA-000000685 | 2026-11-27 |
| [`e449q-reviewer-kit-sweep-2026-11-27`](bundles/e449q-reviewer-kit-sweep-2026-11-27/) | OMEGA-000000683 | 2026-11-27 |
| [`e450m-selection-ledger-2026-11-27`](bundles/e450m-selection-ledger-2026-11-27/) | OMEGA-000000682 | 2026-11-27 |
| [`e450n-correlated-belief-2026-11-27`](bundles/e450n-correlated-belief-2026-11-27/) | OMEGA-000000681 | 2026-11-27 |
| [`e448m-procedure-gap-2026-11-27`](bundles/e448m-procedure-gap-2026-11-27/) | OMEGA-000000678 | 2026-11-27 |
| [`e448n-receipt-not-reexecution-2026-11-27`](bundles/e448n-receipt-not-reexecution-2026-11-27/) | OMEGA-000000677 | 2026-11-27 |
| [`e447m-endpoint-resolution-2026-11-27`](bundles/e447m-endpoint-resolution-2026-11-27/) | OMEGA-000000661 | 2026-11-27 |
| [`e447-r-2026-11-27`](bundles/e447-r-2026-11-27/) | OMEGA-000000660 | 2026-11-27 |
| [`e446q-replication-audit-arc-2026-11-27`](bundles/e446q-replication-audit-arc-2026-11-27/) | OMEGA-000000659 | 2026-11-27 |
| [`e446n-live-sealed-retrieval-2026-11-27`](bundles/e446n-live-sealed-retrieval-2026-11-27/) | OMEGA-000000657 | 2026-11-27 |
| [`e446m-paired-resolution-2026-11-27`](bundles/e446m-paired-resolution-2026-11-27/) | OMEGA-000000656 | 2026-11-27 |
| [`e445m-capability-gate-2026-11-27`](bundles/e445m-capability-gate-2026-11-27/) | OMEGA-000000636 | 2026-11-27 |
| [`e444r-batch-audit-2026-11-27`](bundles/e444r-batch-audit-2026-11-27/) | OMEGA-000000635 | 2026-11-27 |
| [`e444m-committed-audit-2026-11-27`](bundles/e444m-committed-audit-2026-11-27/) | OMEGA-000000633 | 2026-11-27 |
| [`e444n-audit-independence-2026-11-27`](bundles/e444n-audit-independence-2026-11-27/) | OMEGA-000000632 | 2026-11-27 |
| [`e443m-measurement-gate-2026-11-27`](bundles/e443m-measurement-gate-2026-11-27/) | OMEGA-000000631 | 2026-11-27 |
| [`e442n-audit-randomisation-2026-11-27`](bundles/e442n-audit-randomisation-2026-11-27/) | OMEGA-000000630 | 2026-11-27 |
| [`e441r-semantic-audit-2026-11-27`](bundles/e441r-semantic-audit-2026-11-27/) | OMEGA-000000629 | 2026-11-27 |
| [`e442-x-2026-11-27`](bundles/e442-x-2026-11-27/) | OMEGA-000000628 | 2026-11-27 |
| [`e441m-budgeted-governance-2026-11-27`](bundles/e441m-budgeted-governance-2026-11-27/) | OMEGA-000000627 | 2026-11-27 |
| [`e436d-mdd-gate-2026-11-27`](bundles/e436d-mdd-gate-2026-11-27/) | OMEGA-000000626 | 2026-11-27 |
| [`e432-a-2026-11-27`](bundles/e432-a-2026-11-27/) | OMEGA-000000625 | 2026-11-27 |
| [`e439r-late-poison-2026-11-27`](bundles/e439r-late-poison-2026-11-27/) | OMEGA-000000624 | 2026-11-27 |
| [`e440-v-2026-11-27`](bundles/e440-v-2026-11-27/) | OMEGA-000000623 | 2026-11-27 |
| [`e440n-denial-of-experiment-2026-11-27`](bundles/e440n-denial-of-experiment-2026-11-27/) | OMEGA-000000622 | 2026-11-27 |
| [`e439d-governed-collective-correctness-2026-11-27`](bundles/e439d-governed-collective-correctness-2026-11-27/) | OMEGA-000000621 | 2026-11-27 |
| [`e438n-policy-learning-2026-11-27`](bundles/e438n-policy-learning-2026-11-27/) | OMEGA-000000620 | 2026-11-27 |
| [`e437r-lineage-retraction-2026-11-27`](bundles/e437r-lineage-retraction-2026-11-27/) | OMEGA-000000619 | 2026-11-27 |
| [`e437m-signed-binding-2026-11-27`](bundles/e437m-signed-binding-2026-11-27/) | OMEGA-000000618 | 2026-11-27 |
| [`e438-c-2026-11-27`](bundles/e438-c-2026-11-27/) | OMEGA-000000617 | 2026-11-27 |
| [`e436m-answer-binding-2026-11-27`](bundles/e436m-answer-binding-2026-11-27/) | OMEGA-000000614 | 2026-11-27 |
| [`e436n-rsi-byzantine-carrier-2026-11-27`](bundles/e436n-rsi-byzantine-carrier-2026-11-27/) | OMEGA-000000613 | 2026-11-27 |
| [`e435-x-2026-11-27`](bundles/e435-x-2026-11-27/) | OMEGA-000000612 | 2026-11-27 |
| [`e434m-question-selection-2026-11-27`](bundles/e434m-question-selection-2026-11-27/) | OMEGA-000000611 | 2026-11-27 |
| [`e433n-cost-frontier-2026-11-27`](bundles/e433n-cost-frontier-2026-11-27/) | OMEGA-000000610 | 2026-11-27 |
| [`e433-e-2026-11-27`](bundles/e433-e-2026-11-27/) | OMEGA-000000609 | 2026-11-27 |
| [`e432m-audit-budget-2026-11-27`](bundles/e432m-audit-budget-2026-11-27/) | OMEGA-000000608 | 2026-11-27 |
| [`e431-t-2026-11-27`](bundles/e431-t-2026-11-27/) | OMEGA-000000607 | 2026-11-27 |
| [`e431n-retrieval-pipeline-2026-11-27`](bundles/e431n-retrieval-pipeline-2026-11-27/) | OMEGA-000000606 | 2026-11-27 |
| [`e431m-auditor-diversity-2026-11-27`](bundles/e431m-auditor-diversity-2026-11-27/) | OMEGA-000000605 | 2026-11-27 |
| [`e422x-colony-signal-2026-11-27`](bundles/e422x-colony-signal-2026-11-27/) | OMEGA-000000603 | 2026-11-27 |
| [`e429m-auditor-independence-2026-11-27`](bundles/e429m-auditor-independence-2026-11-27/) | OMEGA-000000602 | 2026-11-27 |
| [`e429n-authoritative-payloads-2026-11-27`](bundles/e429n-authoritative-payloads-2026-11-27/) | OMEGA-000000601 | 2026-11-27 |
| [`e429m-audience-independence-2026-11-27`](bundles/e429m-audience-independence-2026-11-27/) | OMEGA-000000600 | 2026-11-27 |
| [`e430-a-2026-11-27`](bundles/e430-a-2026-11-27/) | OMEGA-000000599 | 2026-11-27 |
| [`e428n-verified-retrieval-2026-11-27`](bundles/e428n-verified-retrieval-2026-11-27/) | OMEGA-000000598 | 2026-11-27 |
| [`e429-r-2026-11-27`](bundles/e429-r-2026-11-27/) | OMEGA-000000597 | 2026-11-27 |
| [`e428m-audit-routing-2026-11-27`](bundles/e428m-audit-routing-2026-11-27/) | OMEGA-000000596 | 2026-11-27 |
| [`e424m-portfolio-promotion-2026-11-27`](bundles/e424m-portfolio-promotion-2026-11-27/) | OMEGA-000000594 | 2026-11-27 |
| [`e427-loss-2026-11-27`](bundles/e427-loss-2026-11-27/) | OMEGA-000000593 | 2026-11-27 |
| [`e427n-byzantine-index-2026-11-27`](bundles/e427n-byzantine-index-2026-11-27/) | OMEGA-000000592 | 2026-11-27 |
| [`e426-cbt-2026-11-27`](bundles/e426-cbt-2026-11-27/) | OMEGA-000000591 | 2026-11-27 |
| [`e424n-working-set-2026-11-27`](bundles/e424n-working-set-2026-11-27/) | OMEGA-000000590 | 2026-11-27 |
| [`e425-ledger-2026-11-27`](bundles/e425-ledger-2026-11-27/) | OMEGA-000000589 | 2026-11-27 |
| [`e423n-auditor-quorum-2026-11-27`](bundles/e423n-auditor-quorum-2026-11-27/) | OMEGA-000000588 | 2026-11-27 |
| [`e423r-ranking-reliability-2026-11-27`](bundles/e423r-ranking-reliability-2026-11-27/) | OMEGA-000000585 | 2026-11-27 |
| [`e422c-rule-consensus-2026-11-27`](bundles/e422c-rule-consensus-2026-11-27/) | OMEGA-000000584 | 2026-11-27 |
| [`e422m-experiment-coordination-2026-11-27`](bundles/e422m-experiment-coordination-2026-11-27/) | OMEGA-000000583 | 2026-11-27 |
| [`e422n-negative-knowledge-2026-11-27`](bundles/e422n-negative-knowledge-2026-11-27/) | OMEGA-000000582 | 2026-11-27 |
| [`smf-frontier-law-2026-11-27`](bundles/smf-frontier-law-2026-11-27/) | OMEGA-000000580 | 2026-11-27 |
| [`e419s-memory-scaling-law-2026-11-27`](bundles/e419s-memory-scaling-law-2026-11-27/) | OMEGA-000000577 | 2026-11-27 |
| [`e420x-cross-mission-memory-2026-11-27`](bundles/e420x-cross-mission-memory-2026-11-27/) | OMEGA-000000576 | 2026-11-27 |
| [`e420m-division-of-labour-2026-11-27`](bundles/e420m-division-of-labour-2026-11-27/) | OMEGA-000000575 | 2026-11-27 |
| [`e421d-three-host-distributed-2026-11-27`](bundles/e421d-three-host-distributed-2026-11-27/) | OMEGA-000000573 | 2026-11-27 |
| [`e378a-effect-size-2026-11-26`](bundles/e378a-effect-size-2026-11-26/) | OMEGA-000000429 | 2026-11-26 |
| [`e379m-certainty-without-truth-2026-11-26`](bundles/e379m-certainty-without-truth-2026-11-26/) | OMEGA-000000428 | 2026-11-26 |
| [`e376m-minimax-allocation-2026-11-26`](bundles/e376m-minimax-allocation-2026-11-26/) | OMEGA-000000426 | 2026-11-26 |
| [`e377-powered-ast-meta-rsi-transfer-2026-11-26`](bundles/e377-powered-ast-meta-rsi-transfer-2026-11-26/) | OMEGA-000000425 | 2026-11-26 |
| [`e378q-digest-index-2026-11-26`](bundles/e378q-digest-index-2026-11-26/) | OMEGA-000000424 | 2026-11-26 |
| [`e378s-fallible-second-source-2026-11-26`](bundles/e378s-fallible-second-source-2026-11-26/) | OMEGA-000000423 | 2026-11-26 |
| [`e377r-receipt-store-2026-11-26`](bundles/e377r-receipt-store-2026-11-26/) | OMEGA-000000422 | 2026-11-26 |
| [`e376a-source-diversity-powered-2026-11-26`](bundles/e376a-source-diversity-powered-2026-11-26/) | OMEGA-000000421 | 2026-11-26 |
| [`e376-discrete-ast-meta-rsi-transfer-2026-11-26`](bundles/e376-discrete-ast-meta-rsi-transfer-2026-11-26/) | OMEGA-000000420 | 2026-11-26 |
| [`e376n-noise-curve-2026-11-26`](bundles/e376n-noise-curve-2026-11-26/) | OMEGA-000000419 | 2026-11-26 |
| [`e374l-leased-queue-2026-11-26`](bundles/e374l-leased-queue-2026-11-26/) | OMEGA-000000418 | 2026-11-26 |
| [`e374-discrete-ast-rsi-transfer-2026-11-26`](bundles/e374-discrete-ast-rsi-transfer-2026-11-26/) | OMEGA-000000417 | 2026-11-26 |
| [`e374a-source-diversity-2026-11-26`](bundles/e374a-source-diversity-2026-11-26/) | OMEGA-000000415 | 2026-11-26 |
| [`e375-used-set-law-2026-11-26`](bundles/e375-used-set-law-2026-11-26/) | OMEGA-000000413 | 2026-11-26 |
| [`e374c-read-independence-2026-11-26`](bundles/e374c-read-independence-2026-11-26/) | OMEGA-000000412 | 2026-11-26 |
| [`e373a-correlation-curve-2026-11-26`](bundles/e373a-correlation-curve-2026-11-26/) | OMEGA-000000411 | 2026-11-26 |
| [`e373d-cross-process-batch-2026-11-26`](bundles/e373d-cross-process-batch-2026-11-26/) | OMEGA-000000410 | 2026-11-26 |
| [`e372t-transient-drift-2026-11-26`](bundles/e372t-transient-drift-2026-11-26/) | OMEGA-000000409 | 2026-11-26 |
| [`e372a-source-independence-2026-11-26`](bundles/e372a-source-independence-2026-11-26/) | OMEGA-000000408 | 2026-11-26 |
| [`e372u-unidentifiable-2026-11-26`](bundles/e372u-unidentifiable-2026-11-26/) | OMEGA-000000407 | 2026-11-26 |
| [`e372n-noisy-union-lease-2026-11-26`](bundles/e372n-noisy-union-lease-2026-11-26/) | OMEGA-000000406 | 2026-11-26 |
| [`e369-flat-budget-2026-11-26`](bundles/e369-flat-budget-2026-11-26/) | OMEGA-000000404 | 2026-11-26 |
| [`e368b-synchronous-batch-anchor-2026-11-26`](bundles/e368b-synchronous-batch-anchor-2026-11-26/) | OMEGA-000000402 | 2026-11-26 |
| [`e369u-exception-union-2026-11-26`](bundles/e369u-exception-union-2026-11-26/) | OMEGA-000000400 | 2026-11-26 |
| [`e371a-common-mode-limit-2026-11-26`](bundles/e371a-common-mode-limit-2026-11-26/) | OMEGA-000000399 | 2026-11-26 |
| [`e370-superorganism-doctrine-v2-2026-11-26`](bundles/e370-superorganism-doctrine-v2-2026-11-26/) | OMEGA-000000397 | 2026-11-26 |
| [`e368a-common-mode-limit-2026-11-26`](bundles/e368a-common-mode-limit-2026-11-26/) | OMEGA-000000396 | 2026-11-26 |
| [`e368x-exception-recovery-2026-11-26`](bundles/e368x-exception-recovery-2026-11-26/) | OMEGA-000000395 | 2026-11-26 |
| [`e368-correlated-audit-2026-11-26`](bundles/e368-correlated-audit-2026-11-26/) | OMEGA-000000394 | 2026-11-26 |
| [`e367-fallible-anchor-quorum-2026-11-26`](bundles/e367-fallible-anchor-quorum-2026-11-26/) | OMEGA-000000392 | 2026-11-26 |
| [`e366-independence-2026-11-26`](bundles/e366-independence-2026-11-26/) | OMEGA-000000391 | 2026-11-26 |
| [`e365-superorganism-doctrine-2026-11-26`](bundles/e365-superorganism-doctrine-2026-11-26/) | OMEGA-000000390 | 2026-11-26 |
| [`e364-schedule-timing-2026-11-26`](bundles/e364-schedule-timing-2026-11-26/) | OMEGA-000000389 | 2026-11-26 |
| [`e363a-self-healing-colony-2026-11-26`](bundles/e363a-self-healing-colony-2026-11-26/) | OMEGA-000000388 | 2026-11-26 |
| [`e363-audit-quorum-2026-11-26`](bundles/e363-audit-quorum-2026-11-26/) | OMEGA-000000387 | 2026-11-26 |
| [`e363l-recovery-lease-2026-11-26`](bundles/e363l-recovery-lease-2026-11-26/) | OMEGA-000000386 | 2026-11-26 |
| [`e362b-batched-anchor-2026-11-26`](bundles/e362b-batched-anchor-2026-11-26/) | OMEGA-000000384 | 2026-11-26 |
| [`e362-targeted-quorum-2026-11-26`](bundles/e362-targeted-quorum-2026-11-26/) | OMEGA-000000383 | 2026-11-26 |
| [`e361r-detection-recovery-2026-11-26`](bundles/e361r-detection-recovery-2026-11-26/) | OMEGA-000000382 | 2026-11-26 |
| [`e361-cost-curve-2026-11-26`](bundles/e361-cost-curve-2026-11-26/) | OMEGA-000000381 | 2026-11-26 |
| [`e360-quorum-law-live-2026-11-26`](bundles/e360-quorum-law-live-2026-11-26/) | OMEGA-000000380 | 2026-11-26 |
| [`e360r-policy-admin-rotation-2026-11-26`](bundles/e360r-policy-admin-rotation-2026-11-26/) | OMEGA-000000379 | 2026-11-26 |
| [`e359-quorum-law-2026-11-26`](bundles/e359-quorum-law-2026-11-26/) | OMEGA-000000378 | 2026-11-26 |
| [`e358s-surface-convergence-2026-11-26`](bundles/e358s-surface-convergence-2026-11-26/) | OMEGA-000000377 | 2026-11-26 |
| [`e358-two-layer-drift-2026-11-26`](bundles/e358-two-layer-drift-2026-11-26/) | OMEGA-000000376 | 2026-11-26 |
| [`e358c-governed-recovery-2026-11-26`](bundles/e358c-governed-recovery-2026-11-26/) | OMEGA-000000375 | 2026-11-26 |
| [`e357-superorganism-docket-2026-11-26`](bundles/e357-superorganism-docket-2026-11-26/) | OMEGA-000000373 | 2026-11-26 |
| [`e357a-anchor-before-accept-2026-11-26`](bundles/e357a-anchor-before-accept-2026-11-26/) | OMEGA-000000372 | 2026-11-26 |
| [`e356-superorganism-name-2026-11-26`](bundles/e356-superorganism-name-2026-11-26/) | OMEGA-000000370 | 2026-11-26 |
| [`e355a-pbft-anchored-ledger-2026-11-26`](bundles/e355a-pbft-anchored-ledger-2026-11-26/) | OMEGA-000000369 | 2026-11-26 |

**Start with the scoped doctrine:** [SUPERORGANISM.md](SUPERORGANISM.md) — the seven conditions, their falsifiers, and the negatives kept beside them.
