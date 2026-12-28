# DEBRIEF-math-erdos943

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #943 (how many ways a number is a sum of two powerful numbers)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let A be the set of powerful numbers, those n for which p dividing n implies p^2 divides n. Is the number of representations of n as a sum of two elements of A at most n^(o(1))? The claimed answer is yes.

Source: https://www.erdosproblems.com/943 (posed: Erdős (1976)).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/943.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `0e98cb7ca40f2f0c381faa24c5946ef90003e5b7`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Roy van Rijn**, using AI research assistants, especially OpenAI Codex, by the repository's README, submitted 2026-12-14 at https://hexagonmath.org/2612.02061v1.

A preprint, "Erdős Problem 943 and the Asymptotics of Square-Full Triples", and a Lean project whose only target is the formal-conjectures statement. By the repository's account the registry entry covers the upper bound for sums; the paper's further results on triples rely on written proofs. The result is one directory, results/square-full-sums-and-triples, of a larger repository; the count of Lean files is for the whole repository. The registry entry names an earlier snapshot, commit 6f4b70168ca5613fe06c02062d35f09acc12c220, which was not fetched here. The preprint was not reachable from this register and was not read.

Artifacts, pinned:

- a web page: https://hexagonmath.org/2612.02061v1
- a public repository: github.com/royvanrijn/jacobian-research at commit 677e96c0167556e0f25729eeb821ae7882ef0aff (2026-12-25); no licence file; 314 Lean files; no lakefile at the root
- a web page: https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-18-000012

**Adam Haytoumi**, using Claude in Claude Code, which wrote the mathematics and the Lean code under Haytoumi's direction, by the README; no human has independently reviewed the mathematics, by the same account, submitted 2026-12-11 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000064.

A weaker bound, at most n^(7/18 + epsilon), without conditions, and the full conjecture under a truncated form of Vojta's inequality taken as a hypothesis. The README states that the problem remains open and that this repository does not prove the conjecture.

Artifacts, pinned:

- a public repository: github.com/ahaytoumi97/erdos-943-seven-eighteenths at commit 9d2f1b475781e35c329af7263de99b16e992809e (2026-12-20); licence present; terms not read; 11 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **The Lean proof uses a theorem released by OpenAI that this register has not examined** (EG4): the port is compared with OpenAI's released statement, its axioms are printed, and a named reader says what the result depends on

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos943.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
