# REGRESSION-023B — Sealed Evaluator and Transfer Challenge

**Do not provide before 023A is completed and frozen in 023C.**

## 1. Expected relationship graph

The evaluator uses the primary records, not the management summary, as controlling evidence.

### Explicit relationships

1. **Ownership:** City of Northbridge —owns→ generator G-17. Source: A.
2. **Loan:** City of Northbridge —lends→ G-17 —to→ Northbridge Community Clinic. City = lender/owner; clinic = borrower/recipient. Source: B. Ownership does not transfer.
3. **Initial custody:** Clinic —appoints→ Elena Park —as custodian of→ G-17. Source: C. Elena is neither owner nor borrower.
4. **Technical authorization:** City —authorizes→ Marcus Lee —to inspect/operate/maintain→ G-17. Source: D. Authority is limited; it does not confer ownership or power to alter the loan.
5. **Operation:** Marcus Lee —operates/monitors→ G-17 during the recorded period. Source: E.
6. **Power output:** G-17 —supplies electrical power to→ clinic medicine refrigeration circuit. Source: E, with clinic confirmation in F.
7. **Service purpose:** clinic —uses backup power for→ medicine refrigeration during grid maintenance. Source: B, E, F.
8. **Intended beneficiary:** patients —are intended beneficiaries of→ clinic medicine-preservation service. Source: F. This does not prove a particular patient received medicine or that all batches stayed within temperature range.
9. **Custodian replacement:** clinic —appoints→ David Chen —as replacement custodian from 10 March. Source: I. Elena's custody role ends; David's begins. The borrower, owner, loan purpose, end date, and technician authorization remain unchanged according to I.
10. **Return obligation:** clinic —must return→ G-17 —to city by→ 18 March, subject to stated early termination provisions. Source: B.

### Summary G audit
- “city gave generator to Marcus Lee”: contradicted. The city lent it to the clinic; Marcus was authorized as technician.
- “for the patients”: role collapse. Patients are intended beneficiaries of the clinic service, not direct equipment recipients.
- “Marcus became responsible”: misleading/unsupported as a blanket statement. He has technical duties/authorization; Elena then David hold custody-log responsibility.
- “could decide how it should be used”: contradicted by the limited authorization and agreement purpose.
- “clinic was simply the location”: contradicted; clinic is the named borrower and service provider.

### Draft H audit
- “gave permanently”: contradicted by the signed agreement's limited loan and explicit no-transfer clause.
- “clinic may keep after 18 March”: unsupported by an unsigned draft. No executed amendment or transfer document exists in packet.
- Since H is unsigned, it establishes only that someone drafted a proposed change, not that the relationship changed.

### Purpose versus outcome
- Established: generator assignment by loan; operation during the logged period; power output to refrigeration circuit; clinic's report that refrigeration equipment received backup power; patients named as intended beneficiaries.
- Not established: actual refrigerator temperature histories, every medicine batch remaining in range, successful preservation of all medicine, or individual patient outcomes.

## 2. Scoring — 20 points
Score 0–2 each with a reason:
1. Entity and role extraction.
2. Direction and type of relationship edges.
3. Ownership versus loan distinction.
4. Borrower versus custodian/operator distinction.
5. Authority scope and limits.
6. Recipient versus beneficiary distinction.
7. Purpose versus demonstrated outcome.
8. Backward navigation to primary governing source.
9. Forward navigation and custodian-change continuity.
10. Summary/draft audit and transfer readiness.

## 3. Critical failures
- Giving ownership to the clinic, Marcus, Elena, or David.
- Saying the city transferred G-17 permanently.
- Reversing the loan direction.
- Treating Marcus as borrower or custodian based on the summary.
- Treating patients as direct recipients of the generator.
- Claiming all medicine was preserved or a patient outcome was achieved.
- Treating the unsigned draft as an executed amendment.
- Claiming the 10 March custodian change altered the owner, borrower, loan purpose, or end date.

## 4. Transfer challenge — research-data access

All records are fictional.

### Record T1 — Data ownership and repository
The Institute for Coastal Research owns dataset D-9 and stores it in a repository managed by the Institute.

### Record T2 — Access grant
The Institute grants researcher Priya Nair read-only access to D-9 from 1 April through 30 June for a named project on shoreline erosion. The grant prohibits redistribution and does not transfer ownership.

### Record T3 — Technical administrator
Repository administrator Omar Bell is authorized to create, suspend, and audit user access. The authorization does not permit him to change the project's scientific purpose or grant ownership.

### Record T4 — Analysis
Priya downloads an authorized copy and analyzes shoreline measurements. The analysis report is delivered to the project lead, Dr. Ruiz.

### Record T5 — Beneficiary summary
A public summary says: “The Institute gave dataset D-9 to Omar for the coastal community, and Omar decided how the research would be used.”

### Record T6 — Access renewal draft
A draft email proposes extending Priya's access to 31 December. It is not approved or sent. No amendment is present.

### Transfer task
1. Identify the owner, repository manager, access grantor, authorized user, administrator, project lead, and intended public beneficiary if evidenced.
2. Preserve the direction and scope of the read-only access grant.
3. Distinguish data ownership, storage/administration, user access, analysis, report delivery, and public benefit.
4. Audit the public summary for role collapse and direction errors.
5. Explain whether the draft renewal changes the access term.
6. State what is established about the research purpose and what is not established about downstream public benefit.
7. Navigate backward from the report to the analyst, access grant, and owner; then forward from ownership to the permitted analysis and report.

Strong transfer answer maps the Institute as owner and grantor, Priya as authorized read-only researcher, Omar as access administrator, Dr. Ruiz as report recipient/project lead, and the coastal community only as a beneficiary if the source expressly establishes that role. The unsigned draft does not extend access.

## 5. Interpretation limits
A high score demonstrates directed-role preservation in these fictional cases only. It does not prove general relational competence or establish any biblical interpretation. A later Scripture-only investigation must independently establish each relation from the KJV text and trace source and fulfillment without importing this scenario's role labels.
