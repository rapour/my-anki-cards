Write a Rust function that returns the sum of all divisors of one number `n ≥ 1` in `O(√n)` steps.

---

Find the prime factorisation by trial division. For each prime `p` that divides `n` exactly `e` times, multiply the total by `1 + p + p² + ... + p^e`. Build that bracket while dividing: `sum * p + 1` turns `1 + p` into `1 + p + p²`, and so on.

```rust
fn sum_of_divisors(mut n: u64) -> u64 {
    let mut total = 1;
    let mut i = 2;
    while i <= n / i {
        let mut sum = 1; // becomes 1 + i + i^2 + ... + i^e
        while n % i == 0 {
            n /= i;
            sum = sum * i + 1;
        }
        total *= sum; // times 1 if i does not divide n
        i += 1;
    }
    if n > 1 {
        total *= 1 + n; // one prime is left, with exponent 1
    }
    total
}

fn main() {
    assert_eq!(sum_of_divisors(72), 195);
    assert_eq!(sum_of_divisors(1), 1);
    assert_eq!(sum_of_divisors(97), 98); // a prime: 1 + 97

    // the sum fits in a u64, but 2^64 would not
    assert_eq!(sum_of_divisors(1 << 63), u64::MAX);

    // compare with trying every number up to n
    for n in 1..=2000 {
        let slow: u64 = (1..=n).filter(|d| n % d == 0).sum();
        assert_eq!(sum_of_divisors(n), slow);
    }
}
```

For `72 = 2³ · 3²`, `sum` goes `1 → 3 → 7 → 15` for the prime 2 and `1 → 4 → 13` for the prime 3, and `15 · 13 = 195`.

- **Why not the closed form** `(p^(e+1) − 1) / (p − 1)`? It is correct, but it computes `p^(e+1)`, which can overflow when the sum itself fits. For `n = 2⁶³` the sum is `2⁶⁴ − 1`, the largest `u64`, while the closed form needs `2⁶⁴`.
- The *proper* divisors of `n` are all its divisors except `n` itself. Their sum is `sum_of_divisors(n) - n`.
