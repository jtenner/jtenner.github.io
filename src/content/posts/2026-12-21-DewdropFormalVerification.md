---
title: "Dewdrop Moves Formal Verification In-House: Self-Hosted Proofs, Soundness Results, and What's Next"
description: "Dewdrop shipped v0.5.0, replaced its Lean proof suite with a self-hosted prover, proved its soundness results in its own language, gained a C99 front end, and turned to the cc back end next."
pubDate: 2026-12-21
author: "Joshua Tenner"
authorEmail: "tenner.joshua@gmail.com"
categories:
  - "Coding"
  - "Open Source"
image: ""
---

# Dewdrop Moves Formal Verification In-House: Self-Hosted Proofs, Soundness Results, and What’s Next

Dewdrop, Joshua Tenner’s programming language and compiler with Goose-like syntax, is having a remarkable week. It compiles to WebAssembly and native targets, it just shipped v0.5.0, and its most significant change is not a new feature at all: the compiler now proves things about itself, using its own proof checker.

The headline is formal verification. In PR #210, which landed on Dec. 20, 2026, every self-host module — all 98 of them — and every CLI tool file — all 90 — now carries contracts, invariants, and lemmas verified by Dewdrop’s own `--prove` checker. There are zero `assume` statements. The old Lean 4 proof suite has been removed in favour of the self-hosted prover, and the proof checker itself is gas-metered and fail-closed.

The following day, Dec. 21, PR #211 added the overarching soundness results, proven in Dewdrop itself against a single shared semantics:

- **T1 — Type soundness**
- **T2 — Kernel verdict soundness**
- **T3 — Lowering refinement**

Those results come with documented trust boundaries and 63/63 adversarial forged-proof tests passing. The same PR also made self-compilation 22.3% faster and `--prove` 38.5% faster.

The work is not finished. PR #215, opened on Dec. 21, adds a `--prove-strict` mode and extends formal verification to 100% of the repository: 363 of 363 files. It is open, not merged — the next step, not a completed one.

Dewdrop’s design makes this approach possible. Proofs are first-class statements inside functions, and they flow downstream to the optimizer as compiler facts. Proofs run at compile time only when `--prove` is passed. There is one shared semantics, not a second interpreter. As the project puts it: “JIT the work, never the judge.”

That last point matters. Keeping the proof system and the compiler on the same semantics avoids a familiar failure mode: a checker that quietly disagrees with the code it is meant to check. The soundness theorems are the point of the exercise — they are what the verification is for, rather than decoration on top of it.

An honest scope note belongs here, because the claim is precise: the proofs show functions satisfy their stated contracts as checked by Dewdrop’s own kernel. That is the claim — no more. It is a strong claim, but it is not a claim that the contracts themselves are complete, or that a program is correct in every sense a reader might imagine.

The same week brought other news. Dewdrop v0.5.0 was published on Dec. 20, 2026, as a GitHub release, as the npm package `@dewlang/cli@0.5.0`, and as a VS Code Marketplace extension. A day earlier, on Dec. 19, the project’s license changed from MIT to MITNC-1.0 — MIT plus a NO CLAUDE clause. Already-released versions remain MIT.

Dewdrop is also becoming a C compiler. A C99 front end, in PR #196, has landed on `master`: Dewdrop can compile C99 code. It landed after the v0.5.0 tag, so it is not part of the v0.5.0 release. And the C compiler angle does not stop at the front end: Dewdrop’s `cc` code generation back end is the current front of work. Joshua’s own measurement is that code produced via the `cc` path currently runs at about 1.1x Dewdrop’s speed — a gap the next push aims to close by speeding up the `cc` back end.

Performance elsewhere is moving in the other direction. The AArch64/NEON fast paths in PR #204 deliver about a 1.78x geomean speedup on Apple M1 in benchmarks, with the self-host fixed point verified.

If all of this sounds like a lot for one week, it is. On Dec. 20, Joshua presented “Dewdrop: Anatomy of a Self-Hosting Compiler” at his local Code and Coffee meetup — the same day v0.5.0 shipped and PR #210 landed.

Taken together, the story is coherent: a self-hosting compiler that is gradually making its own correctness checkable, in its own language, against one shared semantics. The verification work is the headline because it changes what Dewdrop can say about itself. The C99 front end, the `cc` back end, and the performance work show where that verified compiler is headed next.

To explore the project, visit the repository at github.com/dewdrop-org/dewdrop, install `@dewlang/cli@0.5.0`, or test `master` to try the C99 front end.
