# 同步文献方法与共同下降

2026-12-06。本次固定 Yang `eb0ffe5c90ab9f90d768a4f4c27c36c6d6b81421` 与 CLR `a2a863367886e0461e9e1c1497ddcfa9ae8c9221`，接续 Quantum Pascal 的谱核、正变换及原始链来源规范。

## 完整数学交付

- [Yang 完整证明包](https://github.com/felixfei-research/yang-conjecture/blob/eb0ffe5c90ab9f90d768a4f4c27c36c6d6b81421/2026-12-06/literature-structure/README.md)
- [CLR 完整证明包](https://github.com/felixfei-research/carlen-lieb-reuvers/blob/a2a863367886e0461e9e1c1497ddcfa9ae8c9221/research/2026-12-06/literature-structure/README.md)
- [七入口孤立复跑回执](https://github.com/felixfei-research/yang-conjecture/blob/eb0ffe5c90ab9f90d768a4f4c27c36c6d6b81421/2026-12-06/literature-structure/verification.json)
- [全部源分支、完整树及历史分歧](https://github.com/felixfei-research/yang-conjecture/blob/eb0ffe5c90ab9f90d768a4f4c27c36c6d6b81421/2026-12-06/literature-structure/sources.json)

本轮实际重建 Roos 子集卷积、CLL／BCELM 热流、Matrix Trickle-Down、最新 Bochner 和 Lorentzian 方法，并参考 SS-SCX 的 de Wolf 共同 section 下降。得到：

1. 完整 CAR 纤维的交叉算子整体相消、原 Yang 锐缺口的保常数降二，以及全部有序删除阶的共同曲率身份。
2. 公共配对域的总曲率，准确分成原锐阈值、正热耗散及复相位损失；左边包含全部破对删除后代。
3. 真正正交块乘积输入的全阶曲率正分解，跨块项是剩余次数比例差的平方。Roos 给原常数的非循环超乘性。
4. 每个轨道基中的占据多项式均 Lorentzian，当且仅当纯态为 Slater。
5. 真实评价行列式的同步 Schur 下降；单模式物理替代的准确正余项、完全占据充要条件，以及保留全部模式的完整 Gram 等距桥。

这些结果是直接结构推导和方法接合；没有新增无结构原锐参数覆盖。一般 Yang、一般 CLR，以及由共同余量达到原锐阈值的剩余比较仍未证明。

## 来源合流与资格

本仓原有 11 个可见分支头全部作为合流父提交保存，完整树均已核准。当前研究树以 `bdaa3bb0b65ced5eed525d4f8024db16a6379fcc` 为基础；12 个缺失历史路径按原 Git blob 补齐。当前数学文件保留，旧根说明的版本及来源明确记录，最新三条研究线的新增说明取并集。三仓合计核对131个源头。

Yang／CLR 的七个新入口以整数、有理数或符号运算在独立目录全部通过，与冻结回执逐字段相同。历史的大型验证包没有重新执行，不记作本轮新核验。

Quantum Pascal 原定理、原作者贡献、全部 Lean 源文件及发布材料按原版本保留。本次没有新增 Lean 声明或构建主张。Felix 的共同来源、整体消元、无损继承方向，以及成熟文献作者和 SS-SCX 的方法归属均保持。
