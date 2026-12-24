A trial division loop tries `i = 2, 3, 4, ...`, divides every factor it finds out of `n`, and stops when `i * i > n`, where `n` is the **shrunken** value. Why is it safe to stop there, and what can be left in `n`?

---

What is left is either **1 or a single prime**.

**Why.** When the loop reaches `i`, every prime smaller than `i` has been divided out. So all prime factors still in `n` are at least `i`. Two of them would make `n` at least `i * i`. If `i * i > n`, there is room for one at most.

A leftover prime has exponent 1, so after the loop:

- **number of divisors:** if `n > 1`, multiply the count by `1 + 1 = 2`,
- **sum of divisors:** if `n > 1`, multiply the sum by `1 + n`.

Example: `n = 84`. Dividing out 2 twice leaves 21, and dividing out 3 leaves 7. Now `i = 4` and `4 * 4 > 7`, so the loop stops, and 7 is the leftover prime. `84 = 2² · 3 · 7` has `3 · 2 · 2 = 12` divisors.

Using the shrunken `n` also makes the loop shorter:

```rust
// returns (number of values of i tried, what is left of n)
fn shrinking_limit(mut n: u64) -> (u64, u64) {
    let (mut i, mut tried) = (2, 0);
    while i <= n / i {
        while n % i == 0 {
            n /= i;
        }
        tried += 1;
        i += 1;
    }
    (tried, n)
}

fn fixed_limit(mut n: u64) -> (u64, u64) {
    let mut tried = 0;
    // the range is computed once, from the original n
    for i in 2..=n.isqrt() {
        while n % i == 0 {
            n /= i;
        }
        tried += 1;
    }
    (tried, n)
}

fn main() {
    assert_eq!(shrinking_limit(84), (2, 7));

    // 2^40: the same result, with very different work
    assert_eq!(shrinking_limit(1 << 40), (1, 1));
    assert_eq!(fixed_limit(1 << 40), (1_048_575, 1));

    // what is left is always 1 or a prime
    for n in 1..=5000 {
        let (_, left) = shrinking_limit(n);
        assert!((2..left).all(|d| left % d != 0));
    }
}
```

A `while` condition is checked again before every round, so it sees the new `n`. A Rust range such as `2..=n.isqrt()` is computed once at the start. That is still correct, only slower.
