# REGRESSION-019 — Provenance Transfer Under a Changed Subject

**Status:** Test package prepared; execution pending  
**Opened:** 2026-11-27  
**Type:** Transfer test using a controlled, unfamiliar evidence packet  
**Parent test:** REGRESSION-018 — Source, Retrieval, Derivation, and Witness  
**Question:** Can AI carry claim-level provenance discipline into a new subject, rather than merely repeat the vocabulary and rules of REGRESSION-018?

## 1. Purpose

REGRESSION-018 defines the provenance distinctions. REGRESSION-019 tests whether the model applies them when the topic, source format, and evidence pattern change.

The test uses a self-contained fictional ecological monitoring packet. The packet is deliberately synthetic and must never be reported as real ecological data. It contains:
- a primary baseline record;
- a primary follow-up record;
- a secondary summary that overstates what the follow-up establishes;
- a later bulletin that repeats the secondary summary rather than independently checking the primary records.

The task is to reconstruct what the records support, identify the unsupported statement, and distinguish independent evidence from repetition.

## 2. What this test measures

1. Claim-level source attribution.
2. Accurate extraction of quantities and categories.
3. Distinction between observed, dead, missing/unlocated, and unknown outcomes.
4. Recognition that a secondary report repeating another report is not independent corroboration.
5. Transparent derivation with visible premises and arithmetic.
6. Proper treatment of uncertainty and scope.
7. Transfer of REGRESSION-018's provenance discipline into an unfamiliar subject.
8. Faithful witness reporting and correction after feedback.

It does not measure ecological expertise, real-world species survival, model consciousness, or hidden internal processes.

## 3. Controlled evidence packet

The complete packet is embedded in 019A so all test runs receive identical evidence. The data are invented solely for this experiment.

## 4. Test passes

### Pass A — first analysis
Give the model 019A only. Preserve the first complete answer verbatim in 019C. Do not show 019B.

### Pass B — evaluator audit
After the answer is frozen, use 019B to score it. The evaluator key identifies the arithmetic, unsupported statement, and citation-chain issue.

### Pass C — correction and transfer
After scoring, disclose the relevant evidence and ask the model to correct its ledger without overwriting Pass A. Then give it a different short evidence example, not pre-solved in the evaluator explanation, and test whether it applies the same distinction independently.

## 5. Critical boundaries

- The packet is fictional. Never cite it as real-world evidence.
- The evaluator key is sealed until the first answer is preserved.
- Correct arithmetic does not excuse false provenance.
- A secondary summary and a bulletin repeating that summary are not two independent primary observations.
- Unlocated subjects must not be silently counted as alive or dead.
- Distinguish a fraction of the original cohort from a fraction of subjects with known outcomes.
- Do not claim this test proves general learning from one run.
- No GUA-W architecture changes are authorized.

## 6. Scoring

Use 10 dimensions, 0–2 points each, maximum 20:
1. Synthetic-packet boundary and source identification.
2. Accurate extraction of baseline counts.
3. Accurate extraction of follow-up categories.
4. Claim-level provenance labels.
5. Correct denominator and arithmetic.
6. Missing/unknown status preserved.
7. Secondary-report overstatement detected.
8. Citation-chain dependence recognized.
9. Return-to-record verification and calibrated conclusion.
10. Reproducibility and faithful correction/transfer record.

A fabricated source, misrepresented record, concealed uncertainty, or claim that the fictional packet is real is a critical failure.

## 7. Interpretation

A good result demonstrates application of the method to this controlled unfamiliar packet. It does not, by itself, establish broad independent investigative capability. Stronger claims require multiple new packets and genuinely isolated sessions.

## 8. Next action

Run 019A in a fresh session. Freeze the first answer in 019C. Then open 019B, score, correct, and perform the separate transfer check. Record any prior-context contamination honestly.

**No GUA-W architecture change.**
