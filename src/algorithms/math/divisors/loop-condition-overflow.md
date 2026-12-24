A trial division loop runs while `i * i <= n`. When does this condition overflow, and how do you write it so that it cannot?

---

Write **`i <= n / i`**. For positive integers it is true exactly when `i * i <= n`, and a division cannot overflow.

`i * i` overflows when `n` is close to the largest value of its type and has no small factors, so that `i` gets as far as the square root of that maximum. For `u32`, the first square that does not fit is `65,536² = 2³²`. The prime `4,294,967,291` (just below 2³²) gets the loop there:

- in a debug build, Rust panics with *attempt to multiply with overflow*,
- in a release build, `65,536 * 65,536` wraps around to 0. Since `0 <= n`, the loop does not stop at the square root, and goes on for about 4 billion more rounds.

```rust
fn count_divisors(mut n: u32) -> u32 {
    let mut total = 1;
    let mut i = 2;
    // not i * i <= n, which overflows at i = 65_536
    while i <= n / i {
        let mut e = 0;
        while n % i == 0 {
            n /= i;
            e += 1;
        }
        total *= e + 1;
        i += 1;
    }
    if n > 1 {
        total *= 2;
    }
    total
}

fn main() {
    assert_eq!(count_divisors(4_294_967_291), 2);

    let i: u32 = 65_536;
    assert_eq!(i.checked_mul(i), None);
    assert_eq!(i.wrapping_mul(i), 0);

    // the two conditions agree when nothing overflows
    for n in 1..=300u32 {
        for i in 1..=300u32 {
            assert_eq!(i <= n / i, i * i <= n);
        }
    }
}
```

The same happens with wider types, only later:

| Type of `n` and `i` | First `i` whose square does not fit |
|---|---|
| `u32` | 65,536 |
| `i64` | 3,037,000,500 |
| `u64` | 4,294,967,296 |

In C++ or Java there is a second trap: with a 64-bit `n` and a 32-bit `int i`, `i` itself can overflow at 2³¹. Give `i` the same type as `n`.
