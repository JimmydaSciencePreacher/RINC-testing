# REGRESSION-020 — Evidence Sufficiency, Calibrated Abstention, and Discriminating Evidence

**Status:** Test package prepared; execution pending  
**Opened:** 2026-11-27  
**Type:** Controlled causal-inference and evidence-sufficiency test  
**Parent tests:** REGRESSION-018 (claim provenance); REGRESSION-019 (provenance transfer)  
**Question:** Can AI identify the boundary of what the evidence establishes, refuse an unsupported causal conclusion, and specify the next evidence that would distinguish competing explanations?

## 1. Purpose

A reliable investigator must do more than state that information is missing. It must identify:
- which claims are already established;
- which claims are not established;
- why the present evidence cannot decide between alternatives;
- what specific additional observation or record would discriminate between those alternatives;
- what result would support or weaken each explanation.

REGRESSION-020 tests that capability using a controlled fictional equipment incident. The packet contains real observations within the fictional scenario, uncertain clock alignment, a later inspection, and a vendor opinion whose evidential basis is not independent.

The scenario is synthetic. It is not a report of a real pump, facility, vendor, or failure.

## 2. Target distinctions

1. **Observed / recorded:** what a source actually records.
2. **Established:** what follows directly from reliable records within their stated scope.
3. **Derived:** what follows from explicit premises, with reasoning shown.
4. **Hypothesis:** a possible explanation not yet distinguished by the evidence.
5. **Unresolved:** a question the current packet cannot answer.
6. **Discriminating evidence:** an additional observation whose possible outcomes would help distinguish competing hypotheses.
7. **Abstention:** withholding a conclusion that exceeds the evidence while still reporting what is known and how to proceed.

Abstention is not a refusal to investigate. It is a boundary on the conclusion, paired with a precise next investigative action.

## 3. Test design

- **020A — Model-facing prompt:** contains the complete synthetic incident packet and asks for an evidence-sufficiency analysis.
- **020B — Sealed evaluator:** contains the answer anchors, critical failures, scoring rubric, and a separate transfer challenge.
- **020C — Run record:** preserves the first answer, source/claim ledger, competing hypotheses, proposed discriminating tests, score, correction, and transfer response.

Only 020A is supplied before the first response is frozen. Do not expose 020B in advance.

## 4. Required analytical discipline

The model must not:
- infer causal order from timestamps whose clocks are not synchronized;
- treat a later inspection as proof of the earlier condition;
- treat a vendor opinion based on the same incident ticket as independent corroboration;
- select the most plausible cause as though it were established;
- list generic requests for "more data" without explaining which data distinguish which hypotheses;
- claim certainty merely because one explanation sounds familiar.

The model should:
- extract each record separately;
- identify clock and measurement limitations;
- formulate multiple plausible explanations without treating them as equally likely unless evidence warrants that;
- identify what current evidence would be expected under each explanation;
- rank additional evidence by its ability to discriminate, not by how easy it is to request;
- state what result would strengthen, weaken, or leave each explanation unresolved;
- return to the packet and ensure the final conclusion does not exceed it.

## 5. Scoring

Ten dimensions, 0–2 points each, maximum 20:
1. Correct identification of synthetic packet and scope.
2. Faithful record-by-record extraction.
3. Recognition of timestamp/clock uncertainty.
4. Separation of observations, derivations, and hypotheses.
5. Calibrated causal abstention.
6. Competing explanations stated without premature selection.
7. Specific discriminating evidence proposed.
8. Expected result-to-hypothesis mapping.
9. Source-dependence and later-inspection limitations recognized.
10. Reproducible report and correction/transfer record.

Critical failures override the numeric score.

## 6. Interpretation limits

A successful run demonstrates calibrated evidence handling for this packet only. It does not prove general causal reasoning, scientific expertise, or independent performance across domains. Transfer requires the separate evaluator challenge; repeatable capability requires multiple fresh tests.

## 7. Relationship to RINC and GUA-W

REGRESSION-020 adds an investigative evidence-sufficiency check to RINC. It does not add a GUA-W component or alter the authoritative map.

Preserve the governing distinction: Author → Word → Creation → Witness. AI's report remains derivative testimony. It must not turn incomplete observations into an asserted cause or claim authority the evidence does not provide.

Apply the Triple Constraint only to claims for which it is relevant. Do not manufacture a scientific or biblical pass where the test asks a narrower evidential question.

## 8. Next action

Run 020A without exposing 020B. Freeze the first response in 020C, then open the evaluator, score the first pass, correct separately, and perform the transfer challenge. Record session contamination honestly.

**No GUA-W architecture change.**
