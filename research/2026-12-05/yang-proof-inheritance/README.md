# Yang 全次数锐预算的研究同步

## 再次推进：严格自映射与精确正权继承

固定 [Yang d1dd427](https://github.com/felixfei-research/yang-conjecture/tree/d1dd427d5e85bea37a5ae9b5baafff6bdd98fc91/2026-12-05/proof-inheritance)。任意独立复输入的原锐域扩大为

\[
q\ge\max\!\left\{\frac65(p+1)^3,\;20p^2\right\},
\qquad p\le q\le r\text{ 均为正偶数}.
\]

当 `p≥14` 时只需立方条件，最小次数没有上界。完整谱核的正负尾分别支付后，比值盒 `[1/5,5/2]` 严格内映；Brouwer 给内部正解。累积权的紧凸正多面体进一步排除线性核，故任意合法参数均能由一次有理消元准确取得完整物理正权。最后一条谱行确定正归一，实际配对接触确定原锐价格。

合法单坐标升阶可预留

\[
\gamma_p=\frac1{32}\left(\frac2{25}\right)^{p/2}
\]

倍旧物理权，继承通道仍留至少一半新权，新生两通道有显式正下界。这是一条已证明、可执行的参数继承规则；较小旧域中的更强保留率仍保持。全部有理余量和一次旧域外跨次数构造通过根线程及两份独立重放。

2026-12-05 06:37:39 UTC 再查三仓99个分支，没有外部新增研究提交。归属见 [Yang 文献记录](https://github.com/felixfei-research/yang-conjecture/blob/d1dd427d5e85bea37a5ae9b5baafff6bdd98fc91/2026-12-05/proof-inheritance/文献与归属.md)。本次扩充研究接口，没有新增 Lean 声明；一般近对角 Yang 仍未闭合。

## 后续：Rains 与 Roos 闭合整个单侧偶块代数

[Yang 后续证明包](https://github.com/felixfei-research/yang-conjecture/tree/d1928b0827d1df9ed2bfb447fd642f614eecde6a/2026-12-05/proof-inheritance) 现已证明：第一输入在固定二维／四维正交分块中逐块偶占据、第二输入完全自由时，任意维数与任意正偶混合次数均保持 Yang 原锐常数。块数、相干扇区数、各分支复系数及跨块纠缠均无额外限制。

这提供了一条可直接调用的完整终端规则。程序按第二输入的块奇偶划分正交输出；同源排空并删除奇二维平面；将全部奇四维块作为一个核心，用 Rains 的实际反对称效应控制任意纠缠奇通道，再由 Roos 任意子集函数卷积汇总。有限积的对数凹性和统一奇偶端点证明原锐支付，最后用完整 HS 收缩接回外围与全部剖面。所有常数均明确，不留下待逐次数验证的容量条件。

在到达这一更强定理之前完成的任意配对分支、仿射指数族、simplex 族与任意环境最大单占据族均保留，包括其独立显式余价。新纯符号及实际复外积核验由根线程和协作线程交叉执行；文献、已有通用 PPT 张量工具、旧 HS 压缩和本轮具体整合分别归属。

三仓后续刷新至99个分支头。CLR 的新增 [ff418318](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/ff4183181503ca9fa78e4d2f60cc8e256cf74fa0/research/2026-12-05/joint-positivity) 及62份文件在 CLR 累计分支完整继承；父 Hessian 与删除费用保持其驻点／局部最大资格。Quantum Pascal 的正式主定理、Lean 发布基准及 Felix Dongting Fei、Chenxi Shan 的作者信息保持。上述新终端规则是研究接口扩充，没有新增 Lean 定理或构建声明。

一般第一输入尚未证明可归约到逐块偶占据结构，一般 Yang 及一般 CLR 仍未由本包闭合。

## 首次同步记录

2026-12-05。接续 `2530f41df1d8e859f046a9af529fc1dc36ca546e`；Quantum Pascal 的正式数学与 Lean 发布基准仍为 `f2bb5e28325d272d37b88f7389f7b967423f6409`。本记录同步 [Yang 702a009 的新证明包](https://github.com/felixfei-research/yang-conjecture/tree/702a009169855159520f1f02324db5691a352315/2026-12-05/proof-inheritance)。

## 已完成的新增锐界

对任意正偶三次数 `p≤q≤r`，Yang 在 `q≥3(p+1)³` 的原锐界已对任意独立复输入证明。原有限谱核的准确超几何项和四条阶乘尾给出统一于最小次数的正权、`<2/5` 的对数收缩，以及每步 `(1/8)4^(−p/2)` 的可保留物理预算。最小次数增加时，两条新生通道有显式正下界。

另证明第一输入保留一个任意核心、外围偶占据时，另一输入完全自由的核心继承。既有40维全部混合种子给至多38维任意核心；若核心系数局部次数均不超过8，核心维数也可无界。总环境与混合次数均无界。Roos 的任意子集函数卷积和旧共同梯级保持原归属。

两个新结果均直接保持 Yang 原锐常数，但各有明确适用范围。一般近对角、完全无结构限制的双输入仍待证明。

## 与 Quantum Pascal 的关系

本轮把文献中的完整正交多项式递推、已证谱核与明确正预算相接；没有将特征标正性或表示空间的正算子生成直接当作原目标的足额支付。Quantum Pascal 已发布的欧几里得下降、原有理特征标序、中心乘积和有符号平移修正继续按原定理使用。

三仓98个分支头已刷新；本次没有修改正式 Lean 定理、发布稿或作者贡献，也没有重跑 Lean 构建。作者 Felix Dongting Fei、Chenxi Shan 及引用信息见仓库首页与 `CITATION.cff`。新推导、旧证明和外部文献的准确分工见 Yang [文献与归属](https://github.com/felixfei-research/yang-conjecture/blob/702a009169855159520f1f02324db5691a352315/2026-12-05/proof-inheritance/文献与归属.md)。

