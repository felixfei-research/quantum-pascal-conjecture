# CLR 同一高度与奇中央继承

2026-12-05。接续 Quantum Pascal `be3461d`，同步 CLR [`9386dbf`](https://github.com/felixfei-research/carlen-lieb-reuvers/commit/9386dbfa7d8409a91ec9ef7ea46d2f59826f9828) 及其父 `7b2d673`。本更新为跨仓研究接口；Quantum Pascal 原发布定理、Lean 源码、作者和引用保持原有归属，没有新增 Lean 声明或编译主张。

Yang 已同步同一证明与来源资格，见 [`1de0698`](https://github.com/felixfei-research/yang-conjecture/commit/1de06984610947efffa341f066f06f0fe4f2fc8d)。

## 1. 新增已证明范围

CLR 已把任意有限环境的全阶覆盖推进到 \(\min(N,d-N)\le18\)，其中包括全部 d≤37。另证明 N19 中央九体／十体、N20 中央十体，以及 N21 中央十体／十一体的原锐界。普通锐界均适用于纯态和混态；内部阶等号只有纯 Slater。全部粒子数二体及其他历史覆盖保持有效。

十九及二十一粒子中央还具有纯态相对缺口：

\[
\Delta_{19,9}=\Delta_{19,10}\ge\frac{2431}{10}(19-P_1),
\qquad
\Delta_{21,10}=\Delta_{21,11}\ge\frac{8398}{11}(21-P_1).
\]

这些相对界保持纯态资格。没有证明 N20、N21 全阶；一般任意阶 CLR 和一般 Yang 仍未完成。

## 2. Pascal 身份与实际删除预算

令
\[
g_{N,k}(s)=1-\binom Nk^{-1}\sum_a(-1)^a\binom sa^2\binom{N-s}{k-a},
\qquad\tau_s=s(s+1).
\]
二十一粒子中央的准确身份是
\[
462g_{21,10}(s)-(462-\tau_s)g_{20,10}(s)=\tau_s,
\quad s=0,2,\ldots,20.
\]

第二项的非负性来自 **已经独立证明的 N20 普通缺口** 经真实共同删除拉回；它不是在每个自旋上单独要求原谱多项式非负，也没有给删除态附加父最大点的 Euler 资格。这个实际来源是把组合恒等式变成不等式的必要环节。

二十粒子母证明保留同一个完整极值高度 \(\rho\)，把稳定余算子准确写成 \(R(1)+(\rho-1)S\)。两组全部稳定块和主子式都已精确通过。任意参数的一般来源资格成立，并不自动给出任意参数的 PSD 乘子；这仍是统一推广的主要义务。

## 3. 验证与入口

- [十八粒子全阶、实际高度与完整重放](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/9386dbfa7d8409a91ec9ef7ea46d2f59826f9828/research/2026-12-05/extremal-compensation)：六份主证，3256 个严格正主子式与 6 个准确零式，两套精确组装。
- [N20/N21 中央、普遍接口与文献边界](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/9386dbfa7d8409a91ec9ef7ea46d2f59826f9828/research/2026-12-05/height-propagation)：1341 个正主子式、唯一零式，独立无缓存 N20/N19 重建；全自旋奇中央身份用 Fraction 独核。

有限高度区间的 Bernstein PSD 乘子插值和共同 Euler 核为未来证明提供准确接口。它们保留实际矩阵方向，不能用形式系数正性或一般 Pascal 数值比较代替。

Felix 的跨猜想共同生成与联合补偿方向保持原始归属；本轮具体 CLR 证书和核验归对应仓库协作记录。经典 Pascal、Hahn、Bernstein、CAR 与原 Quantum Pascal 证明不重新认领。
