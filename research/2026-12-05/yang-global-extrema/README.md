# Yang 全局极值结构与 CLR 完整约化谱同步

不可变来源：[Yang e38202b](https://github.com/felixfei-research/yang-conjecture/tree/e38202b6a5aa3511d18d31d9ab2c12df629f51db/2026-12-05/global-extrema) · [CLR d40192d](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/d40192de157db4b3397cf039be6aed2473359e42/research/2026-12-05/yang-global-extrema)。

2026-12-05。本记录接续最新的结构闭合研究接口。Quantum Pascal 的原 rational character-order 定理、作者署名、论文和 Lean 发布完整保留；本轮没有新增 Lean 定理或重建声明。

## 已核准的相关研究

Yang 全局极值线程证明以下完整结构结论，并保留一般原猜想未完成的范围说明。

- 第一输入在固定正交模块中各恰占一粒子，模块维数无上限、伙伴完全任意时，三个半次数至少二的平方容量至多原 Yang 常数的 `3/π`；至少三时改进为 `20736/30625`。每块至多五维时相应系数进一步改善为 `108/125` 和 `244944/390625=0.62705664`。
- Euler 方程因而排除真实全局最大态靠近这些单占据空间：三个半次数至少三时，每个任意维单占据空间之外至少有 `9889/30625` 的范数平方质量；每块至多五维时至少有 `145681/390625`。
- 任意两份非正交 Slater 及其 border 极限的全 Fock 外乘范数恰等于输入范数。固定单占据父态的所有 RDM 块准确为张量 Schmidt 约化块，由此得到任意局部维数、任意粒子数的全阶 CLR，内部等号仅 Slater。
- border rank 至多 `R` 的偶次数形式满足最高外幂界 `(R!)²/Rᴿ`，附完整等号及稳定性。Kempf–Ness 的指定轨道最小范数和四平面正规形把平衡三次极值排除扩至全部 border rank 至多四。
- 完整单层 PPT 松弛已在一个无界参数族中精确求解；最小平衡 `(4,4,4)` 点的值为 Yang 目标的 `49/36`。该 PPT 态不是实际产品来源，这不是原猜想反例。

## 与 Quantum Pascal 的准确关系

Quantum Pascal 已证的字符序与移位恒等式仍可用于合法共同谱坐标的代数组织。它本身不提供一般 Yang 所缺的占据型间相干控制，也不替代 CLR 同一父态的全谱预算。当前没有从这些新结构定理推导一个新的 Quantum Pascal 形式化命题。

Yang、CLR 的完整证明、精确有理核验与不可变来源记录由本目录的 `同步清单.json` 指向。保留既有研究接口与全部历史证明；本轮外部研究结果的适用条件不被省略。
