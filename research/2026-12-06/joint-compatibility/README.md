# 完整非线性响应与预算接口

2026-12-06。直接接续 Quantum Pascal `a2813c7b5ce9c8942c62e7570e0ee08044ac2a56`，完整保留其合并的 `46ef860` 与 `dba530b` 两条历史及所有 Lean 文件。

本次固定同步：

| 仓库 | 提交 | 研究入口 |
|---|---|---|
| CLR | [daa0833](https://github.com/felixfei-research/carlen-lieb-reuvers/commit/daa0833d85787c6ebaa40e988d775aff202a1513) | [矩阵桥、独审与完整费用](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/daa0833d85787c6ebaa40e988d775aff202a1513/research/2026-12-06/joint-compatibility) |
| Yang | [cfdab64](https://github.com/felixfei-research/yang-conjecture/commit/cfdab6423d11f655be6df6ad4aa3d38d0bfe31d7) | [同步资格](https://github.com/felixfei-research/yang-conjecture/tree/cfdab6423d11f655be6df6ad4aa3d38d0bfe31d7/2026-12-06/joint-compatibility) |

CLR 的全阶非线性母式系数已通过正常序 CAR 准确连接同一个父态的原始净删除响应。完整 Euler 投影保留非交换矩阵次序；完整 Hessian 拉回仅依赖输出投影 `QY`，而最小范数分解保留可见矩阵及收缩核内的真实费用，两者共同等于原响应预算。

同一个 CAR 热生成元还生成全部约化提升多项式，但归一生成族的半群／热流混合候选存在严格边界。相干态文献的共同条件化可准确迁移为相邻阶预算，真实父态的输出谱表明不能用全凸谱序替代逐阶二范数目标。这些结果都保留了各自的全态、驻点及形式模型资格。

新四入口隔离重放均通过；此前十一入口共同结构包、旧结构十六入口及 Yang 正权核验仍分别冻结。**一般 CLR 与一般 Yang 仍未证明，本次没有新增原锐参数范围。** 当前剩余核心为真实超界共同最高点上的足额费用比较。

本次只增加固定研究接口与导航，不新增 Lean 声明，不声称进行了 Lean 构建。Quantum Pascal 中已有形式化结论保持其原文件和验证边界。Felix 的研究方向、上游谱与预算、标准工具和本轮推导归属均沿用固定主稿。
