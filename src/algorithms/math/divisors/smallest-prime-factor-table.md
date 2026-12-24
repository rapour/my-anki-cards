Let `d(x)` be the number of divisors of `x`. You have a table with the smallest prime factor of every number up to `n`. How do you fill in `d(1), d(2), ..., d(n)`, getting each value from one that is already in the table?

---

Take the smallest prime factor `p` of `x` and divide it out completely. If that takes `e` divisions and leaves `rest`, then

`d(x) = d(rest) · (e + 1)`

- `x = p^e · rest`, and `rest` no longer contains `p`. So `p` adds one independent choice, an exponent from 0 to `e`.
- `rest` is smaller than `x`, so if you go upwards from 1, `d(rest)` is already known.

Example: `360 = 2³ · 45`, so `d(360) = d(45) · 4 = 6 · 4 = 24`.

```rust
// spf[x] = smallest prime factor of x, for 2 <= x <= n
fn smallest_prime_factors(n: usize) -> Vec<usize> {
    let mut spf: Vec<usize> = (0..=n).collect();
    let mut p = 2;
    while p * p <= n {
        if spf[p] == p {
            // p is prime: mark the multiples not marked yet
            for multiple in (p * p..=n).step_by(p) {
                if spf[multiple] == multiple {
                    spf[multiple] = p;
                }
            }
        }
        p += 1;
    }
    spf
}

fn divisor_counts(n: usize) -> Vec<u32> {
    let spf = smallest_prime_factors(n);
    let mut d = vec![1; n + 1]; // d[0] is not used
    for x in 2..=n {
        let p = spf[x];
        let (mut rest, mut e) = (x, 0);
        while rest % p == 0 {
            rest /= p;
            e += 1;
        }
        d[x] = d[rest] * (e + 1);
    }
    d
}

fn main() {
    let d = divisor_counts(5000);
    assert_eq!((d[45], d[360]), (6, 24));

    // compare with trying every number up to x
    for x in 1..=5000 {
        let slow = (1..=x).filter(|i| x % i == 0).count();
        assert_eq!(d[x], slow as u32);
    }
}
```

**When to use it.** If you only need the counts, letting every `i` add 1 to all its multiples is shorter and needs one table instead of two. The smallest-prime-factor table pays off when you also need the factorisations: dividing `x` by `spf[x]` again and again gives all its primes in at most `log₂ x` divisions.
