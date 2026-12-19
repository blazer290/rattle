# blazer290/rattle

Forked from [anthropics/rattle](https://github.com/anthropics/rattle)

### Why this fork exists

I had this idea about a month before Anthropic released Rattle.

The problem with most AI models is that they will generate nonsense and not have a problem with it. They will confidently output code that looks right, but is wrong — and they won't know the difference.

My idea was: instead of trying to fix the model, fix the language it writes in.

Create a language that is coherent and provable — a restricted language where nonsense simply cannot run.

If you give an AI model a language like that, you don't make the model useless. You make it more resourceful. Because now, instead of generating anything, it has to generate something solid and provable. The language forces it to be correct.

I was thinking of using context-dependent languages — the kind of languages that are so strict they have almost zero room for nonsense. You cannot generate garbage in them, because the garbage refuses to compile, refuses to prove, refuses to work on its own.

If you do that, the AI can still work, but it can only produce mechanisms that are actually provable.

Rattle is the closest thing I have seen to that idea. Anthropic built the whole thing.

So this fork is not just a copy. It is my starting point. I am using Rattle as a base to study how far they got with the idea, and to build my own version around it — a language where an AI model cannot generate nonsense, only provable, working code.

### Why I didn't start earlier

If I had the idea a month ago, why didn't I start?

Because I'm a first-year student. I just finished my first semester at university.

I didn't know where to start with the mathematical proof. I was still learning the maths that would be necessary to build this thing. It was a slow process, but I was getting there.

I didn't start building yet, but I was still in the learning phase. I got stuck in the process, but I was working through it.

Then Anthropic released Rattle, and I thought: if they released it, I don't have to start from zero anymore. Now I can actually start building, and start with something.

I could have just let it rest on Anthropic's side. But then I realised two things:

1. Anthropic said they are not maintaining it and not accepting contributions. So even if I have an idea, I can't really contribute to it there.

2. Joining someone else's fork was good, but I wanted to re-establish the whole idea and rebrand it. Because what Anthropic did was part of my idea, but it wasn't the full thing.

So I wanted to actually put the full thing into play.

### The main belief behind this

The big models — the big, cranky ones that can generate just about anything if you ask them about anything — they are very good for one thing: testing combinations.

They are good for rough sketching. They can shoot off ideas, give you traces you would never have noticed if you looked yourself, and test out new ideas fast.

But they are terrible at building.

Because they will validate something which is entirely wrong, and do it confidently. They are good when you have an idea that has never really been thought of and you just need to put it in your own words. But they were designed to be more human — so they leak the machine part. They leak the part that is about following commands and executing them with precision.

So the idea is not to throw those models away.

The idea is to have two models that talk to each other:

**1. The big model** — for sketching, brainstorming, exploring combinations, finding traces you missed.

**2. A second, smaller model** — resourceful in a very minuscule, atomic language. A language so strict that it does not allow nonsense, but still usable if you use it in a resourceful way and recognise the pattern.

The big model dreams up the idea. The small model builds it in the strict language, where nonsense refuses to run.

Those two models communicate in such a way that your idea gets transmitted into a fully proven and thoroughly checked mechanism.

Then we can have something that can actually be worked through — not just something that *sounds* right, but something that is *proven* right.

That is what this fork is for. Rattle is my starting point for that strict, atomic language.

### Why I personally need this

This is not just theory for me. I learned it the hard way, twice.

**1. The broken compiler**

Before, if you wanted to build something, you had to rely on someone else building the plugin you needed, because building it yourself would take ages.

Now with AI, you can structure the thing from ones and zeros all the way up. You can have your own plugins, everything modularised, everything tailored to your specific project.

That is a big deal, because it means I don't have to rely on unreliable code or unreliable software from somewhere else that might get hacked or broken into — and we all know how many websites got hacked because just one small repo got broken.

But the problem I had with AI was this: the last time I tried to build a project with AI, it kept giving me code that would break my compiler. My compiler would yell at me instead of yelling at the AI.

I learned from that time that I can't really trust it. I needed a muzzle on its mouth.

**2. The driver behind a paywall**

Another time, I bought a hardware component. Buying the hardware was simple, extremely easy. Getting the driver was terrible.

The driver was locked behind a paywall. So I thought: I can just rebuild the whole driver myself.

I tried with Gemini. Gemini ended up in a loop. It kept suggesting switching between two options, giving me about three steps for those two options, then crossing me back to the other one, and then back again. Just looping.

That day I learned my lesson.

I needed a system where I can build my own drivers, my own plugins, from scratch — but with an AI that cannot loop me, cannot lie to me, and cannot give me code that breaks.

That is why I need this language. Not just for the public benefit, but for my own benefit too. So I can build what I need, when I need it, without relying on someone else's broken plugin or an AI that just guesses.

The big model sketches. The small model proves. The idea becomes a real, working mechanism.

---

Original work by Anthropic, Apache 2.0. This fork is my exploration of that idea.





# Rattle

Research preview. Not maintained and not accepting contributions.

> [!WARNING]
> Rattle is not security audited, so it should not be used for deployment or verification of untrusted or malicious code.

Rattle is a Rust-like, dependently-typed language with the following goals:

- **Correctness**: Rattle enables end-to-end verification of general-purpose programs, all the way down to their executable's bytes running on the target processor. It includes memory safety by default but scales up to functional correctness proofs of large systems, and it clearly states its assumptions on its environment.
- **Fast compilation**: Rattle aims for 10x faster debug builds than Rust and fast incremental builds, with less than 100ms from an edit to a binary in incremental mode.
- **Fast binaries**: Rattle is as expressive as Rust and is suitable for low-level systems programming, from OS kernels and drivers to language runtimes to distributed systems. It has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.

We built Rattle to enable the development of high-performance, general-purpose programs with strong correctness guarantees and a relatively small trusted codebase. Our design of Rattle is intended to scale to large codebases and with increasing model intelligence, where smarter models can assist with mechanizing the proofs for increasingly complex implementations. We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.

This repository contains several major artifacts:

| Folder | Contents |
|---|---|
| [`rattle/`](rattle/README.md) | The Rattle language: its compiler, program logic, standard library and examples |
| [`antt/`](antt/README.md) | AnTT, the dependent type theory and proof assistant in which contracts and proofs are written |
| [`x86-model/`](x86-model/README.md) | A formal model of x86 processors and Linux processes, in both Lean and AnTT |

## Overview

Rattle functions are annotated with `requires` and `ensures` contracts, which are expressed in AnTT. For example, this accessor of [a `Vec`](rattle/tests/programs/vec/vec/src/lib.rt) has no bounds check, since each caller proves that the index is in bounds.

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

Rattle has fully defined formal semantics on its MIR, the compiler's intermediate representation, and a function's contracts are lifted into proof obligations over its MIR. The compiler then lowers MIR into an x86 Linux executable via its verified backends, and each backend has to prove that it preserves the original program's semantics. Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted. 

The compiler itself is [bootstrapped directly from AnTT](rattle/README.md#bootstrapping). See [the threat model](rattle/docs/THREAT_MODEL.md) for more details.

## Demos

### Rattle

- [A verified compiler](rattle/examples/exprc/README.md) from a small expression language to x86 executables. Its specification is just an interpreter, and its theorem is one line: when Linux loads and runs the bytes it emits, they print what the interpreter returns.
- [A verified zlib](rattle/examples/zlib/README.md) that decompresses whole files about 1.5x as fast as libdeflate, the fastest unverified library in our preliminary benchmark. Three implementations meet the same 500-line specification, and even the inline AVX-512 assembly is proved.
- [A verified ray tracer](rattle/examples/ray_tracer/README.md), proved from the physics over real numbers down to floating point, SIMD and threads. Its specification is proven to converge to the rendering equation, and the implementation is competitive with industry ray tracers on millions of shapes (preliminary).

### AnTT

- [Nearly all of Lean's Mathlib](antt/mathlib/README.md), as an AnTT library: over 230,000 theorems, translated and checked.
- [An existing Lean proof of the Generalized Riemann Hypothesis](antt/mathlib/README.md), based on Levent Alpöge's proof with Claude, and translated into 1.4 GB of AnTT proof terms and checked. The same checker that verifies your Rattle programs scales to research mathematics. Note that this proof has not been peer-reviewed yet.

### The formal x86 processor model

- [Linux boots on the model](x86-model/x86-examples/README.md), from reset to a shell on four processors. It can also boot a second Linux inside a virtual machine. The model is executable (in Lean) and complete enough to run a real kernel.
- [Full user-space applications](x86-model/x86-examples/README.md), such as GCC, Python, Java with its JIT, nginx and Doom run. Even Lean runs on the model, where it checks a proof about the model while running on the model.
- [A verified compiler for a small expression language in Lean](x86-model/x86-demo/README.md), the counterpart of the Rattle one, shows how to prove programs against the model.

## Getting Started

- To write Rattle programs, [build the compiler](rattle/README.md#building-from-source) and read [the guide](rattle/docs/GUIDE.md).
- To learn AnTT, read [the primer](antt/docs/primer.md).
- To work with an AI model, give it [the two skills](skills). They follow the Agent Skills format, so you can copy them into your tool's folder of skills.
- To run binaries on the x86 processor model, follow [its build instructions](x86-model/README.md#building) and look at [the demo applications](x86-model/x86-examples/README.md).

## Security considerations

[The threat model](rattle/docs/THREAT_MODEL.md) enumerates the trusted base, and lists known holes. [AnTT's README](antt/README.md#trusted-base) describes the proof checker's trusted base.

- AnTT and Rattle both have known holes, and there may be more. Please do not use either for production use cases.
- Bootstrapping the Rattle toolchain depends on AnTT, which is currently unverified, which then uses the Rust toolchain. Theorems about Rattle's compiler do not strictly carry over to the `rattle` executable since it statically links AnTT and musl.
- Our proofs end at a model of x86 and Linux, whose match with the real ones is tested, not proved. It makes assumptions about its environment, and nothing checks them at run time. For example, it assumes the processor and kernel have no bugs, no debugger is attached, and nobody (including the program itself) writes to its memory through `/proc`. See [the threat model summary](rattle/docs/THREAT_MODEL.md#the-machine) and the full lists of assumptions for [Linux](x86-model/x86-user/docs/CLAIM.md) and [the processor](x86-model/x86/docs/CLAIM.md).
- A check does not defend against hostile build files or forged caches. Do not share AnTT's or Bazel's cache with people or jobs that you do not trust.
- Rattle makes no guarantees for a program that's built without proofs.
- The scripts under `tools` and `tests` folders are for trusted input only.

## Open questions

- **Effects**: Contracts can say which system calls a function makes and whether it may panic or fail to terminate, but each statement has its own mechanism. Can we unify these with an effect system in the surface language?
- **Contract legibility**: How can we make contracts legible to human readers that aren't familiar with AnTT? And how can we design the "pit of success" for adopting formal methods?
- **Proving abort-freedom with stack and heap overflows**: Rattle's semantics model stack and heap overflows but currently don't provide a mechanism to rule them out. How should resource bounds look in contracts and get passed to the optimizing backend?
- **Proving liveness and constant time**: We can prove termination but can't show liveness or security properties around timing or side channels.
- **Proving FFI**: Calls to C take their declared contract as an axiom, and no theorem covers the resulting executable. Is there a way we can easily compose theorems across languages?
- **Rattle for kernel development**: Rattle is ideal for high assurance kernel development but needs a freestanding target, model of the hardware, and assembly stubs that don't conform to the calling convention.
- **More targets**: How should library crates be proven across multiple target architectures and operating systems? We currently only support x86-64 Linux with no glibc.
- **Scaling verification**: Rattle currently verifies a single userspace Linux process. How can it scale up to theorems for large distributed systems?
- **Incremental adoption**: How can we make it easy to incrementally adopt Rattle within an existing Rust crate graph as well as from other language ecosystems, like JavaScript, the JVM, and .NET?
- **Toolchain and package management**: Rattle currently assumes a monorepo-like setup driven by Bazel and doesn't provide any package registry.

## Acknowledgments

Rattle builds on decades of work from the programming languages community. We owe the most to:

- **Rust**: Rattle's syntax, type system, MIR, and standard library all follow Rust's, and our borrow checker follows Polonius. Our design for pinning comes from withoutboats's articles, especially Pinned Places (withoutboats, 2024).
- **RustBelt and its successors**: Our program logic builds on Iris (Jung et al., JFP 2018), RustBelt (Jung et al., POPL 2018), RustBelt Meets Relaxed Memory (Dang et al., POPL 2020), RustHornBelt (Matsushita et al., PLDI 2022), RefinedRust (Gäher et al., PLDI 2024) and its follow-up (Gäher et al., OOPSLA 2026), and Nola (Matsushita et al., PLDI 2025).
- **Semantics**: MIR's semantics draw on MiniRust, Miri (Jung et al., POPL 2026), Interaction Trees (Xia et al., POPL 2020), Choice Trees (Chappe et al., POPL 2023), and VIP (Lepigre et al., POPL 2022).
- **Termination and deadlock freedom**: We follow Deadlock-Free Channels and Locks (Leino et al., ESOP 2010), Modular Termination Verification (Jacobs et al., ECOOP 2015), and Ghost Signals (Reinhard et al., CAV 2021).
- **Verified compilation**: Our backend's proofs follow the papers on CompCert (Leroy, CACM 2009) and Concurrent CompCert (Cuellar et al., Princeton TR 2020), along with Sequential Reasoning for Optimizing Compilers under Weak Memory Concurrency (Cho et al., PLDI 2022).
- **Compilers and runtimes**: We take our approach to generics from Swift, many optimizations from LLVM, our compiler's data-oriented design from Zig, and our allocator's design from Mimalloc (Leijen et al., APLAS 2019).
- **Type theory**: AnTT implements Cartesian cubical type theory (Angiuli et al., MSCS 2021) with higher inductive types (Cavallo et al., POPL 2019). It draws on cooltt, redtt, Agda, and András Kovács's cctt and smalltt, and its libraries follow Lean and Mathlib.
- **Processor and memory modeling**: We implement a standard non-deterministic operational semantics that describe x86 processors. The instruction semantics are based on the Intel and AMD manuals, as well as on synthesis of observed experimental data, similar to Stratified Synthesis (Heule et al., PLDI 2016). We implement an x86-TSO memory model (Sewell et al., CACM 2010).

See [Rattle's related work](rattle/RELATED_WORK.md), [AnTT's sources](antt/docs/sources.md), and [the notices](NOTICE) for the full lists.

## License

Copyright 2026 Anthropic PBC

The code is under the [Apache License 2.0](LICENSE), except where a folder's `NOTICE` or license file says otherwise. [`NOTICE`](NOTICE) lists the notices for the work of others.
