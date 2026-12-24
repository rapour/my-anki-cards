The prime factorisation of `n` is $n = p_1^{e_1} \cdot p_2^{e_2} \cdots p_k^{e_k}$, with distinct primes. How many divisors does `n` have, and why?

---

$$d(n) = (e_1 + 1)(e_2 + 1) \cdots (e_k + 1)$$

**Why.** A divisor of `n` is built from the same primes, using each prime $p_i$ at most $e_i$ times. So for each prime you choose an exponent from $0, 1, \ldots, e_i$, which is $e_i + 1$ choices. The choices are independent, so they multiply. Different choices give different divisors, because a number has only one prime factorisation.

**Example.** `72 = 2³ · 3²`, so it has `(3 + 1) · (2 + 1) = 12` divisors. Every divisor is one cell of this table, a power of 2 times a power of 3:

| × | 1 | 2 | 4 | 8 |
|---|---|---|---|---|
| **1** | 1 | 2 | 4 | 8 |
| **3** | 3 | 6 | 12 | 24 |
| **9** | 9 | 18 | 36 | 72 |

- The `+ 1` is the choice of not using the prime at all.
- A prime has exponent 1, so it has `1 + 1 = 2` divisors: 1 and itself.
- `n = 1` has no primes, and the empty product is 1. That is right: its only divisor is 1.
