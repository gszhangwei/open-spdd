---
name: /spdd-clarify
id: spdd-clarify
category: Development
description: Challenge and clarify a raw business requirement before story decomposition, recording confirmed assumptions, decisions, scope boundaries, and open questions
---

Challenge a raw business requirement before it is decomposed into stories. The goal is to surface ambiguous wording, unstated assumptions, missing actors, unhandled edge cases, and unmeasurable expectations while changing them is still cheap — before `/spdd-story` frames the problem into INVEST stories and the analysis and REASONS Canvas build on that framing. This command produces a clarification document only. It does not generate stories, analysis, a Canvas, or code.

**Input**: The argument after `/spdd-clarify` is a business requirement description or file reference.

Input can be provided in four ways:

1. **Text description**: Direct text describing the feature or requirement
2. **File/folder reference**: Using `@` to reference files or folders containing the requirement
3. **Combined**: File references plus additional context or areas of concern
4. **Existing clarification document**: A `requirements/[Clarification-{N}]*.md` file from an earlier run, to answer its open questions, confirm or revise its assumptions, or record a changed decision. This updates that document in place instead of creating a new one (see step 5)

**Examples**:

```
# File reference
/spdd-clarify @requirements/team-management-feature.md

# Text description
/spdd-clarify Implement team management API with CRUD operations, member management, and role-based access control

# Combined
/spdd-clarify @requirements/team-management.md focus on permission boundaries and what happens when the last admin leaves

# Update an existing clarification (open question now answered)
/spdd-clarify @requirements/[Clarification-1]team-management.md the last admin can leave only after transferring ownership
```

**Steps**

1. **Validate and consolidate business input**

   a. **If no input provided**, use the **AskUserQuestion tool** (open-ended, no preset options) to ask:
   > "Please provide the business requirement document or description to clarify (you can use text, @file references, or both)."

   **IMPORTANT**: Do NOT proceed without business input.

   b. **If input contains `@` file/folder references**:
    - Read ALL referenced files completely using the Read tool
    - For folder references, read all relevant files within the folder
    - Consolidate all file contents into a unified business context

   c. **Preserve the original requirement verbatim**. It is reproduced unchanged in the clarification document, so later readers can see what was actually asked before interpretation began.

   d. **If the input is an existing clarification document** (a `[Clarification-{N}]*.md` file produced by this command), switch to update mode:
    - Load its decisions, assumptions, scope, and open questions as the starting point — do not re-interview what is already settled
    - Focus the interview on its open questions, its working (unconfirmed) assumptions, and any change the user brings
    - Preserve the original requirement and prior decisions unless the user explicitly changes them; a changed decision is recorded as a revision, not silently overwritten (see step 5)

   e. **Context Integrity Check**:
    - Verify all `@` references were successfully read
    - If any file cannot be read, report the error and ask the user to provide an alternative

2. **Map the decisions hidden in the requirement**

   Before asking anything, extract from the requirement:

   - **Stated facts**: what the requirement explicitly says
   - **Assumptions**: what it silently takes for granted ("this assumes X — is that intended?")
   - **Decisions**: choices the requirement leaves open, including choices it makes implicitly by its wording
   - **Dependencies between decisions**: which answers change which later questions

   Apply a materiality test to every candidate question: *would a different answer change the story split, the acceptance criteria, or the REASONS Canvas (Requirements, Entities, Safeguards)?* If not, do not ask — record it as a working (unconfirmed) assumption in the output document instead. Clarification time is spent only where ambiguity would otherwise be baked into downstream artifacts.

   Look up anything the provided material already answers instead of asking about it — the requirement itself, referenced documents, or existing files in `requirements/`. Reserve questions for choices only the user can make. Do NOT explore the codebase to answer questions — that is `/spdd-analysis`'s responsibility; if a fact genuinely needs code inspection, record it as an open question for the analysis phase.

3. **Interview in rounds**

   Work through the decision map in batches. A batch contains only ripe questions: ones where everything they depend on has already been decided. Hold back any question that hinges on an answer you have not received yet; it goes into a subsequent batch.

   Before composing each round, scan the requirement against this coverage checklist and pull in anything material that is missing or vague:

   - **Actors**: who uses this, who administers it, who is affected by it? Are roles and permissions distinguished?
   - **Problem and success**: what problem is solved, for whom, and how would anyone know it worked?
   - **Scope**: what is explicitly out? What is the simplest version that still meets the goal?
   - **Happy path**: the main flow, with concrete examples and numbers
   - **Edge and error cases**: empty, duplicate, invalid, concurrent, partial failure, cancellation, undo
   - **Terms**: vague or overloaded words ("fast", "flexible", "similar to", "account") — replace with a precise term or a measurable criterion
   - **Non-functional expectations**: performance, volume, availability, security, privacy, retention, audit — stated measurably, not as adjectives
   - **Dependencies**: other features, systems, data, or teams this relies on or affects
   - **Rollout**: migration of existing data or users, backward compatibility, phased release

   Format each round like this:

   ```
   **Q1 — <question title>**: <the question, including why it matters and
   what changes depending on the answer>

   Recommendation: <your recommended answer, with a one-line rationale>

   ---

   **Q2 — <question title>**: <...>

   Recommendation: <...>
   ```

   Rules for every round:

   - Ask at most 5–7 questions per batch, ordered by how much downstream work they unblock
   - Every question carries a recommendation, phrased so a plain "yes" is enough to accept it
   - Challenge contradictions and hidden assumptions directly: quote the requirement's wording, state the assumption it makes, and ask for confirmation
   - Never present a recommendation as a decision — it becomes one only when the user confirms it
   - After the user answers, update the decision map: the answers unlock questions that were waiting on them, and those form the next batch

4. **Know when to stop**

   The interview is done when no material question remains: each open decision has been addressed, everything look-up-able has been looked up, and no material point rests on an unexamined assumption.

   If the user wants to stop early, or a decision genuinely cannot be made yet, do not force it. Record it as an open question with:

   - What is undecided and why
   - Whether it blocks story decomposition, or can be deferred to analysis
   - Who can decide it, if known
   - The working assumption, if any, that downstream steps should use meanwhile

5. **Write the clarification document**

   a. **Scan existing files** in `requirements/` (if it exists) to determine the next available number, following the same convention as story files. In update mode, reuse the existing document's number and file name — never create a second clarification for the same requirement.

   b. **Derive the file name**: `[Clarification-{N}]{kebab-case-title}.md`

   c. **Create `requirements/` if needed** and write the document with this structure:

   ```markdown
   # Clarification: [Feature Name]

   **Status**: [Ready for story decomposition | Open questions remain (N blocking)]
   **Last updated**: [date]

   > How to read this document: **Decisions** were confirmed by the user.
   > **Assumptions** marked *working* were not confirmed and must not be
   > treated as facts. **Open Questions** are unresolved. Pass this
   > document to `/spdd-analysis` together with each story it produced,
   > so decisions, assumptions, and analysis notes are not lost between
   > steps.

   ## Original Requirement
   [The requirement exactly as provided, unedited]

   ## Confirmed Understanding
   - **Problem**: [what is being solved and for whom]
   - **Actors**: [roles involved and what each can do]
   - **Success criteria**: [how success is recognised, measurably]

   ## Decisions
   | # | Decision | Chosen | Rationale | Alternatives considered |
   |---|----------|--------|-----------|-------------------------|
   | 1 | ... | ... | ... | ... |

   ## Assumptions
   | # | Assumption | Status | Impact if wrong |
   |---|------------|--------|-----------------|
   | 1 | ... | Confirmed / Working (not yet confirmed) | ... |

   ## Scope
   ### Scope In
   - [Included in this requirement]

   ### Scope Out
   - [Explicitly excluded, including anything deferred to a later version]

   ### Simplest Valuable Version
   [The smallest version that still meets the goal, if scope was challenged]

   ## Resolved Terms
   | Term as written | Agreed meaning |
   |-----------------|----------------|
   | "fast" | p95 response under 300 ms at expected load |

   ## Example Scenarios
   [Concrete examples with real numbers that pin down expected behaviour,
   including at least one edge or error case]

   ## Open Questions
   | # | Question | Blocks stories? | Owner | Working assumption |
   |---|----------|-----------------|-------|--------------------|
   | 1 | ... | Yes / No | ... | ... |

   ## Notes for Analysis
   [Dependencies, risks, and facts that need codebase inspection,
   handed over to /spdd-analysis]

   ## Revision History
   | Date | Change |
   |------|--------|
   | [date] | Initial clarification |
   ```

   Omit a section only if it is genuinely empty (for example, no open questions) — and say so explicitly rather than leaving the reader to wonder whether it was considered.

   d. **In update mode, revise the same file**: move answered open questions into Decisions (with rationale and alternatives), update the status of assumptions that were confirmed or disproved, refresh the Status and Last updated lines, and append a Revision History entry describing what changed and why. The document is a living record, kept current the same way SPDD keeps its other artifacts current — not a point-in-time snapshot. If a decision changes after stories were already generated from this document, say so in the revision entry and warn the user that the affected stories may need regeneration.

6. **Summarise and offer the next step**

   ```
   ✅ Clarification complete. Document saved to requirements/

   📋 Summary:
   - Decisions confirmed: [count]
   - Assumptions recorded: [count]
   - Open questions: [count] ([count] blocking story decomposition)
   - Scope changes from the original requirement: [brief, or "none"]

   🔗 Next step: decompose the clarified requirement into stories:
      /spdd-story @requirements/[Clarification-N]<title>.md

   Then pass this document to analysis together with each story, so the
   decisions, assumptions, and analysis notes carry through:
      /spdd-analysis @requirements/<story-file>.md @requirements/[Clarification-N]<title>.md
   ```

   The handoff matters: `/spdd-story` and `/spdd-analysis` take whatever files they are given, so the clarification only shapes downstream work if it is passed along explicitly — first to `/spdd-story`, then alongside each resulting story to `/spdd-analysis`. Decisions in it are confirmed; assumptions marked *working* are not facts; open questions are unresolved.

   If blocking open questions remain, say so plainly and recommend resolving them before story decomposition, and explain that rerunning `/spdd-clarify` on this document later updates it in place when an answer arrives. If the requirement is small enough not to need stories, suggest `/spdd-analysis @requirements/[Clarification-N]<title>.md` instead. Do not run the next command without the user's confirmation.

**Output**

A clarification document saved to `requirements/`, containing:
- The original requirement, verbatim
- Confirmed understanding: problem, actors, measurable success criteria
- Every decision made during the interview, with rationale and alternatives
- Assumptions, each marked confirmed or working (not yet confirmed), and explicit scope in/out boundaries
- A status line, reading guidance for downstream steps, and a revision history, so the document stays a living record that is updated in place when open questions are answered
- Vague terms replaced with agreed, measurable meanings
- Open questions, marked by whether they block story decomposition

**Guardrails**

- Do NOT proceed without business requirement input
- Do NOT generate stories, analysis, a REASONS Canvas, or code — this command clarifies only
- Do NOT explore the codebase — codebase analysis is `/spdd-analysis`'s responsibility
- Do NOT ask the user for facts that can be found in the provided material
- Do NOT ask questions that fail the materiality test — record them as working assumptions instead
- Do NOT treat a recommended answer as decided until the user confirms it
- Do NOT silently assume an answer to a material question — ask it, or record it as an open question
- Do NOT rewrite or summarise the original requirement in the output — reproduce it verbatim
- Do NOT modify any existing files in the codebase, except the clarification document itself when rerun on it in update mode
- Do NOT create a second clarification document for a requirement that already has one — update the existing file
- Always read ALL `@` referenced files completely
- Always create `requirements/` directory if it does not exist
- File name MUST follow the naming convention: `[Clarification-{N}]{kebab-case-title}.md`

**Integration with SPDD Workflow**

This command is an optional **pre-phase** before story decomposition, for requirements whose soundness is not yet established:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           SPDD Workflow                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Pre-Phase: /spdd-clarify   ← YOU ARE HERE (optional)                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ Raw Business Requirement                                       │    │
│  │   + Interview rounds (decisions, assumptions, scope, terms)    │    │
│  │   = Clarification document with confirmed understanding        │    │
│  │                                                                │    │
│  │ Output: requirements/[Clarification-N]*.md                     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  Pre-Phase: /spdd-story (optional)                                      │
│  │   Clarified requirement → INVEST stories with acceptance criteria   │
│  │   Output: requirements/[User-story-N]*.md                          │
│                              │                                          │
│                              ▼                                          │
│  Phase 0: /spdd-analysis → Phase 1: /spdd-reasons-canvas →              │
│  Phase 2: /spdd-generate → Phase 3: /spdd-api-test → Phase 4: /spdd-sync│
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

Skip this command when the requirement is already precise, its assumptions are shared, and its acceptance criteria could be written without guessing. Use it when the requirement is large, vague, contested, or written by someone who will not be available to answer questions later.

**Why This Phase Matters**

SPDD keeps intent and code from drifting apart, but it assumes the intent it starts from is sound. Ambiguity in a raw requirement does not stay in the requirement: the story's wording frames the problem, and the analysis and Canvas inherit that framing. A misunderstanding clarified here costs one answer; the same misunderstanding discovered after generation costs a prompt update, regeneration, and re-review. Recording the decisions also means they live in version control next to the stories they shaped, not in a chat transcript.

