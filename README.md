# SYF-Gate

**Deterministic authorization-boundary primitive for autonomous systems.**

- **Repository**: [AnathemaOfficial/SYF-Gate](https://github.com/AnathemaOfficial/SYF-Gate)
- **License**: CC-BY-ND-4.0 (`specs/`) · Apache-2.0 (code) — see [LICENSING.md](./LICENSING.md)

---

## Public Engine Layer

SYF-Gate is part of the **CoreXalt** public engine lineage:

```text
SYF-Core -> SYF-Gate -> SYF-Shield -> Anathema-Breaker -> SLIME-Core
```

This layer remains public so the design invariants, lineage, and audit surface
are inspectable. Applied product editions (such as SLIME-Enterprise and
enterprise deployments) are packaged, signed, and distributed separately from
the public engine layer.

Live cryptographic verification surface: [corexalt.com/wmw](https://www.corexalt.com/wmw)

---

## What SYF-Gate Is

SYF-Gate separates **cryptographic identity** from **capacity to act**.

It evaluates deterministically whether a requested action satisfies structural
admissibility invariants — independent of who asks, without hidden state or
external side-channels.

SYF-Gate is:
- A **deterministic filter**, not a discretionary controller
- A **fixed boundary**, not an administrative gatekeeper
- An **explicit invariant specification**, not a mutable runtime policy engine

---

## What SYF-Gate Is NOT

| Misconception | Reality |
|---------------|---------|
| Access control system | No. Identity alone never grants execution capability. |
| Discretionary permission layer | No. Gate evaluates fixed structural admissibility, not ad-hoc approvals. |
| Smart contract | No. Gate has no ledger state, storage, or execution runtime. |
| Governance mechanism | No. There is no administrator, override, or voting path. |
| Oracle consumer | No. Gate queries no external data, clocks, or randomness. |
| AI/ML component | No. Gate does not learn, predict, or optimize. |
| Dynamic policy engine | No. Gate enforces fixed structural invariants rather than mutable rules. |

---

## Core Principle

> **If an action passes the Gate, it is not endorsed — it merely satisfies the admissibility boundary.**
>
> **If an action is blocked, it is not penalized — it is structurally inadmissible under the specification.**

---

## Position in Lineage

SYF-Gate is an **intermediate primitive**, not a terminal resolution core.

Architectural lineage:

1. **SYF-Core** — foundational design invariants (thermodynamics-inspired)
2. **SYF-Gate** — structural admissibility primitive (this repo)
3. **SYF-Shield** — capacity, progression, and irreversibility primitive
4. **Anathema-Breaker** — deterministic Rust `no_std` synthesis of Gate and Shield
5. **SLIME-Core** — actuation-point membrane derived from Anathema-Breaker

### Complementarity with SYF-Shield

- **SYF-Gate** determines whether progression **may begin**.
- **SYF-Shield** governs how capacity is **consumed** once engagement has begun.
- Their synthesis becomes **Anathema-Breaker**.

Shield progression is triggered only by a Gate `ALLOW`. Gate and Shield are
complementary primitives, not competing deny layers.

---

## Invariants (Summary)

SYF-Gate specifies ten non-negotiable design invariants:

| ID | Invariant | Meaning |
|----|-----------|---------|
| I-1 | Fail-Closed | Ambiguity resolves to `DENY` |
| I-2 | Identity ≠ Capacity | Signature never implies capability by itself |
| I-3 | Bounded Action | Bounds are explicit and fixed per specification version |
| I-4 | Determinism | Same input always produces the same verdict |
| I-5 | No Governance | No admin, override, or multisig bypass |
| I-6 | No Oracle | No external data, wall-clock time, or randomness |
| I-7 | No Feedback | Gate evaluation does not mutate upstream invariants |
| I-8 | Finality | Verdicts are immutable |
| I-9 | No Optimization | Gate maximizes nothing |
| I-10 | Impossibility First | Prevents impossible systemic states (not ordinary failures) |

Violation of any invariant invalidates an implementation against this
specification.

---

## Reference Specification

Authoritative definitions reside in `specs/`:

```text
specs/
├── SYF_GATE.md               # Definition and scope
├── SYF_GATE_INVARIANTS.md    # The ten invariants
├── SYF_GATE_STATE_MACHINE.md # Evaluation states and transitions
├── SYF_GATE_INTERFACE.md     # Input/output contract
└── SYF_GATE_TEST_VECTORS.md  # Validation vectors
```

These documents define the reference contract for any conforming implementation.

---

## Reference Implementations

The `ref/` directory contains non-normative reference sketches demonstrating
that the specification is implementable without violating its invariants.

Any deviation between `ref/` and `specs/` is treated as a defect in the
reference implementation against the specification.

---

## Frequently Misunderstood

### "So it's like a firewall?"
Firewalls filter traffic via mutable administrative policies. SYF-Gate
evaluates fixed structural admissibility invariants with no runtime override.

### "Can an admin override it?"
No. By design there is no admin role and no override path.

### "What if requirements need to change?"
You do not hot-patch the boundary in place; you specify and deploy a new
versioned contract.

### "How does it handle ambiguous inputs?"
Fail-closed: ambiguity resolves strictly to `DENY`.

### "Is this blockchain-specific?"
No. SYF-Gate is ledger-agnostic and operates on abstract structured inputs.

### "Does AI adapt the gate over time?"
No. Deterministic evaluation is kept strictly outside probabilistic reasoning.

---

## Integration Warning

If your system requires:
- Human runtime overrides
- Dynamically reconfigurable limits
- External data feeds or wall-clock logic
- Adaptive or learned policies

**SYF-Gate is not the right primitive for that layer.**

SYF-Gate is designed for hard deterministic boundaries where implicit trust
must not be assumed.

---

## License

Multi-licensed by role: `specs/` is governed by CC-BY-ND-4.0 (verbatim
specification reference), and implementation code is licensed under Apache
License 2.0. See [LICENSING.md](./LICENSING.md) and [LICENSE](./LICENSE).
