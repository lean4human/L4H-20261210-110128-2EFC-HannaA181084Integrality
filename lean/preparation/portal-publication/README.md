# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hanna’s OEIS A181084 integrality conjecture

## Original statement

    In the ring \(\mathbb{Q}[[x]]\) of formal power series, define
    \[
    H(x)=\sum_{n=1}^{\infty}\sum_{k=0}^{n}\binom{n}{k}^{n+k+1}\frac{x^{n+k}}{n},
    \qquad A(x)=\exp(H(x))=\sum_{m=0}^{\infty}a_m x^m .
    \]
    Is \(a_m\in\mathbb{Z}\) for every integer \(m\ge 0\)?

## Source or original work

    Paul D. Hanna, OEIS A181084, contributed October 28, 2010 (bibkey hanna2010a181084). The NAME gives the generating function, and the sole COMMENTS line reads “Conjecture: this sequence consists entirely of integers.”

## Definitions and assumptions

    The \(a_m\) are ordinary coefficients, including \(a_0\). For each degree \(m\), only the finitely many pairs with \(n+k=m\) contribute to the coefficient of \(H\). Since \(H(0)=0\), the formal exponential is defined.
