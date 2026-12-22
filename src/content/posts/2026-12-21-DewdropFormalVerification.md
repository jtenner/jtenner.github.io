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

# Dewdrop Moves Formal Verification In-House

Dewdrop is my programming language. It has Goose-like syntax. It compiles to WebAssembly and to native code. This week it shipped v0.5.0. The biggest change is not a feature. The compiler now proves things about itself, with its own proof checker.

PR #210 landed on Dec. 20. Every self-host module carries contracts, invariants, and lemmas now. That is 98 modules. Every CLI tool file carries them too. That is 90 files. Dewdrop's own `--prove` checker verifies all of them. The code contains zero `assume` statements. I removed the old Lean 4 proof suite. The self-hosted prover replaced it. The proof checker is gas-metered. It fails closed.

PR #211 landed on Dec. 21. It added the soundness results. I proved them in Dewdrop itself, against one shared semantics:

- **T1:** type soundness.
- **T2:** kernel verdict soundness.
- **T3:** lowering refinement.

The trust boundaries are documented. The adversarial test suite passes 63 of 63 forged-proof tests. The same PR made self-compilation 22.3% faster. It made `--prove` 38.5% faster.

PR #215 is open. It adds a `--prove-strict` mode. It extends verification to the whole repository: 363 of 363 files. It is not merged yet. It is the next step, not a finished one.

The design makes this possible. Proofs are first-class statements inside functions. They flow downstream to the optimizer as compiler facts. Proofs run at compile time only when `--prove` is passed. There is one shared semantics. There is no second interpreter. My rule is simple: JIT the work, never the judge.

That rule matters. A checker that runs on different semantics than the compiler can quietly disagree with the code it checks. The soundness theorems are the point of the exercise. They are not decoration.

Here is the exact scope of the claim. The proofs show that functions satisfy their stated contracts, as checked by Dewdrop's own kernel. That is the claim. No more. The contracts themselves may be incomplete. The claim does not cover that.

The same week brought other news. I published v0.5.0 on Dec. 20. It is on GitHub, on npm as `@dewlang/cli@0.5.0`, and in the VS Code Marketplace. On Dec. 19 I changed the license from MIT to MITNC-1.0. That is MIT plus a NO CLAUDE clause. Versions already released stay MIT.

Dewdrop is also becoming a C compiler. The C99 front end landed on master in PR #196. Dewdrop can compile C99 code now. It landed after the v0.5.0 tag, so the release does not contain it.

The back end is the other half of the C story. Dewdrop has a `cc` code generation back end. It is my current front of work. My own measurement says code from the `cc` path runs at about 1.1x Dewdrop's speed. The next push closes that gap by speeding up the back end.

Performance moved the other way in PR #204. The AArch64 and NEON fast paths give about a 1.78x geomean speedup on Apple M1 in benchmarks. The self-host fixed point is verified.

On Dec. 20 I presented "Dewdrop: Anatomy of a Self-Hosting Compiler" at my local Code and Coffee meetup. The talk, the release, and PR #210 all landed on the same day.

The short version: Dewdrop is a self-hosting compiler that can check its own correctness, in its own language, against one shared semantics. The verification work is the headline. The C99 front end and the `cc` back end show where the verified compiler goes next.

You can read the code at github.com/dewdrop-org/dewdrop. You can install the release with `@dewlang/cli@0.5.0`. You can build master if you want to try the C99 front end.
