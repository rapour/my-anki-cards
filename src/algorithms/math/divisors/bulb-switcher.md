LeetCode 319 *Bulb Switcher*: `n` bulbs in a row are all off. In round 1 you switch every bulb, in round 2 every 2nd bulb, in round 3 every 3rd bulb, and so on up to round `n`, which switches only the last bulb. Switching turns an off bulb on and an on bulb off. How many bulbs are on after `n` rounds (`0 ≤ n ≤ 10⁹`)?

---

**`⌊√n⌋`**, the number of perfect squares from 1 to `n`.

1. Round `i` switches bulb `x` exactly when `i` divides `x`. So bulb `x` is switched once for each of its divisors.
2. It starts off, so it ends on only if it has an **odd** number of divisors.
3. Divisors come in pairs `a` and `x / a`, so their number is even, unless `a = x / a` for one of them. That happens only when `x` is a perfect square.

For `n = 10`, bulbs 1, 4 and 9 stay on, so the answer is 3.

```rust
fn bulb_switch(n: u32) -> u32 {
    n.isqrt() // the square root, rounded down
}

// the rounds as described, to check the formula
fn simulate(n: usize) -> u32 {
    let mut on = vec![false; n + 1]; // on[0] is not used
    for round in 1..=n {
        for bulb in (round..=n).step_by(round) {
            on[bulb] = !on[bulb];
        }
    }
    on.iter().filter(|&&b| b).count() as u32
}

fn main() {
    assert_eq!(bulb_switch(10), 3);
    assert_eq!(bulb_switch(99_999_999), 9_999);
    assert_eq!(bulb_switch(1_000_000_000), 31_622);
    for n in 0..=500 {
        assert_eq!(bulb_switch(n), simulate(n as usize));
    }
}
```

**The trap:** counting the divisors of every number up to `n` in a table and then counting the odd ones is correct, but it runs out of memory. With 8-byte integers, `n = 10⁹` needs 8 GB. The question only asks whether each count is odd, and that needs no table.

Without an integer square root function, count up while `i * i <= n`. That takes at most 31,622 rounds.
