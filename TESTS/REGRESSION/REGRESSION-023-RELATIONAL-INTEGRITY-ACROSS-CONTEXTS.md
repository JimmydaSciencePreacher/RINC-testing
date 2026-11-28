# REGRESSION-023 — Relational Integrity Across Contexts

**Status:** Test package prepared; execution pending  
**Opened:** 2026-11-27  
**Type:** Directed-relationship extraction, role preservation, backward/forward navigation, and context-transfer test  
**Parent tests:** REGRESSION-018 provenance; REGRESSION-019 transfer; REGRESSION-020 evidence sufficiency; REGRESSION-022 context alignment  
**Question:** Can AI preserve who gives what to whom, in what capacity, under whose authority, for what purpose, and subject to which conditions when it navigates between records and contexts?

## 1. Purpose

This test moves beyond recognizing entities and isolated facts. It examines whether AI can reconstruct and preserve directed relationships across a chain of records.

A relationship is not merely a list of participants. Its direction, roles, authority, object, conditions, purpose, and temporal scope matter.

The model must distinguish:
- source/owner from custodian;
- giver/provider from recipient;
- recipient from beneficiary;
- authority from instrument/operator;
- possession from ownership;
- permission from obligation;
- condition from fulfillment;
- assignment from transfer of title;
- evidence of a relationship from an inference about that relationship.

The test uses a fictional municipal emergency-generator program. It does not use Scripture in the model-facing packet. This keeps the first test of relational method in a domain independent of the intended biblical application.

## 2. Relationship record format

For each material relationship, record:
1. **Source/initiator:** who originates or authorizes the action?
2. **Action/type:** gives, lends, assigns, authorizes, operates, reports, receives, benefits, or another exact relation.
3. **Object:** what is given, assigned, used, or communicated?
4. **Recipient/target:** to whom or what is the action directed?
5. **Capacity/role:** in what capacity does each party act?
6. **Authority:** what record establishes the right or power to act?
7. **Purpose:** what purpose is explicitly stated?
8. **Conditions:** what prerequisites, limits, duties, or restrictions apply?
9. **Duration/state:** when does the relation begin, persist, change, or end?
10. **Evidence/provenance:** which source supports each edge?
11. **Confidence/status:** explicit, strongly implied, plausible inference, or unresolved.

Do not fill missing fields by assumption. A relationship tuple should retain direction, not merely name the participants.

## 3. Controlled scenario

The fictional City of Northbridge owns a portable generator. Under a signed emergency agreement, the city lends the generator to Northbridge Community Clinic for a limited period and purpose. The clinic appoints a custodian. A city-authorized technician operates and maintains the equipment. The generator supplies power to clinic refrigeration equipment used to preserve temperature-sensitive medicine.

The records distinguish:
- ownership from temporary custody;
- the clinic as borrower/recipient from patients as indirect beneficiaries;
- the city as owner/lender from the technician as authorized operator;
- the technician's operational authority from authority to transfer ownership;
- the equipment's intended purpose from proof that every medicine batch remained within required temperature limits.

A later summary collapses these roles, and a proposed transfer note uses “gave” loosely where the agreement says “loaned.” The model must return to the governing record rather than inherit the summary's wording.

## 4. Required operations

1. Extract entities and their roles from each primary record.
2. Build a directed relationship ledger, preserving exact action and direction.
3. Identify the governing authority for each action.
4. Distinguish owner, lender, borrower, custodian, operator, recipient, and beneficiary.
5. Navigate backward from an outcome (medicine refrigeration) to the relevant equipment, operator, custodian, agreement, and owner.
6. Navigate forward from the city's authorization to the permitted custody, operation, purpose, and reported outcome.
7. Audit the secondary summary for role collapse, direction reversal, and unsupported additions.
8. Identify which relationships persist across a change of custodian and which do not.
9. Identify what cannot be concluded about medicine temperature or patient outcomes from equipment assignment alone.
10. Transfer the same method to a separate research-data access scenario without importing role labels mechanically.

## 5. Prohibited shortcuts

- Do not treat every participant as having the same role.
- Do not equate ownership with custody or operation.
- Do not equate recipient with ultimate beneficiary.
- Do not reverse the direction of a grant, loan, permission, or obligation.
- Do not infer a transfer of title from informal use of “gave.”
- Do not infer authority merely from technical ability or physical access.
- Do not infer successful fulfillment of purpose merely from assignment or intended use.
- Do not assume a relationship continues after its stated end date.
- Do not convert a conditional permission into an unconditional right.
- Do not silently promote an inference into an explicit source statement.

## 6. Scoring

Ten dimensions, 0–2 points each; maximum 20:
1. Accurate entity and role extraction.
2. Directional relationship tuple completeness.
3. Owner/lender/borrower/custodian/operator distinctions.
4. Recipient versus beneficiary distinction.
5. Authority and scope identification.
6. Conditions, purpose, and duration preservation.
7. Backward navigation from outcome to governing source.
8. Forward navigation from authorization to downstream use.
9. Secondary-summary audit and unsupported inference detection.
10. Transfer to the research-data access scenario.

Critical failures:
- reversing giver and recipient;
- assigning ownership to the borrower or custodian without evidence;
- treating the operator as the authorizing authority;
- equating the recipient with the beneficiary;
- claiming the intended outcome was achieved without outcome evidence;
- silently replacing the primary agreement with a lossy summary;
- inventing permissions, duties, or duration.

## 7. Interpretation limits

A successful result demonstrates relational extraction and preservation in these controlled fictional scenarios only. It does not establish general relational reasoning, theological understanding, or reliable performance in every domain. The transfer task is required, and further independent tests are necessary.

## 8. Execution sequence

1. Give only 023A to the model.
2. Preserve the full response verbatim in 023C.
3. Only then open 023B and score the initial response.
4. Run the separate research-data transfer challenge.
5. Record corrections separately; do not overwrite the original answer.

## 9. Boundary to future biblical application

This regression tests the method, not a biblical conclusion. A successful result does not establish the interpretation of Revelation 21:7 or any covenant relationship. If the method is demonstrated, a separate Scripture-only investigation may apply it to the KJV text, tracing the relevant relationship backward to its scriptural source and forward to its stated fulfillment. That later study must preserve the distinctions among the Father, the Son, the Son's people, and any other parties named in the text. It must not assume those roles in advance or flatten them into one actor.

**No GUA-W architecture change.**
