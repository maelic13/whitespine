# Phase 0: Repository and tools

Before the first line of the new board, make the ground solid: builds that can
be repeated, checks that run without being remembered, and a place to play test
games. None of this changes how the engine plays. It is a few evenings of work
that saves weeks.

Every step in this guide has the same parts. **Problem** says why the step
exists. **Idea** explains it. **Options** lists the choices. **Pitfalls** are
mistakes others have made. **Decide** holds the questions that are yours.
**Done when** is the check.

[Back to the plan](../PLAN.md)

## 0.1 Pinned compiler, release profile, lints

*Done.* `rust-toolchain.toml` names the compiler, so a build made today and one
made next month differ only by your changes. The release profile optimises the
whole program at once (`lto = "fat"`, one codegen unit), which matters for an
engine because its hottest functions are tiny and need to be inlined across
modules.

## 0.2 Tracked lock file, line endings, honest README

*Done.*

## 0.3 One history again

**Problem.** `dev` and `origin/master` changed the same files in different ways, and
the local `master` differs from both. Merging today conflicts in `README.md` and in
one renamed logo (`logo/dark_alternative.png` against
`logo/whitespine_dark_alternative.png`). Every week makes it a little worse.

**Idea.** Bring everything together once, now, while the conflict is two files:

1. Merge `origin/master` into `dev` and resolve it. Pick one naming scheme for the
   logos. `logo/whitespine.png` is the version without a background; it looks right on
   light and dark pages, so let the README use it.
2. Bring the result to `master`, and let the local `master` follow `origin/master`.
3. Retire `dev`. From step 0.6 on, `master` is the only branch that stays, and every
   piece of work gets a short branch of its own.

Then move the pinned compiler to a current release (Rarog uses 1.100.1). This is
the best moment: there is no measured baseline yet that a new compiler could
disturb. Later, change it only between experiments, never between building the
two engines of one test.

**Done when** `master` holds everything, no other long-lived branch is left, and the
engine builds without warnings on the new compiler.

## 0.4 Library and thin program

**Problem.** Tests, a benchmark and later a data generator all need the engine's
code, but code inside `main.rs` can only be used by that one program.

**Idea.** Put everything in a library, and let the program be a few lines that
start it. In Rust, one package can hold both.

**Options for the module tree.**
- *By layer*: `board`, `search`, `eval`, `uci`. Each layer knows only those below
  it. This is the usual choice, and it lets you test the board without a search.
- *Several crates in a workspace*: the compiler then enforces the layers. More
  ceremony, slightly slower to start.

A useful test of any layout: can you explain in one sentence what each module
must *not* know? The board should not know that a search exists.

**Pitfalls.** Do not create thirty empty files. Add a module when its first
type exists.

**Done when** the old engine still plays the same moves at a fixed depth, from a
library with a tiny `main`.

## 0.5 Automatic checks on every pull request

**Problem.** The current GitHub workflow runs only when a release is published.
That is the worst moment to learn that Linux does not compile.

**Idea.** A second workflow, `CI`, runs for each pull request to `master` and again
when you push to it: format check, lints with warnings as errors, tests in debug *and*
release. Debug builds catch integer overflow, which engines are full of; release builds
catch what optimisation changes. Later it also runs perft (1.8) and compares bench
between systems (2.10).

**Decide.**
- Which systems? Windows and Linux is a good minimum, macOS at least before a release.
- Should a warning fail the build? Strict is easier to start with than to add
  later.
- What may be slow? A check you wait twenty minutes for is a check you will skip. Keep
  the usual run to a few minutes.

**Pitfalls.** The release workflow asks for the *stable* compiler while
`rust-toolchain.toml` asks for a pinned one, so two compilers get installed. Let
the toolchain file be the only place that names a version, and print
`rustc --version` in the log to see which one really built the file.

**Done when** you have seen the check fail once on purpose and pass again.

## 0.6 The development cycle

**Problem.** Building a feature is messy: half-finished commits, wrong turns, fixes of
fixes. The history of the project should not be. And `master` should work on every
single day.

**Idea.** Do the messy part on a branch, and bring only the finished result to `master`
as one commit. Every step of this guide, or a small group of them, goes through the same
circle:

1. **Branch.** Start from a fresh `master` and name the branch after the work:
   `board-types`, `null-move`.
2. **Commit often.** Small commits, each one a thought that compiles. Nobody will judge
   them. They are your undo button, and when a bug appears `git bisect` finds the commit
   that caused it.
3. **Test on the branch.** Unit tests and bench, and from Phase 3 on the match that
   decides whether the change stays. A failed idea ends here: note it in the ledger and
   delete the branch.
4. **Pull request.** Merge `master` into the branch if it has moved, push, open the pull
   request, and read your own change once from top to bottom as if someone else had
   written it. You will find something.
5. **Checks.** `CI` must be green (0.5).
6. **Squash-merge.** All commits of the branch become one commit on `master`, the branch
   is deleted, and the next one starts from there.

```powershell
git switch master
git pull
git switch -c null-move
# work, commit, work, commit
git push -u origin null-move
gh pr create --base master
gh pr merge --squash --delete-branch
```

**The message that stays.** The pull request's title and text become the commit on
`master`, so write them for the reader you will be in two years: what changed, why in two
or three lines, the match result if there was one, and the bench number.

```text
Add null-move pruning

If passing still keeps the score above beta, a real move would too.
Not tried in check, twice in a row, or with only pawns left.

8+0.08: +62 ± 15 Elo (1,040 games)
Bench: 4183920
```

(The numbers are made up.)

**Set up once on GitHub**, under *Settings*:
- *Pull requests*: allow only squash merging, take the pull request's title and
  description as the message, delete branches after merging. Today Whitespine still allows
  all three kinds of merge and keeps the branches.
- *Rules* for `master`: no direct pushes, and `CI` must pass. It feels silly to forbid
  yourself something. It is there for the evening when you are tired.

**Decide.** How big is one branch? Something you can finish in days, not months. One step
of this guide is usually right; the board's first steps may go together.

**Pitfalls.**
- After a squash, the branch's own commits are not part of `master`. Continuing on the old
  branch creates conflicts with your own work. Always start a new one.
- A test engine for a match must come from a *committed* state, or nobody can ever build it
  again.
- Do not mix a clean-up with a change in play. Bench can then no longer tell you anything.

**Done when** one small change, for example the README's new logo, has gone through the
whole circle.

## 0.7 Releases from a tag

**Problem.** Today a release is written in GitHub's form, and only then the files are
built. If one platform fails, a broken release is already public.

**Idea.** Turn it around. A release is a *tag* on `master`, such as `v2.0.0`. Pushing it
starts a workflow that checks everything, builds everything, tests every file, and
publishes only if all of it worked.

**How a release goes.**

1. [CHANGELOG.md](../CHANGELOG.md) has an *Unreleased* section at the top. Each pull request that a
   user would notice adds a line. At release time the section gets its number and date.
2. A small release branch sets the version in `Cargo.toml` and closes the changelog. It
   goes through 0.6 like any other change.
3. Tag the merged commit and push the tag:

```powershell
git switch master
git pull
git tag v2.0.0
git push origin v2.0.0
```

4. The workflow checks that the tag matches the version, that the changelog has a section
   for it, and that the commit is on `master`. It builds each platform, starts each file,
   compares its bench, and publishes them with the changelog section as the text.
5. If something fails, nothing was published. Delete the tag, fix `master`, tag again.

**Rehearse it.** Let the same workflow run on pull requests too, building everything and
publishing nothing. Then the real release holds no surprises.

**Decide.** What do the numbers mean? A common habit: the first rises for a new
generation of the engine, the second for clear progress, the third for fixes. And what
does an unreleased build call itself? A name like `2.1.0-dev` keeps test files apart from
released ones.

**Pitfalls.**
- Never move a tag that people have already downloaded. Publish a new number instead.
- The version in `Cargo.toml`, the `id name` answer and the tag must say the same. Let the
  workflow check it, not your memory.
- Bench arrives in 2.10. Until then, "starts and plays a legal move" is the test of a file.

**Done when** the workflow has built all files on a pull request without publishing. The
first real use is release 2.0.0 (2.11); step 9.4 adds faster builds to it.

## 0.8 A local tools folder that Git never sees

**Problem.** Testing needs programs that are not part of the engine: a match
runner, an opening book, tuning scripts. They should not be in the repository.

**Idea.** Keep them in `tools/` inside the project folder, and ignore it
*locally*. Git has a private ignore file, `.git/info/exclude`, which works like
`.gitignore` but is never committed, so the repository does not even mention the
folder. One line is enough:

```text
/tools/
/local/
```

Then copy from Rarog what a step needs, when it needs it:

| Tool | What it does | First needed | Works as it is? |
|---|---|---|---|
| `tools/bin/colosseum-cli.exe` | Plays matches, runs SPRTs and tunes, measures speed | 0.9 | Yes. It runs any UCI engine |
| `UHO_Lichess_4852_v1.epd` | Opening book (in `D:/chess/books`) | 3.2 | Yes |
| `harness.py`, `colosseum.py`, `setup_tools.py`, `colosseum/`, `project.json` | Guard a match: refuse a stale binary or a busy computer, write a record | 3.5 | After editing `project.json` and giving each build its description file |
| `build_test.py` | Builds an engine and writes that description file | 3.5 | No. It calls Rarog's own build command; it needs a version for plain `cargo build` |
| `spsa_surface.py`, `spsa_read.py` | Prepare and read a tuning run | 4.13 | Yes, with `harness.py` |
| `nps.py`, `nps_pool.py`, `nps_positions*`, `diag/code_compare.py` | Careful speed comparison | 9.1 | Yes, with `project.json` |
| `datagen.py` | Self-play games for fitting | 5.3 | Yes, with `harness.py` |
| `similarity.py` and its positions | Measures how alike two engines play | 9.5 | With Whitespine added to its panel |
| `texel-tuner/` | Fits evaluation numbers to game results | 5.4 or 6 | **No.** It is a Rust program built around Rarog's evaluation classes. Its method can be reused, the program cannot simply be copied |

These scripts are tools, not engine, so an agent may adapt them. Start with the
match runner alone; the Python wrappers earn their place when you play more than
a few matches a week.

**Pitfalls.** What Git does not see, Git does not save. Back up `tools/` and your
results somewhere else.

**Done when** `git status` is clean with the tools in place, and
`tools\bin\colosseum-cli.exe engine inspect <whitespine.exe>` prints the
engine's name.

## 0.9 Opponents

**Problem.** "Better than yesterday" is easy to measure. "How good is it?" needs
other engines.

**Idea.** Collect a few UCI engines from weak to strong. You need only two or
three near your own level at any time: a match that ends 100 to 0 teaches
nothing. `D:/chess/engines` already has Whitespine 1.4.0 and a few other modest
engines for the beginning, and very strong ones for the end.

Check each candidate first: `colosseum-cli engine check <exe>` tests its
protocol, and twenty games show whether it loses on time.

**Done when** you have a handful of engines that pass the check and never lose on time.

## 0.10 Measure the starting strength

**Problem.** In a year you will want to say "it gained 900 Elo". Compared with what? The old version
should be measured once, properly, before anything changes.

**Idea.** Let 1.4.0 play a round robin with a few opponents, some weaker and some stronger, and
compute a rating for everyone. One engine's rating is held fixed (the *anchor*), so that the scale
stays the same next time.

**The opponents.** Few engines are this weak, so there are two kinds:

- *Stockfish with a brake.* `UCI_LimitStrength` and `UCI_Elo` make it play at a chosen level, from
  1320 upwards. Its makers calibrated that scale against the CCRL list, at a much slower time
  control. Two levels, 1320 and 1500, frame the engine.
- *Real weak engines.* In `D:/chess/engines/weak_engines`, ACE and ChessPuter pass the protocol check.
  NSVChess and Saruman do not answer in time, and the others there do not speak UCI.

```powershell
tools\bin\colosseum-cli.exe tournament run --format round-robin --engine D:/chess/engines/whitespine/whitespine-v1.4.0-windows-x64.exe --label whitespine-1.4.0 --rating 1500 --engine D:/chess/engines/beast/beast-v3.3.3-windows-x64.exe --label beast-3.3.3 --rating 1500 --engine D:/chess/engines/weak_engines/ACE.exe --label ace --rating 1500 --engine D:/chess/engines/weak_engines/ChessPuter.exe --label chessputer --rating 1500 --engine D:/chess/engines/stockfish/stockfish-19-windows-x86-64-universal.exe --label sf-1320 --rating 1320 --engine D:/chess/engines/stockfish/stockfish-19-windows-x86-64-universal.exe --label sf-1500 --rating 1500 --anchor 5 --engine-option 5:UCI_LimitStrength=true --engine-option 5:UCI_Elo=1320 --engine-option 6:UCI_LimitStrength=true --engine-option 6:UCI_Elo=1500 --cycles 50 --base-ms 8000 --increment-ms 80 --book D:/chess/books/UHO_Lichess_4852_v1.epd --book-order random --concurrency 14 --dir local/results/WS-001
```

That is 15 pairings with 100 games each, 1,500 games, roughly 40 minutes on the development PC with
nothing else running. The runner prints the table with error margins at the end.

**A first trial** on 2026-12-22, 28 games a match, 8 seconds plus 0.08:

| 1.4.0 against | Score | Suggests about |
|---|---:|---:|
| Stockfish at 1500 | 9.5 of 28 | 1380 |
| Stockfish at 1800 | 1.5 of 28 | 1300 |
| Beast 3.3.3 | 25.5 of 28 | 400 above Beast |
| Hydra 1.5.0 | 0 of 28 | far below Hydra |

So **somewhere around 1300 to 1400** on Stockfish's scale, with an uncertainty of more than 100 either
way. Notice that the rows do not agree well: by its own trial against Stockfish at 1320, Beast stands
near 1230, which would make the gap between the two only 100 or so. That is why this step asks for
several opponents and more games.

**Pitfalls.**
- A braked Stockfish plays strong moves with sudden blunders in between, unlike any natural weak
  engine. Never rely on it alone.
- "1300" here is a place on *your* scale at *your* time control. It is not a CCRL rating. Only the
  distance between two of your own versions, measured the same way, is solid.
- Keep the exact file of 1.4.0 and write down its SHA-256. It will be needed for every later
  comparison.

**Decide.** Which engine is the anchor for good? `sf-1320` is a reasonable choice: the file never
changes. When the engine outgrows this group, add stronger opponents and keep some old ones, so that
the scales stay connected.

**Done when** [EXPERIMENTS.md](../EXPERIMENTS.md) has 1.4.0's rating with its error margin, the full
table, and the files used, and the *Opponents* table there is filled in.

## 0.11 Known bugs become tests

**Problem.** Version 1.4.0 has real bugs. The natural wish is to fix them before anything else.

**Why not to fix them.** Nearly all of this code is replaced in Phases 1 and 2, so a repair is work
that gets thrown away. It would also move the starting point just measured in 0.10. And the bugs do
not stop 1.4.0 from being a good first opponent: in 136 test games on 2026-12-22 it had
no loss on time, no illegal move and no crash. They show at the edges: in a chess program used by a
person, not in a match between engines.

**What is worth doing instead.** Write each bug down as a *conversation*: these lines go in, this
must come out. Such a test talks to the program from outside, so it does not care how the inside
looks. It fails today, and it still works when every line of the engine is new. The rewrite then has
a finish line: at 2.11 every one from Phases 1 and 2 passes.

**The list.** Everything here was seen by running 1.4.0, except where it says "from the code".

| Send | 1.4.0 does | It should | Solved in |
|---|---|---|---|
| A game in which a draw can be claimed (`g1f3 g8f6 f3g1 f6g8` twice), then `go depth 2` | Answers `bestmove 0000` | Play a legal move | 2.5 |
| `go wtime 0 btime 1000`, or a negative `wtime` | Never answers: it takes the clock for "no limit" | Move at once | 2.1, 2.9 |
| `go nodes 500` | Ignores the limit and searches on | Stop after about 500 | 2.1 |
| `go infinite`, then `go depth 1`, then `stop` | Forgets the second `go` | Lose no command | 2.2 |
| `go wtime 5 btime 5` | Plays a random move without searching | Always finish depth 1 | 2.6, 2.9 |
| `go wtime 3000 btime 3000 movestogo 1` | Ignores `movestogo` and uses 0.15 seconds | Use the time it has | 2.9 |
| A mate in one, `go depth 3` | `cp 12000`, `12001`, `12002` by depth | `mate 1` each time | 2.5 |
| A `position` with an illegal move, then `go` | Reports it, keeps the *previous* position and plays a move for that | Report it; never answer for another position | 2.1 |
| A line that is not valid text | The program ends | Ignore the line | 2.1 |
| Any wrong `setoption` | An answer without `info string` | `info string ...`, or silence | 2.1 |
| Quiescence in check (from the code) | May "stand pat" | Search the ways out of check | 2.7 |
| A long game (from the code) | Every position replays the game, so it gets slower | The same speed at move 10 and 100 | 1.7 |

None of these is an exception. All of them live in code that goes away.

**Options.** One script that starts the program, sends lines and checks the answers, or tests in the
project's own test framework. The second runs in `CI` by itself (0.5). Mark the failing ones as
*expected to fail* for now, so that `CI` stays green and tells you when one starts to pass.

**Pitfalls.** Give every wait a time limit, or the test for "never answers" never ends. And test what
matters, "one legal move within a second", not the exact text of a line.

**Decide.** Is there a reason to repair 1.4.0 after all? Only one would convince: people are using it and you
want to help them before 2.0.0 exists. Then fix the first two and nothing else, and keep the
original file as the opponent.

**Done when** each line of the table is a test, all of them fail for the reason in the table, and you
have not changed the engine.

[Next: the board](01-board.md)
