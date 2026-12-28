# Asks — The claimed solution of Erdős Problem #943 (how many ways a number is a sum of two powerful numbers)

Each open gap below is a place a contribution can land. A contribution is one cycle in this repository's ledger, under your name. How to contribute, and the templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md

## 1. The Lean development has not been built or kernel-checked by anyone outside the claimant (ledger id EG1)

The claimant reports a Lean development that compiles with standard axioms only. Nobody outside the claimant has reported building it.

Status: proposed.

- **a pre-registered rerun: fetch at the pinned commit, build, confirm no sorry or admit, print the axioms** — contribution kind: rerun; who could act: anyone with a machine and a few hours.

Signal expected: a rerun cycle reporting build exit status, the sorry/admit scan and the axiom list for the main theorem. Resolution by: none registered.

## 2. Do the formal statements say what the problem asks? (ledger id EG2)

A Lean check establishes that the formal statement follows from its hypotheses. Whether that formal statement is the problem Erdős posed is a separate question that a person has to answer. A third-party formalization of the problem statement exists, so part of this can be compared by machine.

Status: proposed.

- **a machine comparison of the claimant's main theorem with the third-party formal statement Erdos943.erdos_943 in google-deepmind/formal-conjectures, then a human read of any difference** — contribution kind: trace (a reading guide); who could act: anyone who can read Lean; the two statements are public.
- **two independent mathematicians read the formal statement against the problem as posed and sign, or refuse** — contribution kind: read; who could act: a mathematician in the problem's area, about an hour with a reading guide.

Signal expected: a trace cycle and two signed read cycles, or a refusal naming the difference. Resolution by: none registered.

## 3. No independent mathematician has reported reading the proof, and there is no referee report (ledger id EG3)

The claim is listed on the problem's page, which states that appearing there is no guarantee of correctness and that nobody associated with the site has examined it. No independent reading is on the public record.

Status: proposed.

- **a read cycle by a mathematician in the area who is not an author, signing or refusing each main step** — contribution kind: read; who could act: a mathematician in the problem's area.
- **a referee report or journal acceptance, recorded by date** — contribution kind: data; who could act: a journal; the record notes the date when it happens.

Signal expected: a signed or refused read cycle; a dated referee report. Resolution by: none registered.

## 4. The Lean proof uses a theorem released by OpenAI that this register has not examined (ledger id EG4)

Van Rijn's Lean project includes a pinned port of OpenAI's Lean theorem on joint radicals. That theorem comes from the same December releases as the abc claim, which has its own record on this board with nothing yet run or read. If it is used as a proved Lean theorem, the kernel's acceptance covers it; what it rests on, and whether the port is the same statement, has not been looked at here.

Status: proposed.

- **the port is compared with OpenAI's released statement, its axioms are printed, and a named reader says what the result depends on** — contribution kind: read; who could act: anyone who can build the project, then a number theorist.

Signal expected: a rerun cycle printing the axioms of the main theorem, and a signed or refused read cycle on the dependency. Resolution by: none registered.
