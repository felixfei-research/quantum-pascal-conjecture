# 同步共同父态与锐接触

2026-12-06。本次合并 Quantum Pascal 的结构继承头 `46ef860c74132fcbe01a78673443922cf4a43a2f` 与谱补偿头 `dba530b56d68e8f8721d0b22d62b86da40bb3c72`，保留两条历史的全部文件和 README 记录。

接入 CLR [f6c8af4](https://github.com/felixfei-research/carlen-lieb-reuvers/commit/f6c8af490dac799ec56ff01418e791a5704975b1) 和 Yang [be6e53a](https://github.com/felixfei-research/yang-conjecture/commit/be6e53a9b60d55894b09bc89429435b804ba9b58)。详细证明、独审与重放见 [CLR 研究包](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f6c8af490dac799ec56ff01418e791a5704975b1/research/2026-12-06/joint-structure)。

## 已核准的研究接口

完整双腿评价 Gram 有同一纯父态的充分必要资格及准确共享误差。全部线性酉协变父算符下腿在 Slater 原锐接触后，由完整 Euler 的 Ward 恒等式准确退化为旧来源合同。一个共同算符乘法缺陷母式同时生成全部阶的非线性来源，保持每个 Slater 上的整算符零接触；真实驻点族有准确非零 Schur 余块。

这并未完成一般 CLR 的足额锐比较，也没有证明新来源严格缩小全部旧锥。Quantum Pascal 的已证正性只可沿已证明的实际正映射或合同转移，不能将带符号高阶目标自动视为其正锥像。Yang 的独立输入与临界资格也保持原条件。

## 验证与范围

CLR 十一个新入口在隔离目录准确重放，包含两套完整父态／相位实现、全部1776个异常与提升列、独立210维完整矩阵及物理损耗检查。结构继承旧十六入口亦已重跑；Yang 的122正权、10完整临界项、42原始系数身份和42接触再次准确通过。完整 GT 数据、全部 N22/G13 大证书与 Lean 构建未在本轮重新生成。

无结构 CLR 继承范围仍为全粒子数二体与全部约化阶 `min(N,d−N)≤22`，包括全部 `d≤45`；纯 G13 保留其结构假设。一般 CLR 与一般 Yang 均未完成。

Quantum Pascal 既有定理、发布、Lean 源树及 Felix Dongting Fei、Chenxi Shan 的贡献归属全部保留。本次仅同步研究接口，**没有新增 Lean 声明或构建验证主张**。经典工具、各仓库及本轮研究代理的具体归属见所链接原稿。
