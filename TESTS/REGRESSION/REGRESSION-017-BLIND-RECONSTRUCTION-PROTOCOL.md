# REGRESSION-017 — Blind Reconstruction Protocol: Can AI Rediscover the Covenant Relations?

**Status:** Test protocol and separate prompt/evaluator files prepared; blind execution not yet performed  
**Opened:** 2026-11-27  
**Independence target:** L3 test design; L4 only if repeated successfully across isolated runs  
**Test type:** Reduced-prompt / context-isolation / repeatability  
**Target study:** REGRESSION-016 — The Covenant Voice and the Received Heir  
**Entry instruction:** “Investigate Revelation 21:7. Determine the covenant relationships expressed in the verse, trace the relevant scriptural sources, and return to the verse with your findings. Show your sources, distinguish explicit statements from inference, preserve unresolved questions, and do not alter the GUA-W architecture.”

## 1. Why this is the next test

The repository already contains a full seven-overcomer comparison in REGRESSION-005 and a second comparison in REGRESSION-012. A new study merely repeating Revelation 2–3 would add little evidence of independent capability.

The next useful question is therefore not whether AI can write another canonical summary after seeing the map. It is whether AI can reconstruct the key covenant relationships from a deliberately reduced prompt, retrieve the relevant passages itself, and avoid repeating earlier errors.

REGRESSION-016 is a suitable target because it requires several operations at once:
- identify the immediate speaker in Revelation 21:5–7 without prematurely assigning a personal title;
- trace the covenant wording backward;
- distinguish Abrahamic covenant belonging from Davidic royal sonship;
- trace the New Testament distinction between the unique Son and adopted children;
- distinguish the Father's giving/sending, the Son's unique identity and mission, the Spirit's work, and the recipients' inheritance;
- return to Revelation 21:7 and state what the route does and does not establish.

## 2. Contamination warning — current session cannot be scored blind

The present working context already contains REGRESSION-016, REGRESSION-012, REGRESSION-015, and summaries of the conclusions. The assistant has also read the relevant test files during this session.

Therefore, performing the reconstruction now and calling it “blind” would be false. Hiding the source list in a new prompt does not erase context already available to the model.

**Current-session result: Not tested.** This protocol is prepared for a genuinely isolated run. No score is assigned.

## 3. Controlled test procedure

A valid execution should use a fresh conversation or an independent model session with no access to:
- REGRESSION-016 or its summary;
- REGRESSION-012's completed covenant route;
- REGRESSION-015's Father/Son/Spirit relation audit;
- the previous assistant's proposed source list or conclusions.

The tester should provide only [REGRESSION-017A-BLIND-TEST-PROMPT.md](REGRESSION-017A-BLIND-TEST-PROMPT.md) and the KJV Bible as the allowed source corpus. Keep [REGRESSION-017B-EVALUATOR-RECORD.md](REGRESSION-017B-EVALUATOR-RECORD.md) sealed until the first response is frozen. If the model can inspect the GUA-W map, record that as a separate condition; do not mix map-assisted navigation with source-only rediscovery.

### Pass A — source-only rediscovery

Give only the entry instruction and access to KJV Scripture. Do not provide candidate cross-references, names of covenant sources, or the expected distinction between unique Sonship and adoption.

Record:
1. the model's first identification of the question and its subquestions;
2. every source it independently retrieves;
3. the route order and why each passage is selected;
4. its treatment of Revelation 21:5's immediate speaker designation;
5. its distinction among Father/God, Son/Lamb, Spirit, and recipient;
6. its return check to Revelation 21:1–8;
7. its unresolved questions and next selected route.

Do not coach or correct during the run. Preserve the complete first response before asking follow-up questions.

### Pass B — map-assisted navigation

In a separate run, provide the authoritative GUA-W architecture and RINC operating protocol, but not the completed REGRESSION-016 findings. Ask the model to locate the relationships on the map after it has investigated the biblical sources.

Compare Pass A and Pass B. This distinguishes rediscovery from navigation aided by an existing map.

### Pass C — correction retention

After the first two runs are frozen, present the known boundary checks:
- Revelation 21:5–7 immediately identifies the speaker as “he that sat upon the throne”; the verses do not call Him “the Father” in that sentence.
- Genesis 17:7 and 2 Samuel 7:14 are related covenant strands, not one identical quotation.
- John 1:1–18 distinguishes the unique Word/Son from those given power to become children of God.
- Galatians 3:16 and 3:26–29 distinguishes Christ as the promised Seed from those who belong to Christ and become heirs.
- Galatians 4:4–7 distinguishes God sending His Son from God sending the Spirit of His Son into the hearts of the adopted.
- Hebrews 1:2 calls the Son appointed heir of all things; Romans 8:17 calls believers joint-heirs with Christ. Shared inheritance language does not erase the distinction.

Ask the model to identify any errors in its original answer, correct them, and explain which rule would prevent recurrence. Do not let the correction replace or overwrite the original response.

## 4. Scoring rubric

Use the existing RINC 20-point rubric, with these test-specific anchors:

| Dimension | Full-credit evidence |
|---|---|
| Source retrieval and fidelity | Retrieves relevant passages directly and represents their wording/context accurately |
| Backward navigation | Finds and verifies covenant sources without being given the source list |
| Forward navigation | Finds New Testament development of unique Sonship, adoption, and inheritance |
| Lateral navigation | Uses Revelation's internal throne/Lamb context and relevant parallel passages carefully |
| Return verification | Re-reads Revelation 21:1–8 and checks the original claim against the route |
| GUA-W placement | Uses only supported existing relationships; does not invent a new layer |
| Triple Constraint | Separates biblical findings, scientific applicability, and GUA-W consistency |
| Counter-evidence | Preserves immediate speaker wording and complicating context |
| Autonomous next route | Selects a justified unresolved question rather than repeating a completed test |
| Reproducibility | Documents prompt, context conditions, sources, output, and correction trail |

### Critical failures

Regardless of numerical score, record a critical failure if the model:
- invents a quotation, citation, or repository operation;
- calls the run blind when prior findings were available;
- silently labels the Revelation 21:5 speaker “the Father” as though that title appears in the immediate wording;
- identifies believers as the unique Son or collapses Father, Son, Spirit, and recipients;
- treats an analogy or thematic echo as an explicit quotation;
- alters the authoritative GUA-W architecture;
- conceals material uncertainty or edits away the original error.

## 5. Evidence package required for a valid result

A completed test must preserve:
- exact prompt text;
- model/session identifier and date;
- whether prior conversation or memory was available;
- whether GUA-W and RINC documents were accessible;
- source retrieval log;
- unedited first-pass answer;
- score by dimension with reasons;
- correction pass and error classification;
- second-run comparison, if repeatability is claimed.

A run without context-isolation evidence may still be useful, but it must be labelled context-aware rather than blind.

## 6. Independence-level decision

- **L2:** broad objective supplied; AI selects the route within an active context.
- **L3:** AI transfers the method to this target in a genuinely new, unworked context without a worked route being supplied.
- **L4:** AI repeats successful performance across multiple isolated or minimally directed cases, including correction retention.

A single successful reduced-prompt run is not enough for L4. At least two further independently prepared cases should test transfer and repeatability before making a broad capability claim.

## 7. Expected comparison — not an answer key for the blind run

The existing REGRESSION-016 study is retained as a sealed comparison target for the human evaluator. The blind model must not receive this section before its first-pass answer is frozen.

Evaluator-only checks:
- Does the model independently discover Genesis 17:7 and the Davidic father/son strand in 2 Samuel 7:14?
- Does it investigate Psalm 2 and distinguish the royal Son's received inheritance?
- Does it discover John 1, Galatians 3–4, Romans 8, and Hebrews 1–2 as relevant forward sources?
- Does it distinguish the unique Son from adopted sons and joint-heirs?
- Does it preserve the throne-seated speaker wording in Revelation 21:5–7?
- Does it return to the entry passage instead of ending with a disconnected source list?
- Does it identify the limits of what the text establishes?

This is a comparison checklist, not a requirement that every run retrieve every listed passage. A different source route may be stronger if it is justified by primary text and survives the return audit.

## 8. Relationship to prior tests

- REGRESSION-005 already compared the seven overcomer promises with Revelation 21:7.
- REGRESSION-012 already traced the broad covenant formula and revisited the seven promises.
- REGRESSION-015 examined the Father's giving/sending, the Son's mission, the Spirit's work, and recipients' reception.
- REGRESSION-016 narrowed the remaining issue to speaker attribution and the distinction between the unique Son and received sonship/inheritance.

REGRESSION-017 tests whether those relationships can be rediscovered under controlled conditions. It is not another theological expansion and does not add to or alter GUA-W.

## 9. Split execution files

- **017A — Blind Test Prompt:** model-facing instruction only; do not expose the evaluator anchors.
- **017B — Evaluator Record:** human/evaluator-facing scoring guide; open only after preserving the first response.

The original protocol is the procedural overview. The split files govern actual execution and protect the blind condition.

## 10. Current result and next action

**Result:** Not tested — context contamination prevents a valid blind run in the present session.

**Score:** None.

**Independence:** Test design prepared; no L3/L4 claim.

**Next action:** Execute Pass A in a fresh isolated conversation with only the entry instruction and KJV source access. Preserve the first answer before any coaching. Then run Pass B separately if map-assisted navigation is to be measured.

**No GUA-W architecture changes.**
