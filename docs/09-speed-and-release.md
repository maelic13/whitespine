# Phase 9: Speed and release

Speed is strength: twice as fast is worth somewhere between 50 and 150 Elo,
depending on the engine and the time control. (Rarog measured about 145 for itself
in very fast games.) It is also the one kind of improvement you can prove without
many games: bench stays the same, and the time goes down.

[Back to the plan](../PLAN.md)

## 9.1 Finding where the time goes

**Problem.** Your guess about the slow part is wrong. Everyone's is.

**Idea.** A *profiler* interrupts the program thousands of times a second and notes
where it was. Build in release mode with debug symbols (the `profiling` profile in
`Cargo.toml` is there for this) and profile a long bench.

**Comparing two versions.** Runs vary by a few percent for no reason. Alternate old
and new many times, on a quiet computer, and compare the averages. Rarog's `nps.py`
does this carefully; for the first big wins, a stopwatch is enough.

**Pitfalls.** Harmless code changes can move speed by one or two percent, because
the compiler places things differently. Do not celebrate or revert over 1%.

## 9.2 Memory, caches and layout

The processor computes much faster than it can fetch. A value in main memory costs
as much as a hundred or more simple operations.

- **The transposition table** is almost always a miss. But you know the next
  position's hash a little before you need the entry: tell the processor to fetch it
  early (*prefetch*).
- **Pack what is used together.** What each position reads should be close together.
- **Compute late.** Do not calculate what an early return makes useless.
- **Compute once.** Attack sets are needed by several parts of the evaluation.
- **Large pages** help with very large tables.

Read the profile, form *one* theory, change *one* thing, check bench, measure.

## 9.3 Using the processor's special instructions

- **POPCNT, BMI** (counting bits, finding the lowest one): the compiler uses them if
  you allow it for the target processor.
- **PEXT** for sliding attacks (1.4). On some older AMD processors it exists but is
  very slow.
- **SIMD** (AVX2, AVX-512, NEON): one instruction on many numbers. Optional for a
  hand-written evaluation, essential for a network.

**The dilemma.** A program built for new processors crashes on old ones. Options:
several files to download, or one file that looks at the processor when it starts
and chooses. The second is friendlier and more work.

**Rule.** Every variant must give the same bench.

## 9.4 Profile-guided builds and the release files

**Profile-guided optimisation (PGO).** Build with counters, run bench, build again:
the compiler now knows which paths are hot. Often 5 to 20% for free. For Rust,
`cargo-pgo` or a few compiler flags do it.

**The release workflow** of [0.7](00-repository.md#07-releases-from-a-tag) now builds
these files and checks that every one prints the same bench. Write the notes for people
who use the engine: what is better, by how much, what they must change.

**Done when** releasing takes ten minutes and no courage.

## 9.5 Is it original? The similarity test

**Problem.** You wrote every line. But does it *play* like something else?

**Idea.** Give many engines the same thousands of positions and a tenth of a second
each, and count how often two choose the same move. Unrelated engines agree on a
certain share simply because good moves are good. Relatives agree clearly more.

Rarog's `similarity.py` does this. Its first reading (2026-12-22) is a useful
yardstick: unrelated pairs agreed on 58.9% on average, versions of Stockfish with
each other on 64 to 66%, and Rarog, whose search and evaluation follow
Stockfish's form, on 67.7% with the hand-written Stockfish 16.

**What to make of the number.** It is a sign, not a verdict. A high value for
Whitespine would not mean you copied; it would mean that some large part ended up
very similar, and the ledger of your own decisions shows how you got there. If you
want distance, look at the evaluation first.

**Done when** Whitespine has its own row, and the README can say honestly where its
ideas come from.

## 9.6 The strong release, and what comes after

This is the version to send to the people who run rating lists. Before that: the
whole ladder, long time control, four threads, a clean night of games, a README
that a stranger understands.

And then? The ways forward do not end, they get narrower: more data for the
evaluation, another round of tuning, the other road of Phase 5. Read your ledger
from the beginning first. It is the best book about chess engines you will own,
because every page happened to you.

[Back to the plan](../PLAN.md)
