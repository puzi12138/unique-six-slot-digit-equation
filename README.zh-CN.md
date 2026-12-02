# 一道只有一个解的六格数字方程

[English](README.md) · **简体中文**

每个方格填一个十进制数字。两位数不能以 0 开头，六个格子合计必须恰好用到三种不同的数字。

```math
\Box^{\left(\Box\Box-\Box\right)}=\Box\Box.
```

唯一填法恰好使用 1、8、9。

```math
9^{11-9}=81.
```

这个构造为 Erich Friedman 2012 年 6 月 Math Magic 题目中的相应表项给出了六格上界。 [原题及答案表](https://erich-friedman.github.io/mathmagic/0612.html)

- [唯一性证明](proofs/unique-digit-equation.zh-CN.md)
- 在仓库根目录运行 `python code/verify_digit_equation.py`，复核底数和指数部分的 9,000 种填法。 [复核程序](code/verify_digit_equation.py)
