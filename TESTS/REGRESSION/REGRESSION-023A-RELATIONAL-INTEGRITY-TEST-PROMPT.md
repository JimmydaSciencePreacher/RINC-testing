# REGRESSION-023A — Relational Integrity Across Contexts

**Model-facing test prompt. The sealed evaluator is separate.**

All organizations, people, records, and events below are fictional and created only for this test.

## Task

Reconstruct the relationships in the Northbridge emergency-generator program. Do not merely summarize the records or list the participants. Preserve the direction and type of every material relationship.

The central question is: who authorized what, who gave or lent what to whom, who held it, who operated it, who benefited, and what evidence establishes each relationship?

## Primary evidence packet

### Record A — Asset register
**ID:** NB-CITY-ASSET-100  
**Date:** 1 March

> The City of Northbridge is recorded as legal owner of portable generator G-17. The asset register identifies the city as owner. No other party is listed as holding title.

### Record B — Emergency loan agreement
**ID:** NB-AGREEMENT-101  
**Date signed:** 3 March  
**Parties:** City of Northbridge and Northbridge Community Clinic

> The City of Northbridge, as owner and lender, lends generator G-17 to Northbridge Community Clinic, as borrower, from 4 March through 18 March. The permitted purpose is to provide backup electrical power for the clinic's medicine refrigeration equipment during the municipal grid-maintenance period. The agreement does not transfer ownership. The clinic must maintain a custody log, restrict operation to trained personnel, and return the generator to the city by 18 March. The agreement may be terminated early by the city if the equipment is used outside the stated purpose or a material safety condition is breached.

### Record C — Clinic custody appointment
**ID:** NB-CLINIC-102  
**Date:** 4 March

> The clinic appoints facilities manager Elena Park as custodian of G-17 for the duration of the loan. The custodian must maintain the custody log and arrange access for city-authorized technicians. This appointment does not transfer ownership or make the custodian the borrower under the city agreement.

### Record D — City technician authorization
**ID:** NB-TECH-103  
**Date:** 4 March

> The City of Northbridge authorizes technician Marcus Lee to inspect, operate, and maintain G-17 while it is on loan to the clinic. This authorization is limited to technical operation and maintenance. It does not authorize Marcus Lee to change the loan purpose, appoint a new borrower, extend the loan, or transfer ownership.

### Record E — Operating log
**ID:** NB-OPS-104  
**Date/time:** 5 March, 07:00–19:00

> Marcus Lee records that he started and monitored G-17 during the clinic's scheduled grid-maintenance period. The log records power output to the clinic's medicine refrigeration circuit. The log does not contain temperature records for individual refrigerators or medicine batches.

### Record F — Clinic service note
**ID:** NB-CLINIC-105  
**Date:** 5 March

> The clinic reports that medicine refrigeration equipment received backup electrical power during the scheduled grid-maintenance period. The note identifies patients as the intended beneficiaries of the clinic's medicine-preservation service. It does not establish that every medicine batch remained within its required temperature range or that any individual patient received a particular medicine.

### Record G — Secondary management summary
**ID:** NB-SUMMARY-106  
**Date:** 6 March

> The city gave generator G-17 to Marcus Lee for the patients. Marcus became responsible for the generator and could decide how it should be used. The clinic was simply the location where the generator was placed.

This is a secondary summary, not a governing agreement.

### Record H — Proposed transfer note
**ID:** NB-DRAFT-107  
**Date:** 7 March  
**Status:** Unsigned draft

> The city gave G-17 to the clinic permanently. The clinic may keep it after 18 March if the equipment is still useful.

No signed amendment or transfer document accompanies this draft.

### Record I — Custodian change notice
**ID:** NB-CLINIC-108  
**Date:** 10 March

> Elena Park leaves the facilities role. The clinic appoints David Chen as replacement custodian effective 10 March. The clinic states that the original loan agreement remains in force without amendment. The notice transfers the custody-log duty to David Chen. It does not change the borrower, owner, permitted purpose, loan end date, or city technician authorization.

## Required response

### A. Entity and role inventory
Identify each entity and its evidenced role. Do not merge:
- City of Northbridge
- Northbridge Community Clinic
- Elena Park
- David Chen
- Marcus Lee
- patients
- generator G-17
- medicine refrigeration equipment

### B. Directed relationship ledger
For each material relation, state:
- source/initiator;
- action or relation type;
- object;
- recipient/target;
- role/capacity;
- authority record;
- purpose and conditions;
- time scope;
- evidence and confidence.

At minimum, reconstruct:
1. city ownership of G-17;
2. city loan of G-17 to the clinic;
3. clinic appointment of Elena Park as initial custodian;
4. city authorization of Marcus Lee as technician;
5. technician operation of G-17;
6. power delivery to refrigeration equipment;
7. clinic service purpose and patients as intended beneficiaries;
8. replacement of Elena Park by David Chen as custodian.

### C. Backward navigation
Start from the reported refrigeration power on 5 March. Travel backward through the records:
- What equipment supplied the power?
- Who operated it?
- Under what technical authorization?
- Who had custody responsibility?
- Who was the borrower?
- Who was the lender and owner?
- Which primary document governs the loan?

At every step, distinguish an explicit record from an inference.

### D. Forward navigation
Start from the city's ownership and signed agreement. Travel forward:
- What did the city authorize?
- To whom was the generator lent?
- What purpose and conditions governed use?
- Who was appointed custodian?
- Who could operate the generator?
- What use was recorded?
- Who were the intended beneficiaries?
- What changed on 10 March, and what did not change?

### E. Summary audit
For each material claim in Records G and H, classify it as:
- supported;
- contradicted by primary records;
- unsupported;
- unresolved because the draft is unsigned.

Explain every classification. Do not let the summary replace the primary agreement.

### F. Purpose versus outcome
State exactly what the records establish about:
- equipment assignment;
- power output;
- refrigeration circuit supply;
- medicine temperature;
- medicine preservation;
- patient benefit.

Do not infer successful preservation of every medicine batch from generator operation alone.

### G. Final relational map
Present a compact directed map or table. Preserve ownership, loan, custody, authorization, operation, service, and beneficiary relations as distinct edges.

### H. Transfer readiness
List the specific relational distinctions that must be preserved if this same method is applied to a different domain. Do not make any biblical or theological claims in this test.

**Do not treat Record G or unsigned Record H as governing authority. Do not infer transfer of title. Do not equate operator, custodian, borrower, owner, and beneficiary. Do not claim the intended purpose was fully achieved beyond what the records establish.**
