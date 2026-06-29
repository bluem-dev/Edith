# Reference Implementation

> "Implementations may differ. Architecture must remain the same."

This file translates Edith's architectural principles into an implementation-oriented model. It does not prescribe a programming language or framework — it defines a canonical implementation strategy that remains consistent across technologies. Every implementation of Edith should preserve the same architectural responsibilities regardless of execution environment.

The examples below use Python only as implementation-neutral notation. Equivalent implementations may exist in Go, Rust, TypeScript, Java, C++, or any future language without altering Edith's architectural identity.

---

## Build Philosophy

Implementing Edith does not mean implementing a language model. It means implementing a representation layer.

```
Completed Knowledge
        │
        ▼
     Edith
        │
        ▼
Value Representation
```

Knowledge generation remains external. Representation is Edith's exclusive responsibility.

---

## Reference Architecture

Every implementation should preserve this conceptual workflow:

```
Completed Knowledge
        │
        ▼
Representation Context
        │
        ▼
Pattern Selection
        │
        ▼
Value Engine
        │
        ▼
Fidelity Engine
        │
        ▼
Relevance Engine
        │
        ▼
Density Engine
        │
        ▼
Clarity Engine
        │
        ▼
Irreducible Representation
```

This workflow represents architectural responsibilities. It does not prescribe implementation order — implementations may evaluate engines sequentially, iteratively, or concurrently.

---

## Phase 1 — Representation Model

The first implementation step is defining the architectural object manipulated by Edith:

```python
class Representation:
    knowledge
    context
    pattern
    metadata
```

The `Representation` object is the canonical unit exchanged between every architectural component. Knowledge itself remains immutable — only its representation evolves.

---

## Phase 2 — Pattern Selection

Before representation begins, Edith determines the most appropriate representation pattern:

```python
pattern = PatternSelector.select(
    knowledge,
    context
)
```

The selected pattern defines the structural strategy used by the engines. It never modifies knowledge.

---

## Phase 3 — Engine Pipeline

Each engine evaluates the same `Representation` object:

```python
representation = ValueEngine.run(representation)
representation = FidelityEngine.run(representation)
representation = RelevanceEngine.run(representation)
representation = DensityEngine.run(representation)
representation = ClarityEngine.run(representation)
```

Each engine contributes one architectural responsibility. No engine replaces another.

### Reference Interfaces

```python
class RepresentationEngine:
    def represent(knowledge, context):
        ...

class PatternSelector:
    def select(knowledge, context):
        ...

class Engine:
    def evaluate(representation):
        ...

class ValueEngine(Engine):
    def evaluate(representation):
        ...
```

The remaining engines (`FidelityEngine`, `RelevanceEngine`, `DensityEngine`, `ClarityEngine`) follow the same conceptual contract as `ValueEngine`.

### Engine Responsibility Contract

| Engine | Responsibility |
|---|---|
| Value | Determine representational value |
| Fidelity | Preserve semantic meaning |
| Relevance | Preserve contextual necessity |
| Density | Maximize informational efficiency |
| Clarity | Reduce unnecessary cognitive effort |

Each engine owns one independent architectural responsibility. No responsibility overlaps another.

---

## Representation Lifecycle

Every implementation should conceptually follow the same lifecycle:

```
Knowledge
    │
    ▼
Representation
    │
    ▼
Pattern Selection
    │
    ▼
Architectural Evaluation
    │
    ▼
Representation Refinement
    │
    ▼
Irreducible Representation
```

Representation progressively converges toward its irreducible form.

---

## As a Claude Skill

The native implementation of Edith is a Skill. Conceptually, a Skill implementation follows this workflow:

```python
knowledge = obtain_completed_knowledge()

representation = Edith.represent(
    knowledge,
    context
)

return representation
```

The Skill acts as a representation layer positioned immediately after knowledge generation:

```
Completed Knowledge
        │
        ▼
     Edith Skill
        │
        ▼
Final Response
```

In a single-context-window skill, there is no backing database or persisted `Representation` object between turns. The Skill should still conceptually instantiate the workflow above for every completed response it is asked to represent: identify the objective, select a pattern, apply the five engines cooperatively, test for irreducibility, verify fidelity, and deliver only the result.

---

## External Integrations

Edith is intentionally implementation-independent. The same architecture integrates into different environments without altering its identity:

**Python Library**
```python
representation = edith.represent(knowledge, context)
```

**GPT-style Middleware**
```
Reasoning
   │
   ▼
Representation Layer
   │
   ▼
User
```

**Local LLM**
```
LLM
 │
 ▼
Edith
 │
 ▼
Representation
```

Regardless of environment, Edith performs the same architectural responsibility.

---

## Validation

A correct implementation should be evaluated against the architectural documentation, specifically:

- Core Principles
- Representation Model
- Representation Patterns
- Representation Anti-Patterns
- Examples / Validation Cases

Architectural consistency matters more than implementation detail.

---

## Completion Criteria

An implementation may be considered architecturally complete when it satisfies all of the following:

1. Produces representations from completed knowledge.
2. Preserves semantic meaning.
3. Preserves informational value.
4. Applies the five architectural engines.
5. Produces contextually relevant representations.
6. Eliminates architectural anti-patterns.
7. Progressively approaches an Irreducible Representation.

Implementation completeness is measured through architectural behavior, not source code.

---

## Closing Statement

The purpose of Edith is not to generate knowledge. Its purpose is to preserve value through representation. Every correct implementation shares the same objective: transform completed knowledge into an Irreducible Representation while preserving meaning, maximizing informational value, and respecting the reader's attention.

Languages may differ. Implementations may differ. Architecture remains the same.
