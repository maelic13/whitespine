# Whitespine: a guide to writing a strong chess engine

Whitespine is a chess engine that I write myself, in Rust, to learn how strong
engines work. This file is the roadmap. It says what to build, in which order,
and links to a chapter for every phase. The chapters explain the ideas and the
choices. They do not contain the solution.

**How to use it.** Find the first unticked step below, read its section in the
chapter, answer its *Decide* questions for yourself, write the code, check it
against *Done when*, tick the box. If a decision was interesting, add a line to
the [decision log](#decision-log).

## The goal

1. Understand every line of the engine, because I wrote it.
2. Reach the sophistication of a modern engine such as Rarog: the same
   *problems* solved, with my own solutions.
3. Be an original engine. Ideas are shared by everyone in computer chess; code,
   structure and numbers are my own.

What "modern" means in practice, and where each part is built:

| The engine must be able to | Phase |
|---|---|
| Know the rules exactly, and prove it | [1](docs/01-board.md) |
| Play a legal, timed game in any chess program | [2](docs/02-first-engine.md) |
| Tell an improvement from luck | [3](docs/03-measuring.md) |
| Remember positions and look at good moves first | [4](docs/04-search.md) |
| Skip most of the tree without missing much | [4](docs/04-search.md), [7](docs/07-advanced-search.md) |
| Judge a position: by hand-written knowledge or by a network | [5](docs/05-evaluation-decision.md), 6 |
| Tune its own numbers from games | [4](docs/04-search.md), [5](docs/05-evaluation-decision.md) |
| Learn during the search which moves and judgements were wrong | [7](docs/07-advanced-search.md) |
| Spend its clock well, use many cores, know endgame tables, never crash | [8](docs/08-clock-threads-tablebases.md) |
| Run fast on every processor and be released cleanly | [9](docs/09-speed-and-release.md) |

## The rules

1. **I write all engine code.** Language models may explain, ask questions,
   review what I wrote and edit these documents. They do not write engine code,
   not even "just this function".
2. **The guide shows no Rust.** Where an example helps, it is a few lines of
   Python on a toy problem (a tiny tree, three numbers), never a piece of an
   engine that could be translated line by line.
3. **Read about ideas, not other engines' source, before writing.** Descriptions,
   papers and the Chess Programming Wiki come first. I may look at another
   engine *after* mine works, to ask "why did they do it differently?", and I
   do not copy the answer.
4. **Rarog and Stockfish count as one source.** Rarog's search and evaluation
   were rebuilt in Stockfish's form, so taking something from Rarog is taking it
   from Stockfish.
5. **No borrowed numbers.** Start from a value I can explain, then let games or
   data set it. The guide gives a size ("about a pawn"), not a constant.
6. **Only games measure strength.** Speed, node counts, puzzles and fit errors
   are useful, but none of them is Elo ([3.1](docs/03-measuring.md#31-what-each-number-can-tell-you)).
7. **One change at a time.** Each on its own branch, tested, then squash-merged into
   `master` or thrown away ([0.6](docs/00-repository.md#06-the-development-cycle)).
8. **The repository holds the engine.** Test tools, books, results and agent
   instructions stay on my disk and out of Git ([0.8](docs/00-repository.md#08-a-local-tools-folder-that-git-never-sees)).

## Where the project stands

Whitespine 1.4.0 is about 1,150 lines. The rules of chess come from the `chess`
crate, the search is plain alpha-beta with captures at the end, and the
evaluation is a handful of centre and king-distance bonuses. It searches about
150,000 to 230,000 positions a second (measured 2026-12-22 on the development
PC; Rarog does about 2.3 million there).

Its main weaknesses are worth knowing, because each one is a lesson later:

| Weakness in 1.4.0 | Where the guide deals with it |
|---|---|
| The whole game is replayed for every position, so it slows down as a game gets longer | [1.7](docs/01-board.md#17-making-and-unmaking-moves), [1.10](docs/01-board.md#110-draws-by-rule) |
| When a draw can be claimed it answers with a null move | [2.5](docs/02-first-engine.md#25-scores-mate-draw-and-infinity) |
| Mate scores depend on remaining depth, so the same mate changes value | [2.5](docs/02-first-engine.md#25-scores-mate-draw-and-infinity) |
| It may "stand pat" while in check | [2.7](docs/02-first-engine.md#27-quiescence-search) |
| Commands sent during a search are lost; the clock is read at every position | [2.2](docs/02-first-engine.md#22-searching-while-listening) |
| The time budget can become negative | [2.9](docs/02-first-engine.md#29-a-first-time-manager) |
| Nothing is remembered between depths | [4.1](docs/04-search.md#41-the-transposition-table) |

There will be no 1.4.1 bug-fix release. The code is replaced, not repaired;
1.4.0 stays as the first opponent.

## Status

### Phase 0: Repository and tools ([chapter](docs/00-repository.md))

- [x] **0.1** Pinned compiler, release profile, lints
- [x] **0.2** Tracked lock file, line endings, honest README
- [ ] **0.3** One history again
- [ ] **0.4** Library and thin program
- [ ] **0.5** Automatic checks on every pull request
- [ ] **0.6** The development cycle
- [ ] **0.7** Releases from a tag
- [ ] **0.8** A local tools folder that Git never sees
- [ ] **0.9** Opponents
- [ ] **0.10** Measure the starting strength
- [ ] **0.11** Known bugs become tests

### Phase 1: The board ([chapter](docs/01-board.md))

- [ ] **1.1** Colours, pieces and squares
- [ ] **1.2** How to store a position
- [ ] **1.3** How to store a move
- [ ] **1.4** Attacks
- [ ] **1.5** Position state and FEN
- [ ] **1.6** Generating moves
- [ ] **1.7** Making and unmaking moves
- [ ] **1.8** Perft: proving the rules
- [ ] **1.9** Hashing a position
- [ ] **1.10** Draws by rule

### Phase 2: The first engine of my own ([chapter](docs/02-first-engine.md))

- [ ] **2.1** Speaking UCI
- [ ] **2.2** Searching while listening
- [ ] **2.3** A small evaluation to start with
- [ ] **2.4** From minimax to alpha-beta
- [ ] **2.5** Scores: mate, draw and infinity
- [ ] **2.6** Iterative deepening and the main line
- [ ] **2.7** Quiescence search
- [ ] **2.8** A first move order
- [ ] **2.9** A first time manager
- [ ] **2.10** Bench: the engine's fingerprint
- [ ] **2.11** The `chess` crate leaves; release 2.0.0

### Phase 3: Measuring strength ([chapter](docs/03-measuring.md))

- [ ] **3.1** What each number can tell you
- [ ] **3.2** The first match
- [ ] **3.3** Elo, error bars and the SPRT
- [ ] **3.4** Openings, pairs and time controls
- [ ] **3.5** The experiment ledger
- [ ] **3.6** A ladder of opponents

### Phase 4: The search ([chapter](docs/04-search.md))

- [ ] **4.1** The transposition table
- [ ] **4.2** Static exchange evaluation
- [ ] **4.3** Picking moves in stages
- [ ] **4.4** Killers and history
- [ ] **4.5** Principal variation search
- [ ] **4.6** Aspiration windows
- [ ] **4.7** Null-move pruning
- [ ] **4.8** Trusting the evaluation near the leaves
- [ ] **4.9** Late move reductions
- [ ] **4.10** Skipping moves
- [ ] **4.11** Searching deeper where it matters
- [ ] **4.12** Is the position improving?
- [ ] **4.13** Tuning numbers with games (SPSA)
- [ ] **4.14** Checkpoint; release 2.1.0

### Phase 5: Hand-written evaluation or a network? ([chapter](docs/05-evaluation-decision.md))

- [ ] **5.1** What an evaluation has to do
- [ ] **5.2** The two families
- [ ] **5.3** Positions with results
- [ ] **5.4** The bridge experiment: fitted piece-square tables
- [ ] **5.5** Decide
- [ ] **5.6** Write Phase 6

### Phase 6: The evaluation

*Not planned yet, on purpose.* Step 5.6 writes this phase, with its own chapter
and steps, once 5.5 has decided. [Chapter 5](docs/05-evaluation-decision.md#56-write-phase-6)
sketches what either road contains.

### Phase 7: Advanced search ([chapter](docs/07-advanced-search.md))

- [ ] **7.1** A better transposition table
- [ ] **7.2** More kinds of history
- [ ] **7.3** Correcting the evaluation from search results
- [ ] **7.4** Smarter reductions
- [ ] **7.5** Singular extensions
- [ ] **7.6** ProbCut and a safer null move
- [ ] **7.7** A sharper quiescence search
- [ ] **7.8** Several lines at once
- [ ] **7.9** The big tune; release

### Phase 8: Clock, threads, tablebases, robustness ([chapter](docs/08-clock-threads-tablebases.md))

- [ ] **8.1** A clock that thinks
- [ ] **8.2** Pondering
- [ ] **8.3** Many threads
- [ ] **8.4** Endgame tablebases
- [ ] **8.5** Never crash, never forfeit
- [ ] **8.6** Checkpoint at long time and four threads

### Phase 9: Speed and release ([chapter](docs/09-speed-and-release.md))

- [ ] **9.1** Finding where the time goes
- [ ] **9.2** Memory, caches and layout
- [ ] **9.3** Using the processor's special instructions
- [ ] **9.4** Profile-guided builds and the release files
- [ ] **9.5** Is it original? The similarity test
- [ ] **9.6** The strong release, and what comes after

## Order and freedom

Phases 0 to 4 build on each other; follow them in order. After the evaluation
decision there is more freedom: 7, 8 and 9 can be mixed, and 8.1 and 8.4 are good
breaks from search work. Two dependencies are real:

- A new evaluation changes what every search number means, so the big tune (7.9)
  waits for Phase 6.
- Threads (8.3) come after the search is stable, because parallel bugs are much
  harder to find in code that is still changing.

## Decision log

One line per decision that shaped the engine: the date, the choice, and why the
alternatives lost.

| Date | Step | Decision | Why |
|---|---|---|---|
| 2026-12-22 | 0.11 | The bugs of 1.4.0 are written down as tests, not repaired | Nearly all of that code is replaced, and the bugs do not disturb test matches |
| 2026-12-22 | 1 | Own board before any search work | The `chess` crate limits speed and hides the part worth learning |
| 2026-12-22 | 0.6 | Short branches, pull requests with checks, squash-merge; releases from a tag | `master` always works and its history can be read |
| 2026-12-22 | 5 | Hand-written or network evaluation decided only after Phase 4 | The choice needs a working search and test setup |

## Other documents

- [EXPERIMENTS.md](EXPERIMENTS.md): every match, tune and fit, with its
  prediction and result.
- [CHANGELOG.md](CHANGELOG.md): what changed for users in each release.
- [docs/glossary.md](docs/glossary.md): the vocabulary, in a sentence each.
- The previous, much more prescriptive plan is in Git: `git show c89ab35:PLAN.md`.
