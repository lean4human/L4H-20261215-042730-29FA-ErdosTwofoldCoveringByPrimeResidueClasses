# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s question on twofold covering by prime residue classes

## Original statement

    Is there a threshold $N_0$ such that, for every $n\ge N_0$, the residue classes can be chosen so that every integer $x$ with $1\le x\le n$ satisfies $x\equiv c_p\pmod p$ for at least $2$ distinct primes $2\le p\le n$?

## Source or original work

    Paul Erdős, Some unconventional problems in number theory (1979), Section 3, printed page 79.

## Definitions and assumptions

    Let $n$ be a positive integer. Choose one residue class $c_p\bmod p$ for each prime $p$ with $2\le p\le n$.

## Source attribution

Authors: Paul Erdős

Location: Erdős, Some unconventional problems in number theory, Section 3, printed page 79, closing question, twofold case. Erdős Problems 689 states the threshold explicitly.

Paul Erdős posed the question. The fixed Formal Conjectures entry credits Przemek Chojecki’s greedy matching reduction together with an unconditional Fourier-analytic counting estimate, and records the external proof links. The fixed Lean proof establishes eventual double covering.

Previous manuscript commit: `7a82237c955e61fca51a4cb849a0ee40bd3b1d23`

## 中文题名

Erdős 的素数模剩余类两重覆盖问题

## 中文题面

是否存在阈值 $N_0$，使得对每个 $n\ge N_0$ 都能选取这些剩余类，并使每个满足 $1\le x\le n$ 的整数 $x$ 都对至少 $2$ 个满足 $2\le p\le n$ 的不同素数满足 $x\equiv c_p\pmod p$？

## 中文假设

设 $n$ 为正整数。对每个满足 $2\le p\le n$ 的素数 $p$，选取模 $p$ 的一个剩余类 $c_p\bmod p$。

## 中文来源说明

Paul Erdős，《数论中的一些非常规问题》（1979），第 3 节，印刷第 79 页。
