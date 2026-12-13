# 分组乘性扰动下的最短路稳定性

给定一条名义最短路，判断另一条路能否在分组乘性扰动下追平或击败它。论文研究两边组的算法与细粒度复杂度、三边组的 NP 完全性，以及精确失稳半径和最大遗憾。

- [英文论文 PDF](output/pdf/shortest-path-stability.pdf) · [LaTeX 源码](output/pdf/shortest-path-stability.tex)
- [结果、证明和复现说明](proof-package/README.md) · [详细证明](proof-package/proof.md) · [相关工作](proof-package/prior-work.md)
- [Lean 源码](proof-package/lean/ShortestPath/) · [Lean 核验记录](proof-package/lean-check.txt)

## 核验 Lean 证明

在已安装 Elan 的环境中，使用仓库固定的 Lean 4.36.0 工具链。

```sh
cd proof-package
lake build
sh check-lean.sh
```

四个 Lean 模块核验分组代价公式、前向绕行引理、最大割归约的代数部分和前沿宽度恒等式。完整的图构造与复杂度分析见论文及证明稿。

## 重建 PDF

在仓库根目录使用 TeX Live 和 `latexmk`。

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=output/pdf output/pdf/shortest-path-stability.tex
```
