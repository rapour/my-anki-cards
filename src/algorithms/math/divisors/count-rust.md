Write a Rust function that counts the divisors of one number `n ≥ 1` in `O(√n)` steps, and trace it for `n = 72`.

---

Find the prime factorisation by trial division. If a prime divides `n` exactly `e` times, multiply the count by `e + 1`, because a divisor can use that prime 0, 1, ..., `e` times.

```rust
fn count_divisors(mut n: u64) -> u64 {
    let mut total = 1;
    let mut i = 2;
    while i <= n / i {
        // how many times does i divide n?
        let mut e = 0;
        while n % i == 0 {
            n /= i;
            e += 1;
        }
        total *= e + 1; // times 1 if i does not divide n
        i += 1;
    }
    if n > 1 {
        total *= 2; // one prime is left, with exponent 1
    }
    total
}

fn main() {
    assert_eq!(count_divisors(72), 12);
    assert_eq!(count_divisors(1), 1);
    assert_eq!(count_divisors(97), 2); // a prime
    assert_eq!(count_divisors(1_000_000_007), 2);

    // compare with trying every number up to n
    for n in 1..=2000 {
        let slow = (1..=n).filter(|d| n % d == 0).count();
        assert_eq!(count_divisors(n), slow as u64);
    }
}
```

Trace for `72 = 2³ · 3²`:

| `i` | `n` before | `e` | `total` | `n` after |
|---|---|---|---|---|
| 2 | 72 | 3 | 1 · 4 = 4 | 9 |
| 3 | 9 | 2 | 4 · 3 = 12 | 1 |

Then `n` is 1, so the loop ends and nothing is left over.

- The worst case is a prime `n`: nothing divides it, so the loop runs all the way to `√n`.
- `i <= n / i` means the same as `i * i <= n`, but cannot overflow.
