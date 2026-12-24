The prime factorisation of `n` is $n = p_1^{e_1} \cdot p_2^{e_2} \cdots p_k^{e_k}$, with distinct primes. What is the **sum** of all divisors of `n`, and why?

---

One bracket per prime, holding all the powers of that prime that a divisor can use:

$$\sigma(n) = (1 + p_1 + \cdots + p_1^{e_1}) \cdots (1 + p_k + \cdots + p_k^{e_k})$$

**Why.** Multiply the brackets out. Every term takes one power from each bracket, and that product is a divisor of `n`. Each divisor appears exactly once, so the terms add up to the sum of all divisors.

**Example.** `72 = 2³ · 3²`:

`σ(72) = (1 + 2 + 4 + 8) · (1 + 3 + 9) = 15 · 13 = 195`

The table shows the same thing. Its cells are the divisors of 72, and each row sums to 15 times its row label:

| × | 1 | 2 | 4 | 8 | row sum |
|---|---|---|---|---|---|
| **1** | 1 | 2 | 4 | 8 | 15 |
| **3** | 3 | 6 | 12 | 24 | 45 |
| **9** | 9 | 18 | 36 | 72 | 135 |

`15 + 45 + 135 = 195`

**Closed form.** Each bracket is a geometric series, so

$$1 + p + p^2 + \cdots + p^e = \frac{p^{e+1} - 1}{p - 1}$$

To see why, call the left side $S$. Then $pS - S = p^{e+1} - 1$, because all the other terms cancel. For $p = 2$, $e = 3$ it gives $(16 - 1) / 1 = 15$.
