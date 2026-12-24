To count the divisors of `n`, a loop tries `i = 2, 3, 4, 5, ...`. When `i` divides `n`, it divides `n` by `i` as often as possible (`e` times) and multiplies the count by `e + 1`. The loop does not skip composite numbers. Why doesn't `i = 4` count the factors of 2 a second time?

---

Because `n` itself shrinks. When the loop leaves `i = 2`, every factor 2 has been divided out of `n`, so 4 cannot divide what is left.

The same holds for every composite `i`. It has a prime factor smaller than `i`, and that prime is already gone from `n`. So `i` divides `n` **only when `i` is prime**, and the loop finds the prime factorisation without needing a list of primes.

Example, `n = 100`:

| `i` | `n` before | divides? | `e` | `n` after |
|---|---|---|---|---|
| 2 | 100 | yes | 2 | 25 |
| 3 | 25 | no | | 25 |
| 4 | 25 | **no** | | 25 |
| 5 | 25 | yes | 2 | 1 |

The count is `(2 + 1) · (2 + 1) = 9`. The original 100 is divisible by 4, but the 25 that is left is not.

```rust
// every i that divides n, with how often it does
fn factorise(mut n: u64) -> Vec<(u64, u32)> {
    let mut found = Vec::new();
    let mut i = 2;
    while n > 1 {
        let mut e = 0;
        while n % i == 0 {
            n /= i; // n shrinks: this factor is gone for good
            e += 1;
        }
        if e > 0 {
            found.push((i, e));
        }
        i += 1;
    }
    found
}

fn main() {
    assert_eq!(factorise(100), [(2, 2), (5, 2)]);
    assert_eq!(factorise(16), [(2, 4)]); // no 4 in the list

    // every i that ever divides is a prime
    for n in 1..=2000 {
        for (i, _) in factorise(n) {
            assert!((2..i).all(|d| i % d != 0));
        }
    }
}
```

**If you forget to shrink `n`**, composites do count twice. For `n = 16`, `i = 2` gives `4 + 1 = 5`, and then `i = 4` multiplies by `2 + 1` because `16 = 4²`. The result is 15 instead of 5.
