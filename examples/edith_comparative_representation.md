# Comparative Representation Example

Example: 03  
Category: Representation  
Pattern: III — Comparative  
Purpose: Demonstrate how Edith structures a comparison for decision support while eliminating context leakage.

---

## Scenario

A user asks:

> Should I use FLAC or ALAC to archive my music library? I use an Apple ecosystem exclusively.

The completed knowledge covers both formats: their technical properties, their compression characteristics, their ecosystem support, their historical context, and the practical implications of ecosystem lock-in.

The knowledge is complete.

But not all of it is relevant to this reader's objective.

---

## Completed Knowledge (Pre-Representation)

```
That's an interesting question with several angles to consider. Both FLAC
and ALAC are lossless formats, so neither loses quality. FLAC was created
in 2001 and is open source, developed by the Xiph.Org Foundation. ALAC
was developed by Apple and released as open source in 2011, though it had
existed privately since around 2004. Both support metadata tagging. FLAC
generally achieves slightly better compression ratios in benchmarks,
typically between 5% and 15% depending on source material. ALAC is
natively integrated into the Apple ecosystem: iTunes, Music app, iPhone,
iPad, Apple TV, HomePod, all play ALAC without conversion or third-party
software. FLAC requires a third-party player or conversion on Apple
devices, though support has improved significantly in recent years —
Apple added limited native FLAC support in iOS 11 and macOS 10.13.
In terms of pure audio quality, both formats are mathematically identical
when lossless. The choice therefore comes down to ecosystem fit. If you
exclusively use Apple devices and have no plans for cross-platform use,
ALAC eliminates all friction. If you anticipate using non-Apple players
or archiving for long-term interoperability, FLAC has broader universal
support across external platforms and hardware players.
```

---

## Engine Analysis

### Value Engine

Removes: historical origin details (FLAC created by Xiph.Org in 2001; ALAC existed privately since 2004, open-sourced in 2011). These facts are correct but contribute nothing to the decision.

Retains: the compression ratio difference (5–15%), native ecosystem support, the specific Apple platforms covered, the cross-platform interoperability argument.

### Fidelity Engine

Verifies: the compression advantage of FLAC (5–15%) is retained with its qualifier ("depending on source material"). The key nuance — that Apple added limited native FLAC support (iOS 11, macOS 10.13) but that ALAC remains the frictionless native choice — is preserved exactly. The mathematical equivalence for lossless audio is preserved.

Critical: the user specified "Apple ecosystem exclusively." The Fidelity Engine ensures that the representation does not suppress the FLAC context that is conditional on future cross-platform needs — because the user's current intent may not reflect their long-term archiving strategy.

### Relevance Engine

Removes: "That's an interesting question with several angles to consider" — decorative opener.

Applies context: the user stated Apple-exclusive usage. This makes ALAC the primary recommendation — but the cross-platform case is retained as a secondary consideration, because archival decisions have long time horizons.

### Density Engine

Restructures into a decision-first format: recommendation → condition → trade-off. The original works toward the conclusion; the representation leads with it.

Rewrites: "ALAC eliminates all friction" is retained exactly — it is already maximally dense. "The choice therefore comes down to ecosystem fit" is removed as a transitional observation that does not add information after the options have been presented.

### Clarity Engine

Applies Pattern III (Comparative): parallel structure for both options, identical comparison criteria, decision criterion stated explicitly at the end.

---

## Edith Representation

**ALAC** if your workflow stays within the Apple ecosystem. Native playback across every Apple device and application — no conversion, no third-party software required.

**FLAC** if long-term interoperability matters. Universal support across external platforms and hardware players; within Apple's ecosystem it requires a third-party player or conversion, though native support has improved since iOS 11 and macOS 10.13.

**Audio quality:** mathematically identical in both formats. The decision is operational, not auditory.

**Compression:** FLAC achieves slightly better ratios in practice (5–15% depending on material), but this is rarely a meaningful factor at archival scale.

---

## Architectural Notes

This case demonstrates a recurring challenge in comparative representation: **the question contains a constraint that could justify omitting one side of the comparison entirely.**

The user declared Apple-exclusive usage. A naive implementation might conclude: "ALAC is the answer. No need to discuss FLAC further."

This would be Relevance Engine overreach — applying context so aggressively that it eliminates information that serves the reader's long-term objective. Archiving is irreversible at scale. A reader choosing an archival format today needs to understand the trade-off, even if their current situation points clearly toward one option.

The Fidelity Engine correctly prevents this: it recognizes that the FLAC context is not noise — it is the informational cost of the recommendation. The Relevance Engine narrows, but does not eliminate, the secondary case.

This tension between Relevance (narrow to context) and Fidelity (preserve complete understanding) is one of the most common architectural challenges in representation. The cooperative engine model resolves it through convergence rather than dominance. Neither engine wins. The representation reaches equilibrium.
