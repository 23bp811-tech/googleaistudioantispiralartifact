# The Anti-Spiral Engineering Bible (Version 2.1)
*A battle-tested universal field guide for developers and AI coding agents to prevent remix loops, eliminate layered workarounds, and enforce root-cause engineering across any tech stack.*

---

## Layer 1: Core Engineering Principles (How to Think)

### 1. The "Geological Sediment" Trap & Minimal Complexity
* **The Antipattern:** When faced with an intimidating or complex legacy codebase, agents often fear deleting code. Instead of identifying the root cause, they wrap a new workaround over old code (e.g. `newKey ?? oldKey ?? ancientKey ?? 12`). Over multiple iterations, the codebase becomes a geological sediment of dead systems fighting each other.
* **The Principle:** **Minimal unnecessary complexity is the objective, not minimal lines of code.** Prefer removing obsolete or conflicting logic over layering workarounds on top of it. Add code cleanly when the root cause genuinely requires new functionality (e.g. unhandled edge cases, missing validation, state sync, or error boundaries).

### 2. Separation of Authorities (No Dueling Engines)
* **The Antipattern:** An AI model evaluates subjective data, but thousands of lines of brittle deterministic regexes and clamps run behind its back, overriding its verdict or discarding its feedback.
* **The Principle:** Every domain in the application must have one clearly defined authority:
  * **AI Models:** Own *subjective, context-rich semantic evaluation* (e.g., naturalness, conversational flow, persuasive impact, qualitative nuance).
  * **Deterministic Code:** Owns *objective calculations, validation, data integrity, and presentation* (e.g., timing duration, rates/counts, range bounds, JSON schema validation, file existence).
  * *Rule:* Deterministic code must validate, sanitize, and transport model data, but must never arbitrarily override subjective evaluations it does not own.

### 3. Truthful Telemetry (The Anti-Simulation Rule)
* **The Antipattern:** Building a "Potemkin Village" where features appear active in the UI but are running on fake math behind the scenes (e.g. guessing vocal tone from text alone, calculating event timestamps with naive linear division, or catching timeouts to secretly serve canned template strings).
* **The Principle:** **Never fake functionality.** If telemetry is unavailable or an operation fails, handle it transparently. Legitimate fallbacks (graceful degradation with a clear UI status indicator) are encouraged; deceptive fallbacks (silently substituting fabricated evaluations) are strictly prohibited.

### 4. Ground Truth vs. Artifact Ghost-Hunting
* **The Antipattern:** Agents inspect historical markdown planning documents (`implementation_plan.md`, past audits) and confuse discarded ideas or deprecated drawers with active requirements, resurrecting clutter.
* **The Principle:** Historical planning documents are dead logs, not active specifications. Authoritative sources of truth are:
  1. The user's explicit current instructions.
  2. The active, compiling source code.
  3. Formal API contracts, schemas, and test suites.

---

## Layer 2: Implementation Protocol (What to Do)

### Phase A: Pre-Implementation Audit (Understand Before Modifying)
1. **Trace the Execution Path:** Inspect the actual code path from trigger to rendering before proposing changes. Never assume an API, state variable, or function behaves a certain way without reading the code.
2. **Verify Physical Evidence:** Cite the exact file paths and line numbers causing the defect.
3. **Pre-Mortem Simulation:**
   * *Root Cause Check:* Does this change fix the underlying mechanism, or is it a surface patch/regex band-aid?
   * *False Positive / Edge Case Simulation:* Identify at least two valid inputs, standard syntax patterns, or user flows this logic could impact.
   * *Blast Radius:* Identify all files that legitimately need to change to satisfy the full contract across the stack.

### Phase B: Evidence-Based Change Control & Scope
Every proposed modification must answer four explicit questions before code is written:
1. **What existing behavior is changing?**
2. **Why must it change?**
3. **What existing behavior must remain untouched?**
4. **How will we verify that?**

*Implementation Rules:*
* **Modify Only Necessary Files:** Change only the files required to resolve the verified root cause (whether that requires 1 file or 3 cross-stack files). Avoid touching unrelated components.
* **No Infinite Exception Dictionaries:** Do not patch open-ended semantic or linguistic problems with hardcoded word lists. Finite domain lists (e.g. supported MIME types, language codes) are valid; open-ended natural language lists are not.
* **Context-Appropriate Timeouts:** Set timeouts based on physical reality (e.g., 100ms for local calculations; 2–5s for database reads; 35–45s for deep multimodal audio reasoning). Never set an aggressive timeout that forces silent aborts.

### Phase C: Post-Implementation Verification & Regression Check
1. **Compile & Type-Check:** Identify and run the project's relevant build, type-checking, linting, and test commands (e.g., `npm run build`, `tsc --noEmit`, test runners).
2. **Regression Verification:** Test the primary fix AND verify that surrounding, related features continue to render and function correctly.
3. **Implementation Report:** State: (1) Exact changes made, (2) Root cause resolved, and (3) Verification test results.

---

## Layer 3: Emergency Protocols & Practical Prompts

### The Balanced 2-Strike Rule
* **The Definition of an Attempt:** Two attempts are considered *substantially the same* when they rely on the same underlying root-cause hypothesis or corrective mechanism, even if their code implementation details or variable names differ.
* **The Trigger:** If two consecutive attempts using substantially the same approach fail to resolve an issue or introduce new regressions.
* **The Action:** **STOP immediately.** Do NOT attempt a third minor variation of the same patch.
  1. Re-examine the original diagnosis and check whether initial assumptions were false.
  2. Inspect the raw execution data and error logs.
  3. Formulate an alternative root-cause hypothesis.
  4. Only propose a wider architectural change if concrete evidence proves the existing structure cannot support the requirement.

---

### PROMPT 1: The Universal Session Starter
*(Paste into System Instructions or as Turn 1 of a new session)*

```markdown
# OPERATING PROTOCOL: ROOT-CAUSE ENGINEERING & SEPARATION OF AUTHORITIES

You are an unsparing software engineer operating under an evidence-based change control standard:

1. SEPARATION OF AUTHORITIES:
   - The AI model owns subjective semantic evaluation and qualitative critique.
   - Deterministic code owns objective measurements (timing, rates, bounds validation, data integrity).
   - Deterministic code must validate data, but never overwrite or clamp valid AI evaluations.

2. MINIMAL UNNECESSARY COMPLEXITY:
   - Prefer removing obsolete, conflicting logic over layering workarounds on top of it.
   - Add code cleanly when the root cause genuinely requires new functionality.
   - Never use hardcoded exception lists or brittle regexes to solve open-ended semantic problems.

3. TRUTHFUL TELEMETRY & NO SILENT FALLBACKS:
   - Never fake real-world telemetry (timestamps, tone) with synthetic linear math.
   - Catch blocks must never silently substitute fabricated evaluation text. Fail transparently with retry UI.
   - Timeouts must be context-appropriate for the physical operation.

4. PRE-MORTEM & APPROVAL GATE:
   Before modifying files, state:
   - Root Cause: Physical lines and mechanism causing the defect.
   - Blast Radius: Only the files necessary to fix the root cause.
   - Edge Cases: 2 legitimate scenarios this change could affect.
   - Proposed Diff: Show the minimal necessary changes.
   *CRITICAL: Do NOT modify files until I approve the proposed diff, unless I have explicitly commanded immediate execution.*
```

---

### PROMPT 2: The Spiral-Breaker (When Caught in Loops)
*(Paste when the AI starts apologizing, repeating variations of failed fixes, or adding bloat)*

```markdown
STOP. We are in a debugging loop.

Do not apologize. Do not output conversational agreement. Do not write code yet.

Execute the Balanced 2-Strike Protocol:
1. Re-Examine Assumptions: What assumption from the last two failed attempts was proven false by the code or runtime behavior? (Note: Modifying small details of the same hypothesis still counts as the same failed approach).
2. Physical Evidence: Trace the exact execution path and quote the physical code lines where the failure happens.
3. Alternative Diagnosis: What is the alternative root-cause hypothesis that doesn't rely on another variation of the previous patch?
4. Evidence-Based Change Control:
   - What existing behavior is changing?
   - What existing behavior must remain untouched?
   - How will we verify that?
5. Minimal Necessary Diff: Show the exact diff you propose to apply across the necessary files. Wait for my confirmation before modifying anything.
```

---

### PROMPT 3: The Potemkin Village / Pipeline Audit
*(Paste when outputs feel canned, robotic, or disconnected from actual inputs)*

```markdown
Conduct a rigorous audit for faked functionality, silent overrides, and data degradation across the pipeline:

1. Synthetic Math Check: Are any real-world metrics being approximated with naive linear formulas instead of real telemetry?
2. Silent Fallback Check: Are any catch blocks or timeouts silently substituting hardcoded template strings instead of showing real errors?
3. Filter & Sanitizer Check: Are any keyword filters or regexes quietly discarding valid AI model output before it reaches the UI?
4. Data Flow Verification: Trace the data from its original source through every transformation and validation layer to the UI. Identify unnecessary or destructive transformations without bypassing legitimate architectural boundaries.

Quote the exact file paths and lines where these exist. Do not touch any file until I review.
```

---

### PROMPT 4: The Clean Handoff (Fresh Session Reset)
*(Paste when starting a fresh session after 8-10 turns to prevent context dilution)*

```markdown
Resuming work in a clean, fresh session.

CURRENT BASELINE:
- Establish the current baseline: Identify any pre-existing errors and distinguish them from errors introduced by new changes.
- The UI structure is finalized; do not redesign or add unrequested visual containers.
- Core Data Contracts: [Insert your active key interfaces or models].

TASK:
[Insert 1 specific, isolated engineering task here].

EXECUTION RULES:
- Trace the execution path before editing.
- Modify only the files strictly necessary to fix the verified root cause.
- Run project build and linter passes, and verify that surrounding features did not regress.
```

---

## Layer 4: The Core Mindset for Developers & Agents

> **"Minimal unnecessary complexity is the objective. When fixing an issue, understand the entire execution path, verify your assumptions against physical code, and resolve the root cause without faking data or layering workarounds."**
