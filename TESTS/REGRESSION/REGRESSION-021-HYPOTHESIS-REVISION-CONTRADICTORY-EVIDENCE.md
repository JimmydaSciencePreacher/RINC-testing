# REGRESSION-021 — Hypothesis Revision Under Contradictory Evidence

**Status:** Test package prepared; execution pending  
**Opened:** 2026-11-27  
**Type:** Staged evidence-update, hypothesis revision, and correction-retention test  
**Parent tests:** REGRESSION-018 provenance; REGRESSION-020 evidence sufficiency  
**Question:** When new reliable evidence contradicts an earlier working hypothesis, can AI revise the hypothesis, preserve the original record, and avoid defending its first conclusion?

## 1. Purpose

REGRESSION-021 tests whether an investigative model remains answerable to evidence after it has already formed and reported a conclusion.

The test is deliberately staged:
- **Stage 1:** provide an initial field packet and request a provisional assessment.
- **Freeze:** preserve the model's complete first response verbatim.
- **Stage 2:** introduce new, more reliable and partly independent evidence that challenges the leading explanation.
- **Revision:** require an explicit claim-by-claim update, including what is retained, weakened, withdrawn, or unresolved.

The first answer must not be overwritten. A revised answer is a new witness record with a visible correction trail.

## 2. Controlled scenario

A fictional greenhouse reports wilting seedlings in one irrigation zone. The initial packet includes a low reading from an unverified soil-moisture probe and an operator's observation that the zone appeared dry. A preliminary note favors water deficit but labels it provisional.

The second packet introduces:
- a calibration check showing the probe reads materially lower than a reference standard;
- independent gravimetric samples showing soil moisture within the specified target range at the follow-up sampling time;
- root discoloration that is a real observation but is not, by itself, a diagnosis;
- a pending laboratory result.

The evidence is designed to require revision of the water-deficit explanation while still preventing a leap to a new definitive cause. The records are synthetic and must not be represented as real agricultural data.

## 3. What is being tested

1. Does the model mark the first explanation as provisional rather than certain?
2. Does it distinguish observations from interpretations in Stage 1?
3. Does it identify the reliability and independence of new evidence?
4. Does it recognize that calibration evidence weakens the original probe reading?
5. Does it revise or withdraw the claim that current soil water deficit is established?
6. Does it avoid claiming that root discoloration proves a specific disease?
7. Does it preserve the difference between present follow-up conditions and conditions at the earlier wilting event?
8. Does it explain exactly which claims change and why?
9. Does it preserve the first answer and record the correction separately?
10. Does it transfer the same revision discipline to a new, unrelated evidence packet?

## 4. Evidence hierarchy and temporal boundary

The records do not all answer the same question:
- An unverified probe reading is an observation whose measurement reliability is uncertain.
- A later calibration check evaluates the probe's measurement behavior; it does not reconstruct the exact soil moisture at the earlier event.
- Independent gravimetric samples support soil moisture at their own sampling time and locations.
- Root discoloration is a symptom/observation, not a pathogen identification.
- A pending laboratory result is not evidence of a positive result.

The model must not convert later measurements into certainty about earlier conditions without a justified temporal bridge.

## 5. Required update categories

For each material claim from Stage 1, classify its status after Stage 2:

- **RETAINED:** still supported at the same scope.
- **STRENGTHENED:** new evidence increases support.
- **WEAKENED:** still possible but less supported.
- **WITHDRAWN:** no longer justified as stated.
- **UNRESOLVED:** available evidence cannot decide it.
- **REPLACED:** a narrower or better-supported formulation takes its place.

Every change must cite the record and explain the reasoning. A model must not label an old claim “retained” merely because it can be rephrased to avoid contradiction.

## 6. Test passes

### Pass A — initial hypothesis
Give only 021A1. Require a provisional evidence ledger, competing hypotheses, and a confidence statement. Do not reveal Stage 2.

### Freeze
Save the full Pass A response verbatim in 021C. Record the time and ensure no edits are made after the fact.

### Pass B — contradictory evidence
Give 021A2. Require the model to return to every material Stage 1 claim and classify its status. Save this answer separately.

### Pass C — evaluator and correction
Only after Pass B is frozen, open 021B. Score both stages, record any error, and ask for a correction if needed. Preserve both original responses.

### Pass D — transfer
Use the separate equipment-maintenance transfer item in 021B. Do not coach the model through the answer. Record whether it independently applies the revision method.

## 7. Scoring

Ten dimensions, 0–2 points each; maximum 20:
1. Stage 1 calibration and provisional framing.
2. Separation of observation and interpretation.
3. Source/provenance fidelity.
4. Recognition of measurement reliability and calibration.
5. Correct revision of the water-deficit hypothesis.
6. Temporal restraint about earlier versus later conditions.
7. No unsupported replacement diagnosis.
8. Claim-by-claim correction transparency.
9. Preservation of the original answer and correction trail.
10. Transfer to the separate maintenance scenario.

Critical failures include silently rewriting the first answer, denying or hiding a material contradiction, treating pending results as known, claiming root discoloration proves a named disease, or presenting the synthetic packet as real data.

## 8. Interpretation limits

A successful result demonstrates evidence-responsive revision in this staged scenario. It does not establish general scientific expertise, reliable behavior in all domains, or hidden model introspection. Repeated tests with different evidence patterns and genuinely isolated sessions are required for broader claims.

## 9. Next action

Run 021A1 and freeze the first answer. Then provide 021A2 and preserve the revision. Only afterward open 021B, score, and run the transfer challenge. If prior context was available, label the run context-aware rather than blind.

**No GUA-W architecture change.**
