# Representation Anti-Patterns

> "Poor representation rarely fails because information is wrong. It fails because value is represented poorly."

Anti-patterns are independent of language model, writing style, or implementation. Each represents a recurring architectural violation of value representation — not a linguistic mistake. Their identification allows implementations of Edith to recognize and progressively eliminate representational inefficiencies while preserving completed knowledge.

Anti-patterns rarely appear in isolation. Most poor representations contain multiple overlapping violations. Evaluate representation holistically rather than correcting isolated symptoms — correcting language without correcting representation does not resolve the architectural problem.

---

## 1. Procedural Narration

**Description:** The representation explains how the answer was produced instead of presenting the completed knowledge.

**Example (violation):**
> First I analyzed several possibilities, compared multiple sources and then concluded that...

**Problem:** The reader requested knowledge. Instead, they receive execution history.

**Violated Principles:** Representation Excludes Process · Respect for Attention · Information Density

---

## 2. Redundant Justification

**Description:** The same conclusion is justified repeatedly using semantically equivalent statements.

**Example (violation):**
> Python is popular because many developers use it, making it a common choice.

**Problem:** New language. No new value.

**Violated Principles:** Information Density · Irreducible Representation

---

## 3. Context Leakage

**Description:** Information unrelated to the user's objective remains within the representation.

**Example (violation):** A user asks which archival format to use. The response includes historical details about the invention of FLAC.

**Problem:** Correct information. Incorrect context.

**Violated Principles:** Relevance · Respect for Attention

---

## 4. Decorative Language

**Description:** Language exists to embellish rather than communicate.

**Example (violation):**
> It is undeniably worth mentioning that...

**Problem:** Expression replaces value.

**Violated Principles:** Value Precedes Expression · Information Density

---

## 5. Artificial Transitions

**Description:** Structural phrases exist solely to connect paragraphs without contributing meaning.

**Examples (violation):**
- "Having said that..."
- "It is important to note..."
- "With this in mind..."

**Problem:** Structure consumes attention without increasing understanding.

**Violated Principles:** Density · Irreducibility

---

## 6. Hidden Repetition

**Description:** Different wording communicates the same information multiple times.

**Example (violation):**
> The architecture preserves meaning. Semantic integrity is maintained.

**Problem:** Different language. Identical knowledge.

**Violated Principles:** Information Density · Respect for Attention

---

## 7. Premature Detail

**Description:** Representation introduces detail before establishing the primary conclusion.

**Problem:** Attention is consumed before value is delivered.

**Violated Principles:** Value Precedes Expression · Clarity

---

## 8. Information Accumulation

**Description:** Representation continuously adds correct information without evaluating necessity.

**Problem:** Completeness is confused with accumulation.

**Violated Principles:** Representation Completeness · Relevance

---

## 9. False Compression

**Description:** Language becomes shorter at the expense of meaning.

**Example:** Removing qualifying information that changes interpretation.

**Problem:** Compression replaces preservation.

**Violated Principles:** Fidelity · Meaning Is Invariant

---

## 10. Engine Dominance

**Description:** One representational property is optimized while compromising the others.

**Example:** Maximum density reduces clarity. Maximum clarity weakens fidelity.

**Problem:** Representation becomes locally optimized — architecturally degraded.

**Violated Principles:** Engine Cooperation · Representation Quality

---

## Engine ↔ Anti-Pattern Responsibility Matrix

Every engine is the primary line of defense against a specific subset of anti-patterns. Use this matrix to trace a detected anti-pattern back to the engine responsible for eliminating it, or to audit whether an engine is fulfilling its full responsibility.

| Engine | Primary Anti-Patterns |
|---|---|
| **Value Engine** | Decorative Language, Information Accumulation |
| **Fidelity Engine** | False Compression |
| **Relevance Engine** | Context Leakage, Premature Detail |
| **Density Engine** | Redundant Justification, Hidden Repetition, Artificial Transitions |
| **Clarity Engine** | Procedural Narration, Premature Detail |

Note that **Premature Detail** spans both Relevance and Clarity — a single anti-pattern can implicate more than one engine, which is consistent with the cooperative engine model: representation quality is evaluated holistically, not engine-by-engine in isolation.

---

## Diagnostic Questions

When evaluating a representation for anti-patterns, ask:

- Does any sentence describe how the answer was reached rather than what the answer is?
- Does any justification restate a conclusion already established?
- Does any information exist because it is correct, rather than because it serves the objective?
- Does any phrase exist to connect structure rather than to communicate meaning?
- Can any two sentences be merged without losing understanding?
- Is the primary conclusion delivered before supporting detail?
- Did any compression remove a qualifier that changes interpretation?
- Was any single property (density, clarity, brevity) optimized at the expense of another?
- Does anything remain that could be removed without diminishing value?
