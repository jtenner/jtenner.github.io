---
title: "A Good Week for Dewdrop"
description: "The week Dewdrop verified itself with its own prover, shipped v0.5.0, and started beating Clang in benchmarks."
pubDate: 2026-12-21
author: "Joshua Tenner"
authorEmail: "tenner.joshua@gmail.com"
categories:
  - "Coding"
  - "Open Source"
image: ""
---

# A Good Week for Dewdrop

It started with a license change on December 19. I moved Dewdrop from MIT to MITNC-1.0, which is MIT plus a NO CLAUDE clause. Everything already released stayed MIT. That cleared the desk for the rest of the week.

For context, Dewdrop is my language and compiler. It has Goose-like syntax and compiles to WebAssembly and native code. The repository lives at github.com/dewdrop-org/dewdrop.

December 20 was the day everything landed at once. First, I shipped v0.5.0 as a GitHub release, an npm package (@dewlang/cli@0.5.0), and a VS Code Marketplace extension. That same day, I stood up at my local Code and Coffee meetup and gave a talk called "Dewdrop: Anatomy of a Self-Hosting Compiler." Talking through a compiler out loud to other programmers is always a good test of whether you actually understand what you built.

Also on December 20, PR #210 landed. That one felt good. I put contracts on all 98 self-host modules and all 90 CLI files. Every single one passed the self-hosted `--prove` checker with zero assume statements. I deleted the old Lean suite. The compiler was now checking its own contracts in its own language.

The next day, December 21, PR #211 landed. That brought in the T1, T2, and T3 soundness results: T1 for type soundness, T2 for kernel verdict soundness, and T3 for lowering refinement. I threw 63 adversarial forged-proof tests at it, and all 63 passed. Watching forged proofs get rejected 63 times out of 63 is a quiet kind of satisfaction. On top of that, PR #211 made self-compilation 22.3% faster and `--prove` 38.5% faster.

I also opened PR #215. It is still open and not merged yet. It adds a `--prove-strict` mode and extends formal verification to 363 out of 363 files.

Meanwhile, the compiler kept growing around the edges. PR #204 brought AArch64/NEON fast paths, giving about a 1.78x geomean speedup on Apple M1 in benchmarks. And PR #196, the C99 front end, landed on master. Dewdrop can now compile C99 code. That landed after the v0.5.0 tag, so v0.5.0 does not include it. It is just sitting there on master, ready for the next step.

That brought me to the last chapter of the week: making it faster. My own measurement showed code from the cc path running at about 1.1x Dewdrop's speed. I looked at that number and wrote a simple note: "cc is 1.1x dewdrop speed. Gotta fix it." So tonight, December 21 into December 22, I started a live agent thread titled "dew cc vs clang." I picked Clang as the yardstick and went to work benchmark by benchmark.

The numbers started moving. aabb_broadphase/idiomatic fell from 2,234 µs to 325.5 µs. That is a 6.86x improvement, and it puts it 4.94x faster than Clang. glob_match/idiomatic dropped to 30.0 ms, which is 2.97x faster than Clang. triangle_raster/idiomatic dropped 1.62x, from 1,814 µs to 1,117 µs.

The story is not finished. I want to be honest about that. triangle_raster should be near 380 µs, and it is not there yet. Along the way, the agent also found a real bug by name. x86_vec_emit.dew at line 719 rejects 64-bit size_t induction variables. That is why the hex_codec idiomatic pattern never fired.

Finding a bug like that is actually the best way to end a week. I started with a clean license, gave a talk, shipped v0.5.0, removed Lean, watched my own proofs pass, and sped up the compiler itself. Then I picked Clang as a target and started knocking down benchmarks one by one. There is still work left on triangle_raster and line 719 of x86_vec_emit.dew, and I am glad to have a clear list for tomorrow. It has been a really good week.
