# 三源临界传递与全阶共同生成

接入 Yang [89246d5](https://github.com/felixfei-research/yang-conjecture/commit/89246d55694f47d9a7d984ff91a260315f316be5) 与 CLR [b8e098d](https://github.com/felixfei-research/carlen-lieb-reuvers/commit/b8e098ddcf1bad651b2dfe40d956cf6d62e72f25)。本次合并 Quantum Pascal `46ef860` 与 `dba530` 两条父历史，保留既有全部定理、形式化文件、版本和作者归属。

## 已有准确生成如何接入新结果

Yang 的实际固定次数三源外乘给出完整正核 `Q=R†(I−Swap)R`。真实全局极大者的三个普通部分转置都为正，零迹因此成为完整临界零行。此结论对任意允许正偶混合次数成立，独立复输入没有被改成同一个或实输入。只有平衡对称三线性情形使用 Banach 范数归约。

完整 GT／Weyl 交叉实际生成；`p=q=r=8,d=24` 的122项严格正有理权与10项临界行准确给原平方常数 `980/99`。该参数已经在旧已证范围内，故不是新增参数覆盖。原始10,383系数、42个系数恒等式及全部正号独立重放通过。

新的完整 Cartan Slater 包保持全部 PPT，并有任意输入型的准确价格。任意偶包的完整临界传递由外代数的偶导子和 Vandermonde 恒等式推出：两条完整转移、全部中间分配及空穴项必须共同保留。它把 Pascal 类准确生成用于同一物理来源和完整路径Gram，尚未证明全参数三切割的原锐系数能够统一支付。

CLR `c3b4d1` 的全阶原始链、HS二项式权、纯度共同生成及相邻张量固定像也已完整继承。全态恒等式与共同最大点预算保留不同资格。一般 Yang 和一般 CLR 都尚未完成，准确递推身份没有被当作一般锐正性的替代。

## 核验与来源

Yang新包的222件载荷逐Git blob/SHA256核对，连清单共223件新增文件。主代理实际重放正权、完整交叉、固定次数共同核、54,880列临界传递和12条自由符号身份。跨仓独立重放完成Yang联合生成五入口、CLR N22八案无缓存及15,152主子式、最新谱五入口和结构继承十六入口。

完整证明、机器回执、未恢复文件说明、有限检查点范围与作者分工见[Yang固定提交总入口](https://github.com/felixfei-research/yang-conjecture/blob/89246d55694f47d9a7d984ff91a260315f316be5/2026-12-05/structural-proof/README.md)及[三仓资格说明](https://github.com/felixfei-research/yang-conjecture/blob/89246d55694f47d9a7d984ff91a260315f316be5/2026-12-05/structural-proof/三仓继承.md)。

本提交没有新增 Lean 声明，也没有声称重跑原 Lean 构建。Quantum Pascal 原作者及既有形式化的贡献归属保持不变。
