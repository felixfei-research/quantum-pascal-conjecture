# Yang 共同正性与原锐费用

日期：2026-12-06。合并本仓 6f891099bfe773e3778cb4820c7580d3abaf4f81 与 a2813c7b5ce9c8942c62e7570e0ee08044ac2a56，同步 Yang [b0390b1ebfe2f9da8f317a952aa422df48e43e4c](https://github.com/felixfei-research/yang-conjecture/commit/b0390b1ebfe2f9da8f317a952aa422df48e43e4c)。

**本次是解析研究接口同步。一般 Yang 原猜想尚未证明；Quantum Pascal 原正式定理、作者及形式化范围保持不变。**

## 1. 一个共同映射生成全部指定 cut 的 PPT

对任意有限多腿分次空间，令 \(P=P_N\)、\(Q=I-P\)，给定 \(\rho=P\rho P\succeq0\)。存在保留原主块、同时满足全部指定 PPT 的共同扩张，当且仅当每个 \(P\rho^{\Gamma_J}P\succeq0\)。可行时，同一个固定线性 CP 映射
\[
\mathcal F(\rho)=\rho+\tfrac12\operatorname{Tr}(\rho)Q
\]
适用于整个精确可行锥。归一化价格为 \(1+\operatorname{rank}(Q)/2\)；归一后原主块同步缩小。这里的输出 PPT 保证限于该锥，不能升级为任意旁系下的完全 PPT 保持通道。

必要性保留各 cut 的局部次数产品压缩；没有将一般扩张错误地写成 \(PX^{\Gamma_J}P=P\rho^{\Gamma_J}P\)。额外临界零行仍须在同一共同扩张上保持。

## 2. 全阶最优共同临界补全与零外费用分离

对任意 \(k\ge1\)，在真实 \(d=2(k+3)\) 外空间中，将同一个二粒子 Slater 包创建到三条腿，得到次数
\[
(2k+2,2,2),\quad(2k,4,2),\quad(2k,2,4)
\]
的三个正交单位路径。等系数相干主块的迹为 1。

所有保留该主块的共同 PPT 扩张，最低总迹准确为 \(9/4\)，最低新增迹为 \(5/4\)；一个共同相位平均的完全可分扩张达到下界。该下界允许任意外部状态及交叉项，超出只优化标量噪声模板的范围。

同一个最优扩张还满足直接在实际偶 Fock 空间构造的全部三个完整相干临界核。每个 cut 的临界费用在主块上为 \(-4/3\)，在外部块上为 \(+4/3\)，合计才为零。完整顶目标为 3，而按原各局部次数 Yang 常数计价、在总次数外延为零的预算与目标之差为
\[
-\frac{k+17}{3(k+3)}<0.
\]
因此完整 PPT、完整相干临界性与最优共同补全，仍不能使外部费用免费消失。此构造混合局部次数，不是固定局部次数 Yang 猜想的反例；原空间共同正权路线仍未被排除。

## 3. 接续 64ddba3 的中路与端点预算

新分析完整继承 [Yang 64ddba3](https://github.com/felixfei-research/yang-conjecture/tree/64ddba36411f996479b990e50d6dca52a597ac68/2026-12-05/structural-proof/adjacent-transfer/ordered-middle/sharp-budget) 的真实四格、融合 CAR、均值消元与正常缺陷，继续在原固定局部次数的实际纯极大点上工作。

在正偶 \(p\)、\(d=3p\) 的真实平衡同源全局极大点，记
\[
\Gamma=\Gamma_2(x),\quad P=\operatorname{Tr}\Gamma^2,\quad
Q_3=\operatorname{Tr}\Gamma^3,\quad
R=P-\frac{\binom p2^2}{\binom d2},\quad
\lambda=|T(x,x,x)|^2.
\]
中路恒等价、目标价与接收价现已化为同一二体纯度的准确身份：
\[
\frac{\langle V_{\Omega_A}-V_G\rangle}{\lambda}
=\frac{7d^2-9}{162(d-1)}
-\frac{d+2}{d^3(d+1)}R.
\]
所以用二体缺陷 \(\Delta_2=\binom p2-P\) 表示时，其系数准确为
\(\lambda(d+2)/[d^3(d+1)]>0\)。这是同一通道的价格压缩，不能重复登记为额外退款。

端点的两个 Haar 混合矩也已准确接到 \(P,Q_3\)，但端点预算保留带系数的 \(Q_3\) 与同一个实际正常 Gram 缺陷 \(R_N\ge0\) 的组合。丢掉 \(R_N\)，或给各端点独立最优来源，都不能代替三割共同支付；一般混合次数的 \(\Delta_{bc}\) 完整 Gram 也仍须保留。

新增全参数结果进一步保留任意混合次数真实极大来源的完整两端点／总行 Schur 恒等式：全部端点共用同一空穴 Γ₂ 核及其伪逆，保留全部交叉；平衡情形下，正常退款 R_N 与端点 Schur 方差之和具有同一准确非负价格。它没有给出 R_N 的独立下界，也尚未支付一般 Yang 的原锐缺口。

CLR 已证全态二体界可以用于这里的实际 \(P\)。真实纯平衡极大点的 Euler、切向帽与来源像资格不能加入任意线性 PPT 来源；多次数补全不能冒充这些固定次数输入。一般 Yang 的原锐联合匹配尚未完成。

## 4. Quantum Pascal 形式化与原作者

本仓 lean/ 目录的 29 个工程文件（含 21 个 .lean 源码）已与原基线 f2bb5e28325d272d37b88f7389f7b967423f6409 逐 Git blob 核对，完全相同。本次不新增或修改 Lean 声明，不声称重跑 Lean 构建，也不把 rational character order 改称任意算子 PSD。

Quantum Pascal 的原发布归属 Felix Dongting Fei、Chenxi Shan 保持。新联合补全及分级费用结果是外部解析接口；实际正性仍需相应共同映射、支撑和预算资格。

## 5. 旧同步 provenance 的三字段勘误

以下记录固定父提交中已有两份 source.json 的对象混淆；保留冻结文件原字节，仅在本新同步说明中给出正确引用。Yang 证明提交和路径未改变。

1. 2026-12-05/yang-transfer/source.json 的 yang_manifest_sha256 原为 60720464c7a67dec5b6548333be9061b6da9dd275c8f7b5e113b259fe69d0e7d。它实际是 CLR 对应同步 source.json 的 SHA-256；正确 Yang 4b45553 manifest 值为 15865b50b9d6e96232bea206e05c915dfe655ca3c706ccb7dd56042b23691f6a。原 Git blob 7519a60fe3114918f5100f83a6cc02c2ffab13e8 正确。
2. research/2026-12-05/yang-coherent-blocks/source.json 的 yang_manifest_blob 原为 ed57c13a2dff149442b72c6b5cd8a042a89e2a54。正确 Yang 665fa70 manifest 的 blob 为 7dedcf8e5d9429c7d256b925f4c74049e2a88afb。
3. 同一文件的 yang_manifest_sha256 原为 b4dde6e3f3c4c809efe2682657a88c0addf17042146eff6c603b5490f0033c72。正确值为 0ea889e6a107ea9599246578f7c73c000eb7c78b48245cc4611bedf1a680505f。原第二、三字段共同指向 CLR 对应同步 source.json 自身。

三个正确值均由固定 Yang 原 manifest 的 UTF-8 字节实际复算；两个误填对象也由对应 CLR 文件复算确认。最新 64ddba3 sharp-budget 的两仓同步清单正确。完整记录见 source.json 及新 Yang 包的三仓同步审查。

## 6. 并行共同父态与非线性接口

本次还合入 CLR [f6c8af4](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f6c8af490dac799ec56ff01418e791a5704975b1/research/2026-12-06/joint-structure)、Yang [be6e53a](https://github.com/felixfei-research/yang-conjecture/tree/be6e53a9b60d55894b09bc89429435b804ba9b58/2026-12-06/joint-structure) 与 Quantum Pascal [a2813c7](https://github.com/felixfei-research/quantum-pascal-conjecture/tree/a2813c7b5ce9c8942c62e7570e0ee08044ac2a56/research/2026-12-06/joint-structure) 的并行历史。

CLR 新包完整刻画双腿评价 Gram 来自同一纯父态的资格及准确提取误差；全部线性酉协变父算符下腿在 Slater 零接触后，由完整 Euler/Ward 准确成为旧上腿的合同复制。其共同乘法缺陷
\[
\mathcal D_\rho(x,y)=\mathcal L_\rho(x)\mathcal L_\rho(y)
-\operatorname{Tr}(\rho)\mathcal L_\rho(x+y+xy)
\]
生成全阶非线性来源，在所有 Slater 上整算子为零；实际驻点族的严格正 Schur 余块证明逃离上述合同退化。它是五副本来源；其标量切片准确返回旧预算，没有新增一份退款，也尚未证明严格缩小全部旧来源锥。

这些资格不能直接移植为 Yang 锐证书。CLR 的纯度驻点不等于 Yang 极大点，CLR 完整双 Hom 父态像不等于 Yang 三源临界 PPT 锥；Yang 原锐配对幂通常非 Slater，新缺陷在其上一般不为零，仍须核准配对接触及同一预算。实际偶阶纯父态的内部峰还排除了简单同奇偶标量单调继承；完整纯损耗界也不能逐系数推出一般 CLR。

本轮 Yang 的同步代理实际运行固定 CLR 包的 replay.py：核准 37 件载荷，十一入口在隔离目录以精确算术全部通过，完整 JSON 与原回执相同。其执行者和范围记入 source.json。上游先前的十六结构入口与 Yang 正权回执按固定文件继承，本次不将其登记为这次十一入口重放的一部分。

## 核验与归属

完整解析证明、精确符号核验、实际复外代数校准及独立审查，分别见 [Yang 固定新包](https://github.com/felixfei-research/yang-conjecture/tree/b0390b1ebfe2f9da8f317a952aa422df48e43e4c/2026-12-06/sharp-positivity)。Yang 数学结果继承该包已记录的执行与审查；本次额外实际重放的 CLR 十一入口与其明确分开。source.json 固定提交、清单哈希、实际执行者及适用范围。

Felix 的完整来源、联合生成、共同补偿与原锐继承研究方向保持原归属。半迹谱界归属于 Rana，固定次数 PPT 分块先例归属于 Benatti–Floreanini–Marzolino，经典 W 态完全可分稳健性 \(9/4\) 归属于 Hayashi 等人；本轮实际外空间接口、PPT 固定主块下界、预算分离及中路／端点推导按 Yang 原文分别署名。既有 CAR、Haar、Schur、Hodge 等经典方法不重新认领。
