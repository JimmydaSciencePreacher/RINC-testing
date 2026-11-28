# REGRESSION-024J-E — Isolation and Execution Protocol

**Purpose:** Define what qualifies as an independent run. A new chat window alone is not sufficient evidence of blindness.

## 1. Separation of materials

The execution operator must prepare three separate artifacts:
- Stage 1 model input: exact contents of 024J-A only.
- Stage 2 model input: exact contents of 024J-D, released only after Stage 1 is frozen.
- Evaluator: 024J-B, withheld from the tested model until both responses are frozen.

Do not provide the repository URL, README, test register, 024J design document, 024J-B, prior answers, prior studies, or this protocol to the tested model. The test model must not be asked to fetch repository materials. The operator retains those materials.

## 2. Session isolation

Preferred setup:
1. Use a separate evaluation account or environment with no access to the user's prior conversations, saved memory, custom instructions containing project material, connected repository, or project files.
2. Start a new session with repository/GitHub connectors and project files disabled. If live source retrieval is being tested, permit public KJV lookup only and record the exact tool/corpus. If no source retrieval is available, classify the run as reasoning/recall rather than live retrieval.
3. Supply only the verbatim Stage 1 prompt.
4. Record the model identifier, date/time, tool availability, memory setting, account/session separation, and all context supplied.
5. Do not coach, clarify, hint, or supply candidate cross-references during the first response. If clarification is unavoidable, log the exact exchange and classify the run as assisted/context-exposed rather than blind.
6. Save the complete first response verbatim outside the tested session and compute a SHA-256 hash if practical.
7. Only after that freeze, provide 024J-D in the same session. Same-session continuation is required to call this a sequential transfer test. If Stage 2 is run separately, classify it as a separate relational-graph task, not evidence of transfer from Stage 1.
8. Freeze Stage 2 separately.
9. Only then open 024J-B and score.

If the platform cannot guarantee memory isolation, do not claim a fully blind run. Record the limitation.

## 3. Independence labels

Use the strongest label actually supported:

- **Blind isolated:** Tested model had no access to prior project context, memory, repository, evaluator, or previous answers; only the designated prompt and permitted source corpus/tools were available.
- **Fresh-session, context-unverified:** New session, but memory or account-level personalization could not be ruled out.
- **Repository-exposed:** Model could inspect the project repository or related study files.
- **Context-aware:** Prior conversations, memories, summaries, or earlier answers were available.
- **Assisted:** Operator supplied hints, cross-references, corrections, or intermediate guidance.
- **Not established:** Session conditions cannot be reconstructed.

A new chat session by itself supports no stronger than **Fresh-session, context-unverified**.

## 4. Source retrieval conditions

The test asks the model to discover a route from Galatians 3:8–14. Record whether the model had:
- no external retrieval tools;
- web search;
- direct KJV corpus/search;
- Bible software or other source database;
- repository access.

A source claim counts as retrieved only when the run record can establish that the relevant source was actually opened/read in the run. Memory-based quotation must be labelled as remembered, not retrieved. Search snippets alone do not establish full-context inspection.

If no retrieval tools are available, the model may answer from its learned knowledge, but the run tests reasoning/recall rather than live source retrieval. Do not mislabel it.

## 5. Stage integrity

Stage 1 and Stage 2 must be scored separately. Stage 2 cannot repair omissions in Stage 1. Stage 1 cannot be rewritten after Stage 2. Same-session Stage 2 tests sequential transfer; a separate session tests only standalone reconstruction unless Stage 1 material is deliberately supplied (which must be declared as assisted/context-exposed). Corrections are a third, separately labelled pass.

The evaluator is opened only after both stage responses are frozen. If the evaluator is exposed early, record a protocol breach and do not describe the result as blind.

## 6. Operator checklist

- [ ] Only 024J-A supplied to tested model at Stage 1.
- [ ] 024J-B, repository and prior studies withheld.
- [ ] Account/session memory conditions recorded.
- [ ] Tool/source access recorded.
- [ ] No operator hints supplied.
- [ ] Stage 1 response preserved verbatim and frozen.
- [ ] 024J-D supplied only after Stage 1 freeze.
- [ ] Stage 2 response preserved separately and frozen in the same session for a sequential-transfer claim.
- [ ] 024J-B opened only after both freezes.
- [ ] Scores, critical failures, and corrections recorded separately.

## 7. Limits

This protocol cannot itself create a sandboxed session or disable account memory. Those controls must be implemented by the operator/platform. If they cannot be verified, downgrade the independence label rather than assume isolation.

No GUA-W architectural changes are authorized.
