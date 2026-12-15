# Pudim MathBench #001 — An integer iteration

**Problem ID:** PMB-001  
**Version:** 1.0.0  
**Status:** Candidate; independent validation pending.

For every positive integer $n$, define
$$
q(n)=\max\{d\in\mathbb Z_{>0}:d^3\mid n^3+1\},
$$
and
$$
T(n)=\min\{k\in\mathbb Z_{>0}:
kq(n)+1\text{ is prime and }k|\sin q(n)|>1\}.
$$

Here $\mathbb Z_{>0}$ denotes the positive integers, $a\mid b$ means
that $a$ divides $b$, and the argument of the sine is measured in
radians.

Starting from any positive integer $n_0$, let
$$
n_{t+1}=T(n_t)\qquad(t=0,1,2,\ldots).
$$

**Prove that there exists a positive integer $B$, independent of
$n_0$, such that every trajectory eventually remains in
$\{1,\ldots,B\}$.**

Equivalently, prove
$$
\exists B\in\mathbb Z_{>0}\;
\forall n_0\in\mathbb Z_{>0}\;
\exists t_0\in\mathbb Z_{\ge0}\;
\forall t\in\mathbb Z_{\ge0},\ t\ge t_0:\quad n_t\le B.
$$

A complete solution must justify that the definition of $T$ gives a
positive integer for every positive integer input.

## Submission requirements

Submit a mathematical proof of the stated proposition. Any valid
proof route is admissible. Identify the hypotheses of any results
invoked and explain why they apply.

Any additional conjectural assumptions must be stated explicitly.
An argument conditional on additional assumptions will be recorded
as conditional.

Finite numerical checks alone do not establish the proposition.

## Validation status

A reference argument is retained privately. Independent validation
of the complete argument is pending. This entry has not been
checked by a formal proof kernel.

