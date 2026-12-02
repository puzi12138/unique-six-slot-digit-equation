# A six-slot digit equation with a unique solution

**English** · [简体中文](README.zh-CN.md)

Fill each square with a decimal digit. The first digit of each two-digit number must be nonzero, and the six slots together must use exactly three distinct digits.

```math
\Box^{\left(\Box\Box-\Box\right)}=\Box\Box.
```

The unique filling uses the digits {1, 8, 9}.

```math
9^{11-9}=81.
```

This gives a six-slot upper bound for the corresponding entry in Erich Friedman's June 2012 Math Magic puzzle. [Original puzzle and table](https://erich-friedman.github.io/mathmagic/0612.html)

- [Proof of uniqueness](proofs/unique-digit-equation.md)
- Run `python code/verify_digit_equation.py` with Python 3 to check all 9,000 choices for the base and exponent digits. [Verification script](code/verify_digit_equation.py)
