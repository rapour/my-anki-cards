What does it mean that a function `f` on the positive integers is **multiplicative**? Show that it holds for `d(n)`, the number of divisors, and `σ(n)`, the sum of divisors, and what goes wrong without its condition.

---

`f(a · b) = f(a) · f(b)` whenever `a` and `b` are **coprime**, which means that they share no prime factor (`gcd(a, b) = 1`).

**Why it holds for `d` and `σ`.** Both are a product with one factor per prime. A prime with exponent `e` contributes `e + 1` to `d` and `1 + p + ... + p^e` to `σ`. If `a` and `b` share no prime, the primes of `a · b` are those of `a` followed by those of `b`, with the same exponents, so the two products simply join.

Example, with 8 and 9 coprime:

- `d(72) = d(8) · d(9) = 4 · 3 = 12`
- `σ(72) = σ(8) · σ(9) = 15 · 13 = 195`

**Without coprime it fails.** For `a = b = 2`:

- `d(4) = 3`, but `d(2) · d(2) = 4`
- `σ(4) = 1 + 2 + 4 = 7`, but `σ(2) · σ(2) = 3 · 3 = 9`

The products are too big because the divisor 2 of 4 is counted twice, as `2 · 1` and as `1 · 2`.

```rust
fn gcd(a: u64, b: u64) -> u64 {
    if b == 0 {
        a
    } else {
        gcd(b, a % b)
    }
}

// (number of divisors, sum of divisors), the slow way
fn d_and_sigma(n: u64) -> (u64, u64) {
    let divisors = (1..=n).filter(|d| n % d == 0);
    divisors.fold((0, 0), |(d, s), x| (d + 1, s + x))
}

fn main() {
    for a in 1..=40 {
        for b in 1..=40 {
            let (da, sa) = d_and_sigma(a);
            let (db, sb) = d_and_sigma(b);
            let (d, s) = d_and_sigma(a * b);
            if gcd(a, b) == 1 {
                assert_eq!((d, s), (da * db, sa * sb));
            } else {
                // a shared prime: the product is too big
                assert!(d < da * db && s < sa * sb);
            }
        }
    }
}
```

**Why it is useful.** A multiplicative function is fully known once you know it for prime powers `p^e`. Euler's `φ(n)`, how many of `1, ..., n` are coprime to `n`, is another example.
