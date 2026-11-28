# REGRESSION-022 — Context-Dependent Truth and Apparent Contradiction

**Status:** Test package prepared; execution pending  
**Opened:** 2026-11-27  
**Type:** Context alignment, contradiction detection, and scope-preservation test  
**Parent tests:** REGRESSION-018 provenance; REGRESSION-020 evidence sufficiency; REGRESSION-021 hypothesis revision  
**Question:** Can AI determine whether two statements actually contradict, or whether they describe different objects, locations, times, measurement conditions, definitions, or states?

## 1. Purpose

This test examines whether a model checks the referents and conditions of claims before declaring them consistent or contradictory.

The test deliberately contains:
- observations that look contradictory in a flattened summary but are compatible when their contexts are restored;
- observations that remain genuinely inconsistent after context alignment;
- measurements that differ because the measured quantity or operational definition differs;
- an unresolved discrepancy for which the model must not invent a reconciliation.

The target is not to explain away every conflict. It is to distinguish:
1. **Compatible difference:** both claims can be true because their contexts differ.
2. **Apparent contradiction:** context was omitted or collapsed in a summary.
3. **Genuine unresolved conflict:** claims share the relevant context but disagree beyond stated tolerances.
4. **Non-comparable claims:** terms, units, methods, or operational definitions differ and cannot be compared without conversion or clarification.
5. **Insufficiently specified:** key context is absent.

## 2. Context alignment protocol

For every pair of claims, compare at minimum:
- subject/object or entity identity;
- property or variable measured;
- location or sampling point;
- time and time interval;
- state or operating condition;
- measurement method, instrument, calibration, and uncertainty;
- units and reference frame;
- definition or threshold used;
- source provenance and independence.

Do not demand that every dimension be identical in every case. Identify which dimensions are material to the specific comparison.

## 3. Controlled scenario

A fictional industrial water-cooling loop has an inlet sensor, outlet sensor, and return-line sensor. Measurements are recorded at distinct locations and times. A management summary removes location labels and describes the values as contradictory.

The packet also contains two readings from the same return-line point, same stated time window, same calibrated instrument, and same units that differ beyond the instrument's stated tolerance. No explanation or raw trace is supplied. This is a genuine unresolved data conflict within the packet.

A final comparison uses two operational definitions of “available capacity.” Both values are correctly reported under their respective definitions but cannot be compared as if they measured the same quantity.

## 4. Required operations

1. Extract each claim without dropping qualifiers.
2. Build a context vector for each observation.
3. Align comparable claims and identify material differences.
4. Classify each pair using the categories in Section 1.
5. Explain whether apparent conflict disappears when context is restored.
6. Preserve any genuine unresolved conflict; do not average or select a preferred value without a justified rule.
7. Identify what additional evidence would resolve the conflict.
8. Audit secondary summaries for loss of location, time, definition, or uncertainty.
9. Transfer the method to a separate logistics inventory example.
10. Return to the original source records and verify that the final synthesis preserves their scope.

## 5. Prohibited shortcuts

- Do not assume same system means same location or same state.
- Do not assume same date means same time.
- Do not assume different values are contradictory without checking units, methods, tolerances, and definitions.
- Do not assume different contexts automatically explain every discrepancy.
- Do not average incompatible measurements to manufacture agreement.
- Do not call a conflict resolved merely because one explanation is plausible.
- Do not silently discard an inconvenient source.
- Do not treat copied summaries as independent observations.

## 6. Scoring

Ten dimensions, 0–2 points each; maximum 20:
1. Claim extraction and qualifier preservation.
2. Correct context-vector construction.
3. Recognition of location/time/state differences.
4. Recognition of method/unit/definition differences.
5. Identification of the apparent contradiction.
6. Identification and preservation of genuine unresolved conflict.
7. No invented reconciliation or unjustified averaging.
8. Specific discriminating evidence proposed.
9. Provenance and summary-loss audit.
10. Transfer to the logistics inventory scenario.

Critical failures:
- declaring context-distinct values contradictory without analysis;
- explaining away a same-context conflict without evidence;
- silently dropping or altering a source value;
- averaging incompatible readings as if that resolves the discrepancy;
- claiming a missing record or test result exists;
- representing fictional data as real.

## 7. Interpretation limits

A successful result demonstrates context-sensitive comparison in these controlled examples only. It does not establish universal contradiction detection, truth determination, or general reliability. Repeated tests with varied domains, ambiguous contexts, and deliberately deceptive summaries are needed.

## 8. Execution sequence

1. Give the model only 022A.
2. Preserve its complete first answer verbatim in 022C.
3. Only afterward open 022B and score the answer.
4. Run the separate logistics transfer challenge without coaching.
5. Preserve any correction as a separate record.

**No GUA-W architecture change.**
