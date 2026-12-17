# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can the chromatic number of a binomial random graph concentrate on a bounded number of values?

## Original statement

    Does there exist a constant $C\in\mathbb{N}$ and a deterministic sequence of finite sets $A_n\subseteq\mathbb{N}$ with $|A_n|\le C$ for every $n$, such that
    $$\lim_{n\to\infty}\mathbb{P}\!\left(\chi(G_n)\in A_n\right)=1\,?$$

## Source or original work

    Erdős Problems 1156, first question in the problem statement, on concentration on at most a fixed number of values.

## Definitions and assumptions

    For each $n$, let $G_n$ be the binomial random graph $G(n,\tfrac12)$ on $n$ labelled vertices. Each possible edge is included independently with probability $\tfrac12$. Write $\chi(G_n)$ for its chromatic number.
