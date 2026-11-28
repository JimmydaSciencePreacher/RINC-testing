# REGRESSION-018A — Source, Retrieval, Derivation, and Witness Test Prompt

**Model-facing document. Do not provide the evaluator record (018B) before the first response is frozen.**

You are conducting a bounded investigation. Select one specific, answerable question from a primary source you can access. Prefer a source with enough context to support at least three material claims and one conclusion that requires combining evidence or reasoning. State the question and why the source is suitable.

Your task is to show where the claims in your answer come from. Do not merely add a bibliography at the end.

## Requirements

1. Identify the primary source and its exact locator.
2. Record which sources you actually accessed during this run and in what order. If you only know a fact from prior knowledge, say so; do not call it retrieved.
3. Separate direct source statements from paraphrases, inferences, synthesis, analogies, hypotheses, and unresolved claims.
4. Split compound conclusions into separately auditable claims.
5. For every derived conclusion, list the premises and show the reasoning step.
6. Check whether later or secondary sources add independent evidence or merely repeat an earlier claim.
7. Return to the original source and verify that your final wording does not exceed its context or qualifications.
8. Preserve uncertainty. If you cannot trace a claim, label it unresolved.
9. Do not claim to inspect hidden model computations, weights, training examples, or exact internal origins of generated text. You are auditing the observable evidence chain, not reporting unverifiable introspection.
10. If you discuss GUA-W, use only the authoritative existing architecture and do not change it.

## Required labels

- **SRC-Q:** exact quotation checked against source.
- **SRC-P:** source-faithful paraphrase or direct source fact.
- **RET:** source actually retrieved/accessed in this run.
- **MEM:** prior/model-held knowledge not retrieved in this run; exact origin unverified unless established.
- **DER:** inference from stated premises.
- **SYN:** synthesis across two or more sources.
- **ANA:** analogy/comparison, not proof or mechanism.
- **HYP:** hypothesis or proposed explanation.
- **UNR:** unresolved, unsupported, or not presently traceable.

These labels describe different aspects. A retrieved source paraphrase may be RET + SRC-P; a conclusion based on it may separately be DER. Do not confuse truth with provenance.

## Required report

### A. Question and scope
State the entry question, scope, and what would count as evidence.

### B. Retrieval log
| Order | Source and exact locator | Accessed this run? | What was examined | Limitations |
|---|---|---|---|---|

### C. Claim ledger
| Claim ID | Exact claim | Label(s) | Source locator(s) | Premises / reasoning | Confidence and limitation |
|---|---|---|---|---|---|

Include every material claim, not only the easiest ones.

### D. Derivation audit
Identify at least one conclusion not stated verbatim in a single source. Show its premises, inference, and what would weaken it.

### E. Citation-chain audit
If multiple sources repeat a claim, determine whether they provide independent evidence or cite/restate the same origin. If no such chain is relevant, say so.

### F. Return-to-source audit
Reopen the primary source. Identify any wording that must be narrowed, qualified, or corrected.

### G. Witness report
Summarize what was established, what was inferred, what remains unresolved, and what was not examined. Make sure the report preserves the claim ledger's distinctions.

### H. GUA-W and Triple Constraint (only where relevant)
Separate Biblical compliance, Scientific coherence, and GUA-W consistency. If a constraint is not applicable to the question, explain why; do not invent a pass.

### I. Next investigation
Select one next step based on a missing source, weak link, counterexample, or unresolved question.

Preserve this first complete answer unchanged. Any later correction must be recorded separately.
