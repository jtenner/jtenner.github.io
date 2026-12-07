---
title: "Nodes With IDs"
description: "Binaryen's newest optimization pass numbers its nodes and keeps them in flat arrays instead of walking its pointer tree. My compiler started there, and never went back."
pubDate: '2026-12-07'
author: "Joshua Tenner"
authorEmail: "tenner.joshua@gmail.com"
categories:
- "Coding"
- "Tech"
- "WASM"
- "Open Source"
image: ""
---

Binaryen has a new optimization pass called Heap2Local. It looks for GC allocations that never escape the function that created them — a `struct.new` or `array.new` whose reference never leaves — and replaces the allocation with plain local variables. The struct's fields become locals. No heap object, no GC pressure.

To do it, the pass does not walk Binaryen's IR.

Binaryen's IR is a tree of pointers. That is the normal way to build a compiler, and it is the wrong shape for the question this pass asks. Escape analysis is a whole-function question: what flows where, what escapes, what can be rewritten. So the pass builds its own structure on the side. From the comment at the top of the data structures, in the source:

> Refer to candidate allocation sites and dataflow graph nodes by dense integer indices rather than pointers so the fixed-point and escape passes can store per-node and per-allocation state in compact flat vectors.

Then, exactly what it says on the tin:

    using AllocId = uint32_t;
    using NodeId = uint32_t;

Every expression the analysis cares about becomes a node, and a node is its ID. Node 0 is a sentinel meaning "unknown." Edges are pairs of IDs. When the solver runs, the edge list is flattened into compressed sparse row — two flat arrays, one of offsets, one of targets — and a worklist walks the graph to a fixed point over a flat lattice. Each value either definitely comes from one allocation, or it is merged and unknown, or it is unreachable. Escapes propagate over the same graph, including through atomic compare-exchange edges, where an expected value that escapes can drag its replacement into the heap with it. One post-order pass at the end rewrites everything that survived.

This is the shape I built Slipstream's NIR on. A node is a small record in a flat array. A node is referred to by its u32 ID. Facts about nodes live in flat tables indexed by that ID. People ask why I did not use a pointer tree like everyone else.

I also took it further than Binaryen did. In Slipstream the node table is not a side structure built for one analysis and thrown away. It is the IR. A small analysis pass runs first and records what is true. Then one large dead-code and optimization pass walks the tape and deletes nodes where they sit. There is no tree form to return to in order to perform these operations, because the operations never needed one. A deleted node is marked dead in place. Nothing gets re-lowered, re-linked, or re-parented. Binaryen builds the graph, answers its question, and then has to translate the answer back into edits on the tree. I never leave the graph.

Because this is where everyone ends up. The moment you ask a whole-function question, pointer chasing is the wrong tool: you cannot store per-node state compactly, you cannot iterate the graph cheaply, you cannot snapshot it. So you number the nodes, flatten the edges, and solve over arrays. Binaryen has been a pointer tree for a decade, and it works. When it needed a real whole-function analysis, it built the node table inside the pass and left the tree at the door.

The honest limit: it is one pass, a side structure, and the tree is still the right call for most of what Binaryen does. They did not convert, and I am not claiming they did. I am claiming the pressure is real, and it pushes every compiler that asks these questions to the same place.

Dense IDs. Flat arrays. It is not a style preference. It is what the analysis demands.

IRs always confused me. I thought Wasm instructions were always in their smallest form. I thought trees were the only good way to perform analysis. I thought modern compilers were pillars of human ingenuity. More importantly, I thought I was too dumb to understand what they were trying to achieve. I was, indeed, not enough of a programmer to truly understand how the giants hoisted themselves up to be who they are today.

But the truth is that software like LLVM and Clang is very slow.

Which I will prove.

![Dew compiles an object file in 8.5 ms at 1.38 MiB peak RSS. Clang takes 347 ms and 130 MiB.](/images/posts/nodes-with-ids-compile-rss.png)

![Geomean ratio against C, Goose, and Rust, falling wave over wave.](/images/posts/nodes-with-ids-wave10.png)

Asking AI after AI what sorts of optimizations I should look for always resulted in what would feel like common sense.

Make a tree, analyze it, mutate the tree, and use general optimizations. And as it turns out, this process is unbearably slow. It doesn't actually separate out the useful parts of the tree nodes that can be eliminated statically, and it encourages you to churn and use altogether too much memory.

Instead, my compiler design uses tape and schedules — [I covered those in an earlier post](https://jtenner.github.io/posts/2026-11-21-thetape/) — which I won't cover here. What I will cover are the non-standard strategies that will absolutely break the modern compiler science paradigm. (Or just make things faster! I'm making a hot take here.)

Do these things instead:

1. The lexer is probably the most important component to optimize in your stack. Make it a rule that you only have one page of memory open at a time. Avoid lookahead or state machines where possible. Produce a stream of tokens and make the cursor as fast as possible.
2. When it's time to create a node in your parser, skip the memory-hungry and outdated tree. Go straight to your optimization target. Split out each operation in your language into its most vital parts. When doing division in floats or integers, add a precursor node for "check if this value is 0, and panic if true," because it will be optimized away later if you can prove a value is nonzero. For each array access, check to see if the index is less than the array length, and also write the array.get instruction after. If you can prove the variable is less than the length, you can simply remove that check. It's redundant.
3. Keep a schedule of top-level instructions on a simple schedule array for each function. Put only the top-level expressions and computable values on it. Treat your computations separately from instruction ordering. Replacing an item in a tree changes both its meaning and its order. Here, we have more control over how the computation is handled simply because we are separating the two. Notice that it uses less memory as a result too.
4. Do SSA graph analysis as hard as you can. Each time you mutate the graph schedule and eliminate computation, the work the next pass has to do becomes much less.
5. Forget "general" optimizations. Make your peepholes supreme. Look for very specific patterns and mutate them accordingly, the best way you can. If you have to prove each one works, use Lean, or ask your agent to do it.
6. Finally, convert your schedule-tape into real instructions. Put a ring buffer in front of the instruction writer so that computations can be delayed or hastened to free up registers, as long as side effects aren't moved.

Nearly every single piece of LLVM does exactly the opposite, and look what that gave us: an absolute mess of a compilation pipeline which turns your computer into a furnace for anything worth compiling.

Please check out [Dewdrop](https://github.com/jtenner/dewdrop), my programming language, to see how linkers, parsers, lexers and compilers should be shaped. I promise an AI agent can help you understand this all very simply. It looks like an immature compiler, but there are no objections to the sheer raw performance it brings.

If you'd like to help me make Dewdrop, I accept bug fixes and performance optimizations for ARM devices. Everything else I cannot accept, because I am simply one man with very little AI credit. Please don't send feature requests either.

We can do better.
