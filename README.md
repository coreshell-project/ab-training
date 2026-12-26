# AB Training

How two small looped models train each other, with no gradients.

[中文](README.zh.md) · Part of [CoreShell Project](https://coreshell-project.github.io/)

## The setup

Two small looped models, A and B. Each one edits the other. There is no
backpropagation and no teacher network: a genome is the full weight vector of
one model (about 4,673 parameters), and training means searching that vector
by mutation, crossover, and selection.

One generation runs like this:

1. A proposes a local edit to B's genome, or grafts a subtree of weights from
   another individual into B.
2. The edited copy is evaluated on the tier's task set.
3. The edit survives only if it passes the evaluation gate: it must beat the
   parent on fitness and not regress on a held-out validation slice.
4. B does the same to A. The supervisor (a large model, or a human) sets the
   tier, the adoption line, and the queue order. It does not answer tasks in
   the genomes' place.

Local edits plus subtree grafting plus an evaluation gate. That is the whole
optimizer. Ideas are borrowed from papers only when they need no training:
selection rules, replacement rules, readout protocols. Skeletons are never
copied wholesale.

## Seventeen tiers

Training is split into seventeen tiers, one capability each: sequence,
skeleton, attention, math, English, symbols, retrieval, world model, JEPA,
block judging, continual learning, assembly, Rust, and more. Round one ran
all seventeen. Round two re-runs only the low scorers, same scoring, to check
whether the fix actually fixed anything. Tiers are reordered by
cost-effectiveness, never deleted.

## The large model supervises

A and B evolve. A large model supervises. It splits the problem, sets the
tiers, and orders the queue by cost-effectiveness. It reads each round's
feedback — where it stalled, which arms were rejected, what the acceptance
rate says — and writes the next candidate pool itself, each candidate with
its cost and risk. Supervision is not gatekeeping; a stuck round gets a new
pool, not a status report.

The supervisor holds the lines. Adoption lines are pre-registered before a
run, fresh-seed replication and salt tests are mandatory, and a low score
triggers a cause hunt before the next mechanism. Every round lands in a
ledger: prediction before, outcome after, credit labelled. Gains adopt,
non-gains roll back, and the ledger says why either way.

The boundary is hard. The supervisor never answers in the genomes' place,
never enters the genome, and the AB hub routes and verifies without doing
the genomes' work for them. If a tier cannot do it, the refusal stays
visible. That honesty is what makes the registered scores mean anything.

## Adoption discipline

A score going up is not adoption. Every mechanism change is pre-registered
before the run: the arms, the seeds, and the line it must cross. Crossing the
line once is not enough; a fresh-seed replication must cross it again. Lines
are never moved after seeing results.

Salt tests guard against self-deception. Perturb the input in a way that
should break the mechanism (shuffle rows, duplicate entries, scramble labels)
and the gain must disappear. If the salted version also improves, the gain
was not the mechanism.

Costs are reported in two columns: quality and measured cost (evaluation
time, sequence length, population budget). Same score, cheaper wins. A
mechanism that costs twice as much says so.

## Registered scores

Scores are registered per tier with credit labelled: genome, protocol, or
deterministic primitive. A protocol gain is never credited to the genome.

| Tier | Registered | Note |
| --- | ---: | --- |
| Sequence | 99.76 | closed, ensemble of 4 reaches 99.87 |
| Skeleton / attention | 99.63 | current architecture re-measured |
| Rust | 98.67 | |
| English | 97.13 | past tense 96.95 |
| World model | 95.24 | protocol plus deterministic rollout |
| Math (median) | 95.95 | readout refit, 1x cost |
| JEPA | 92.37 | |
| Assembly | 82.35 | single run; ensemble of 32 reaches 99.99 |
| Block judging | 74.55 | page-level generalization is the wound |
| Continual | 71.04 | single run; ensemble of 8 reaches 84.33 |

Ensembles average predictions, never weights. Weight averaging collapses.
Member error correlation decides how much an ensemble can cut: low
correlation, big gain; above 0.8, averaging cannot fix a shared bias.

## From genome to core

AB is the research line of [CoreShell](https://coreshell-project.github.io/coreshell/).
A tier that can be made exact becomes a code core and the router defaults to
it; the evolved genome stays as the research control, credit kept separate.
Approximate cores report reliability and verifier interception rates, never a
promise of exactness. Weak cores are labelled low-trust or left unwired.

## What is not here

Genome weights are open source in the coreshell repository under src/. The research ledger is not public. This
repository documents the method and the registered numbers only.

