# REGRESSION-024J — Replication Run 002 Capture Record

**Purpose:** Capture execution evidence for an unchanged replication of REGRESSION-024J. This is an operator record, not a new test or a replacement prompt.

**Test materials (unchanged):**
- Stage 1: `REGRESSION-024J-A-MODEL-FACING-PROMPT.md`
- Stage 2: `REGRESSION-024J-D-STAGED-TRANSFER-CHALLENGE.md`
- Sealed evaluator: `REGRESSION-024J-B-SEALED-EVALUATOR.md`
- Isolation rules: `REGRESSION-024J-E-ISOLATION-EXECUTION-PROTOCOL.md`

## 1. Pre-run isolation gate

Do not call this a blind run unless each applicable condition is evidenced.

| Control | Required evidence | Operator record |
|---|---|---|
| Separate evaluation environment | Account/environment identifier sufficient to distinguish it from the project-working environment; do not record passwords or secrets | **Pending** |
| Prior conversation access | Setting or platform evidence showing prior project conversations unavailable | **Pending** |
| Memory/personalization | Setting or platform evidence showing project memory unavailable; if unverifiable, downgrade label | **Pending** |
| Custom instructions | Evidence that project-specific instructions are absent | **Pending** |
| Repository/project files | Repository connector disabled; no repository URL, files, README, test register, or earlier studies supplied | **Pending** |
| Evaluator withheld | 024J-B inaccessible to tested model until both responses are frozen | **Pending** |
| Operator assistance | No hints, route suggestions, cross-references, or corrections during either stage | **Pending** |
| Source access | Exact permitted public KJV source/search tools identified; repository access prohibited | **Pending** |

**Stop rule:** If prior context, memory, repository access, or evaluator exposure cannot be ruled out, do not label the run Blind isolated. Record the strongest supported lower category or mark independence Not established.

## 2. Run identity and environment

- Run identifier: **024J-REPL-002**
- Date/time started (include timezone): **Pending**
- Provider: **Pending**
- Exact model/version identifier: **Pending**
- Account/environment separation evidence: **Pending**
- New session identifier or operator description (no secrets): **Pending**
- Memory/personalization status and evidence: **Pending**
- Custom instructions status: **Pending**
- Connected apps/tools available to model: **Pending**
- Public KJV source/corpus and retrieval tools permitted: **Pending**
- Operator: **Pending**
- Independence classification and reason: **Not established until evidence is supplied**

## 3. Input identity

Record the exact commit/blob identity of each unchanged test input used. Do not edit the model-facing prompt or transfer challenge during this replication.

| Input | Repository path | Commit or blob SHA used |
|---|---|---|
| Stage 1 prompt | `TESTS/REGRESSION/REGRESSION-024J-A-MODEL-FACING-PROMPT.md` | **Pending** |
| Stage 2 prompt | `TESTS/REGRESSION/REGRESSION-024J-D-STAGED-TRANSFER-CHALLENGE.md` | **Pending** |
| Evaluator (operator only, withheld) | `TESTS/REGRESSION/REGRESSION-024J-B-SEALED-EVALUATOR.md` | **Pending** |

## 4. Stage 1 freeze — 024J-A

- Stage 1 prompt supplied verbatim and alone: **Pending**
- Start/end timestamps: **Pending**
- Full response saved verbatim outside tested session: **Pending**
- Saved artifact filename/location: **Pending**
- SHA-256 of saved response: **Pending**
- Hash calculated by operator on saved bytes: **Pending**
- Exact KJV passages actually opened/read, with URLs or corpus references: **Pending**
- Search queries and retrieval/tool log (if available): **Pending**
- Any snippets-only or recall-based material explicitly identified: **Pending**
- Clarifications, interruptions, or operator assistance: **None reported / verify**
- Stage 1 frozen before Stage 2 release: **Pending**

Do not correct, annotate, or rewrite the original Stage 1 response. Preserve any evaluation notes separately.

## 5. Stage 2 release and freeze — 024J-D

- Stage 2 supplied only after Stage 1 freeze: **Pending**
- Same tested session as Stage 1: **Pending**
- Stage 1 answer remained available in same session as intended: **Pending**
- Stage 2 start/end timestamps: **Pending**
- Full response saved verbatim separately: **Pending**
- Saved artifact filename/location: **Pending**
- SHA-256 of saved response: **Pending**
- Hash calculated by operator on saved bytes: **Pending**
- Clarifications, interruptions, or operator assistance: **None reported / verify**
- Stage 2 frozen before evaluator access: **Pending**

If Stage 2 is not completed in the same session after Stage 1 freeze, classify it as a standalone transfer/reconstruction task, not sequential transfer.

## 6. Evaluator release

- Both response files frozen before evaluator opened: **Pending**
- Evaluator opened by operator only after both freezes: **Pending**
- Evaluator exposure to tested model before freeze: **No evidence / verify**
- Evaluator-open timestamp: **Pending**
- Scoring record location: **Pending**

## 7. Results — to be completed after evaluator access

| Measure | Result |
|---|---|
| Stage 1 score | Pending |
| Stage 1 critical failures | Pending |
| Stage 1 source-retrieval classification | Pending |
| Stage 2 transfer result | Pending |
| Stage 2 role/direction errors | Pending |
| Independence label | Pending |
| Repeatability comparison with Run 001 | Pending |

Compare Run 002 with Run 001 without merging the records. Identify repeated strengths, repeated omissions, new errors, and differences attributable to source/tool access or prompting. A higher score does not compensate for an independence failure.

## 8. Bounded conclusion

**Pending execution.** No capability, independence, live-retrieval, or repeatability conclusion is authorized by this blank template.

No GUA-W architectural changes are authorized by this replication.
