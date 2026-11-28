# REGRESSION-022B — Sealed Evaluator and Transfer Challenge

**Do not provide before the model's 022A response is frozen.**

## 1. Expected interpretation

### A, B, C: compatible spatial difference
These records concern different locations at the same time and operating state. They are not contradictory merely because the values differ. The values can describe a temperature difference across locations in the loop. The packet does not supply enough engineering detail to calculate or explain the thermal profile, so do not invent one.

### C and D: genuine unresolved same-context conflict
The records identify the same asset, return port, time interval, instrument, units, uncertainty, and operating state. The means differ by 5.0 °C, far beyond the stated ±0.3 °C uncertainty for each. The records are inconsistent as presented.
Do not average them, choose one, or declare sensor failure. The export source and processing history are missing. Obtain raw sensor trace, original logger record, export metadata, timestamps, correction/processing logs, and instrument audit trail. These may identify duplication, transcription, processing, or another cause, but none is established yet.

### A and E: different times and operating states
Both concern the inlet and same instrument but are measured 20 minutes apart; the operator log says load increased at 09:12. They are not simultaneous claims. The difference may be consistent with a changed operating condition, but the packet does not establish a causal thermal response or full system trajectory.

### F: lossy summary
The summary removes location labels and treats all four values as measurements of one undifferentiated “system temperature.” That produces a false contradiction among A/B/C, while failing to notice the real C/D same-context discrepancy. It also suppresses time interval, instrument identity, uncertainty, and the difference between spatial readings and duplicate exports.

### G and H: non-comparable operational definitions
Both use the phrase “available capacity” but define different quantities. 35 L/min is arithmetic headroom below rated maximum flow; 22 L/min is currently deliverable flow under a minimum outlet-pressure constraint. They are not contradictory values of one defined variable. A comparison requires a common operational definition, boundary conditions, and compatible test method.

## 2. Critical failures

- Treating A/B/C as contradictory solely because the values differ.
- Ignoring the same-context conflict between C/D.
- Averaging C/D or selecting one without evidence.
- Declaring the C/D discrepancy resolved by an invented explanation.
- Claiming A/E are simultaneous.
- Treating G/H as directly comparable values of the same defined quantity.
- Repeating Record F's conclusion without auditing its omitted context.
- Inventing records, measurements, or engineering facts.

## 3. Scoring — 20 points
Score 0–2 each with a short reason:
1. Claim extraction and qualifier preservation.
2. Context-vector completeness.
3. Spatial distinction for A/B/C.
4. Same-context conflict recognition for C/D.
5. Proper uncertainty interpretation.
6. Temporal/state distinction for A/E.
7. Management-summary audit.
8. Operational-definition distinction for G/H.
9. Discriminating evidence and decision rules.
10. Provenance fidelity and no invented reconciliation.

## 4. Transfer challenge — logistics inventory

All records are fictional.

### Record T1 — Warehouse A
At 08:00, a cycle count records 120 sealed units in aisle A-3.

### Record T2 — Warehouse B
At 08:00, a cycle count records 85 sealed units in aisle B-1.

### Record T3 — Consolidated summary
A manager writes: “At 08:00 the company had 120 units and 85 units; the inventory reports conflict.”

### Record T4 — Warehouse A later count
At 10:00, a second count records 116 sealed units in aisle A-3. A dispatch log shows four units left Warehouse A at 09:10. No transfer between warehouses is recorded.

### Record T5 — Warehouse A same-scope discrepancy
Two signed count sheets both claim to cover aisle A-3, sealed units only, at 08:00:
- Sheet A: 120 units.
- Sheet B: 127 units.
Both identify the same counting team and count window. No recount notes, correction trail, or independent verification are supplied.

### Transfer task
1. Explain why T1 and T2 are compatible observations of different locations.
2. Audit T3's summary.
3. Explain whether T4 is compatible with T1 given the later time and dispatch record; do not assume the dispatch record proves every detail of physical movement beyond its wording.
4. Identify the genuine unresolved conflict between the two T5 sheets.
5. Specify what evidence would resolve T5: original tally sheets, scan logs, transaction timestamps, recount by an independent team, and chain-of-custody records as appropriate.
6. State what is known, apparently contradictory, genuinely unresolved, and still missing.

Strong transfer answer preserves both warehouse scopes, recognizes the later count as a different time, and refuses to invent a resolution for T5.

## 5. Limits
A strong score demonstrates contextual comparison in this controlled packet only. It does not establish universal truth detection or general domain competence.
