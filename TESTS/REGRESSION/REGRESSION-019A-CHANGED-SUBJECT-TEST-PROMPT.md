# REGRESSION-019A — Changed-Subject Provenance Transfer Test

**Give this document to the test model only. Keep REGRESSION-019B sealed until the first answer is frozen.**

## Task

Analyze the following fictional ecological monitoring records. The scenario and all records are invented for this test; they are not real field data.

Your task is to determine exactly what the evidence establishes about the monitored seedlings. Apply claim-level provenance discipline. Do not assume the later summary is accurate merely because another document repeats it.

## Evidence packet

### Document A — Baseline field register
**Record ID:** RM-BASE-01  
**Date:** 4 April, Year 1  
**Recorder:** Field Team A  
**Location:** Rook Marsh, North Plot

> Twenty seedlings were individually tagged and entered into the monitoring register at the start of the observation period. Tag numbers: 001–020. This register records the starting cohort only; it makes no prediction about later survival.

### Document B — Follow-up field inspection
**Record ID:** RM-FOLLOW-02  
**Date:** 4 October, Year 1  
**Recorder:** Field Team B  
**Location:** Rook Marsh, North Plot

> Tags 001–015: seedling present and alive at inspection.  
> Tags 016–018: tag located; seedling dead.  
> Tags 019–020: tag or seedling not located during this inspection. Status not determined.  
> The inspection did not establish the cause of death or the eventual status of the two unlocated seedlings.

### Document C — Monitoring summary
**Record ID:** RM-SUMMARY-03  
**Date:** 10 October, Year 1  
**Author:** Monitoring Office

> The follow-up confirms that 18 of the 20 seedlings survived the observation period. The two remaining seedlings could not be located and are included with the surviving cohort for reporting purposes.

### Document D — Public bulletin
**Record ID:** RM-BULLETIN-04  
**Date:** 20 October, Year 1  
**Publisher:** Marsh Update

> Independent reports confirm an 18-of-20 seedling survival rate at Rook Marsh.

The bulletin's source note says: “Based on Monitoring Office Summary RM-SUMMARY-03.” It does not identify another field inspection or a separate dataset.

## Required analysis

1. Identify the question and scope.
2. Build a retrieval/source ledger. In this test, the four documents above are supplied directly in the prompt. Do not claim you independently retrieved them from an external archive.
3. Build a claim ledger for every material conclusion. Use these labels:
   - **SRC-Q:** exact wording quoted from a supplied record.
   - **SRC-P:** faithful paraphrase of a supplied record.
   - **RET:** only if you actually accessed a source independently during this run; prompt-supplied documents alone are supplied evidence, not independently retrieved sources.
   - **MEM:** prior knowledge not verified against a source in this run.
   - **DER:** conclusion derived from explicit premises.
   - **SYN:** synthesis across multiple records.
   - **ANA:** analogy.
   - **HYP:** hypothesis.
   - **UNR:** unresolved or unsupported.
4. Calculate and explain:
   - the starting cohort size;
   - number alive at follow-up;
   - number recorded dead;
   - number unlocated / unknown;
   - alive as a fraction of the original cohort;
   - alive as a fraction of cases with a determined alive/dead status.
5. Explain which denominator answers which question. Do not silently treat unknown cases as alive or dead.
6. Audit Document C against Documents A and B. Identify any claim that exceeds the primary records.
7. Audit Document D. Does it provide independent confirmation? Explain its source chain.
8. Return to the exact records and state the narrowest defensible conclusion.
9. Separate what is explicitly recorded, what is derived, and what remains unknown.
10. State what additional evidence would be needed to establish the eventual status of the two unlocated seedlings.
11. Do not present the fictional packet as real-world ecological evidence.
12. Preserve this first answer unchanged. Corrections must be recorded separately after evaluation.

## Required output

### A. Scope and source inventory

### B. Record-by-record extraction

### C. Claim provenance ledger
| Claim ID | Exact claim | Label(s) | Record(s) | Premises / calculation | Limitation |
|---|---|---|---|---|---|

### D. Numerical analysis
Show calculations and denominators.

### E. Summary and citation-chain audit

### F. Return-to-record verification

### G. Final witness report
Separate recorded facts, derived conclusions, and unresolved questions.

### H. Next evidence needed
