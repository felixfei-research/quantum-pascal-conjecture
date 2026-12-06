# Yang 真实费用与极值均值消元

接续本仓 `a609b161d5b096f54389c2027c76df1a791bebaf`，同步 Yang [`64ddba36411f996479b990e50d6dca52a597ac68`](https://github.com/felixfei-research/yang-conjecture/commit/64ddba36411f996479b990e50d6dca52a597ac68)。

[完整五篇证明、三项精确入口及贡献归属](https://github.com/felixfei-research/yang-conjecture/tree/64ddba36411f996479b990e50d6dca52a597ac68/2026-12-05/structural-proof/adjacent-transfer/ordered-middle/sharp-budget)。

## 已审定的接口

任意正偶混合次数的四格上层费用等于同一总 Gram，下层费用由实际 CAR 融合行接入中路。中路的三阶 Haar 六项与条件方差恒等价格全部明确。融合范数以原输入的一体、二体纯度表示；二体 CLR 的最终全态定理可直接使用，证明中属于 CLR 自己极大点的 Euler／Hessian 没有被迁移。

在原 Yang 真实纯乘积极大点，固定另一腿的 Euler 方程使端点均值和非对易均值交叉准确消去。平衡同源情形进一步得到实际一体轨道像上完整 Gram 的四分之一价格；完整切向帽与轨道准确取等分别证明，正常缺陷始终保留。

剩余原目标是三个切割共同支付二体端点的条件方差及混合带次数残差。**一般 Yang 仍未完成，本次不增加普通 Yang 或 CLR 参数覆盖，也不新增 Lean 声明。** 已证全次数正权、偶块自由伙伴定理与本仓原有成果保留各自资格。

## 核验与继承

上游实际核验包括 324 个复接收矩阵条目、3375 个真实 CAR 输入列及完整 120 列交换子；新非实四形式另覆盖 784 个空穴 RDM 条目、784 个包映射及 61 个两次删除系数。执行、独立重放与数学静审分别记在上游 reviews.json；本次同步不将它们重新计为本仓执行。

上游冻结清单载荷为 14 件、71,589 bytes，SHA-256 与 Git blob 均有记录；后继 normal-closure/ 不属于本批冻结结果。全部既有文件与原贡献署名保留。
