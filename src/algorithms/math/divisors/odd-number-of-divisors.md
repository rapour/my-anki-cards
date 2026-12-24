Which positive integers have an **odd** number of divisors, and why?

---

Exactly the **perfect squares**: 1, 4, 9, 16, 25, ...

**Why, by pairing.** If `a` divides `n`, so does `n / a`. This puts the divisors into pairs, so their number is even, unless some divisor is its own partner. That needs `a = n / a`, so `n = a²`, and then only that one divisor has no partner.

- 12: `1·12`, `2·6`, `3·4`, so 6 divisors.
- 36: `1·36`, `2·18`, `3·12`, `4·9`, and 6 with itself, so 9 divisors.

**Why, by formula.** If `n` has prime exponents `e₁, e₂, ...`, it has `(e₁ + 1)(e₂ + 1) ···` divisors. A product is odd only if every factor is odd, so every `e` must be even. That is exactly when `n` is a square. For example, `36 = 2² · 3²` has `3 · 3 = 9`.

```rust
fn main() {
    for n in 1..=3000u32 {
        let divisors = (1..=n).filter(|a| n % a == 0).count();
        let is_square = n.isqrt() * n.isqrt() == n;
        assert_eq!(divisors % 2 == 1, is_square);
    }
}
```

So the number of integers from 1 to `n` with an odd number of divisors is `⌊√n⌋`, the number of squares up to `n`.
