# Whitespine experiment ledger

Every match, tune and fit that decides something is written here, with its
prediction. [Chapter 3](docs/03-measuring.md) explains the method.

## How to use it

1. Give the experiment the next number: `WS-001`, `WS-002`, and so on. Numbers are
   never reused, not even after a failure.
2. Fill in the top half **before the first game**, including your guess. Do not
   edit the guess afterwards.
3. Add the result, what you decided, and one sentence about where the guess was
   wrong.

Results: **kept**, **dropped**, **no difference**, **stopped** (broken run, the games
do not count), or **note** (a measurement that decides nothing).

## Templates

```markdown
### WS-000: name of the change

- Date and step:
- New engine: commit, bench
- Old engine: commit, bench
- Why it should help:
- Test: SPRT 0 to 5, at most N pairs, 8+0.08, UHO book, 14 games at once
- My guess:

- Result: games, score, Elo with error, losses on time or crashes
- Decision:
- What I learnt:
- Files: local/results/WS-000
```

```markdown
### WS-000: tune of a group of numbers

- Date and step:
- Engine: commit, bench
- Numbers: name, start, lowest, highest, step
- Games planned:
- My guess: which will move, and which way

- Result: final values, which ones did not move
- Checked by: WS-000 (the SPRT of the new values)
- What I learnt:
```

```markdown
### WS-000: fit of evaluation numbers

- Date and step:
- Positions: file, how many, how they were made, how many kept for checking
- Numbers fitted:
- My guess:

- Result: error before and after, on the learning and on the checking positions
- Checked by: WS-000 (the SPRT)
- What I learnt:
```

## Opponents

| Engine | Version | File | Loses on time? | Rating here | Remarks |
|---|---|---|---|---|---|
| Whitespine | 1.4.0 | `D:/chess/engines/whitespine/whitespine-v1.4.0-windows-x64.exe` | | | The starting point |

## Experiments

Newest last.
