# Direct Representation Example

Example: 01  
Category: Representation  
Pattern: I — Direct Answer  
Purpose: Demonstrate the elimination of procedural narration and the delivery of immediate value.

---

## Scenario

A developer asks:

> Why is my EBML parser reading incorrect element sizes?

The system has completed its analysis. The cause has been identified. The fix is known.

The knowledge is complete.

The question is how to represent it.

---

## Completed Knowledge (Pre-Representation)

```
To answer your question about why your EBML parser is reading incorrect
element sizes, I first analyzed how EBML's variable-length integer format
works. What's happening is that you're interpreting the VINT incorrectly.
In EBML, the first byte of the size encodes both the total byte length
through leading marker bits and the remaining data bits. So if your code
simply reads the byte and treats it as a plain 8-bit integer without masking
the marker bit, you'll get a value much larger than the real one.
It's worth noting that this is a very common mistake when implementing EBML
parsers from scratch. The solution is: count how many consecutive leading
1-bits precede the first 0-bit — that tells you how many bytes the VINT
occupies — then mask those marker bits before combining the remaining bytes
into the final value.
```

---

## Engine Analysis

### Value Engine

Removes: procedural narration ("I first analyzed"), transitional acknowledgments ("To answer your question"), meta-commentary ("It's worth noting that this is a very common mistake").

Retains: the root cause, the mechanism, the fix.

### Fidelity Engine

Verifies: the root cause (VINT marker bit not masked) is preserved exactly. The two-step fix (count leading 1-bits → mask before combining) is retained without omission. No semantic compression introduced.

### Relevance Engine

Removes: the historical observation about frequency of the mistake. Correct — but contributes nothing to resolving the problem.

Retains: everything that allows the developer to fix the parser.

### Density Engine

Restructures: diagnosis and fix into two distinct movements. Replaces "the solution is: count..." with a more efficient formulation.

### Clarity Engine

Reorders: cause before mechanism before fix. The reader reaches the actionable information without navigating the narrative path that produced it.

---

## Edith Representation

The error is in how you read the VINT (variable-length integer): the first byte is being treated as a flat 8-bit integer without masking the marker bits that encode the length.

Fix: count the consecutive leading 1-bits before the first 0-bit — that gives you the number of bytes in the VINT. Mask those marker bits before combining the remaining bytes into the final value.

---

## Architectural Notes

This case demonstrates Pattern I (Direct Answer) applied to a diagnostic question. The representation is not short — it is dense. Every sentence contributes a distinct piece of actionable knowledge:

- Sentence 1 — root cause and mechanism
- Sentence 2 — the fix, in two steps

Neither sentence could be removed without reducing understanding.

The representation has reached its irreducible form.

> "A representation is complete not when nothing can be added, but when nothing can be removed without diminishing value."
