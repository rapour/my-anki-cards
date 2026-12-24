You need the number of divisors of **every** number from 1 to `n`. What is simpler and faster than factorising each number, and what does it cost?

---

Turn the question around. Instead of finding the divisors of each number, let every `i` add 1 to all of its multiples `i, 2i, 3i, ...`. At the end, `count[x]` has received one 1 from each divisor of `x`.

```rust
// count[x] = number of divisors of x, for 1 <= x <= n
fn divisor_counts(n: usize) -> Vec<u32> {
    let mut count = vec![0; n + 1];
    for i in 1..=n {
        for multiple in (i..=n).step_by(i) {
            count[multiple] += 1;
        }
    }
    count
}

fn main() {
    let count = divisor_counts(1_000_000);
    assert_eq!(count[1..=9], [1, 2, 2, 3, 2, 4, 2, 4, 3]);
    assert_eq!(count[72], 12);

    // each addition put one 1 into the table, so the total is
    // the number of additions made
    let additions: u64 = count.iter().map(|&c| c as u64).sum();
    assert_eq!(additions, 13_970_034);
}
```

**Cost:** `n/1 + n/2 + n/3 + ... + n/n`, which is about `n · ln n`, so `O(n log n)`. For `n = 10⁶` that is about 14 million additions, and no divisions. Factorising each number by trial division is `O(n√n)` in the worst case.

- **Sum of divisors:** add `i` instead of 1.
- **Caching a one-number function does not help.** Each number from 1 to `n` is asked for only once, so the cache never has the answer already.
- **Memory:** one counter per number. For `n = 10⁹` that is 4 GB with `u32` counters, so for a large `n` first check whether the problem really needs the whole table.
