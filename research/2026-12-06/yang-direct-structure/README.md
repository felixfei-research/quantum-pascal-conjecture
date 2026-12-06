# Yang 直接结构与 Quantum Pascal 接口

2026-12-06。同步 Yang 的[直接结构证明包](https://github.com/felixfei-research/yang-conjecture/tree/c1b2b774bdd42846f4347a05e3bcc4944e8ad1b7/2026-12-06/direct-structure)，固定提交 c1b2b774bdd42846f4347a05e3bcc4944e8ad1b7，对应 [PR #11](https://github.com/felixfei-research/yang-conjecture/pull/11)。

一般 Yang 仍未完成。本次保留 Quantum Pascal 已有证明与全部形式化文件，接续三条并行历史。

## 可复用的继承机制

Quantum Pascal 已有的共同外因子、完整有符号支撑和 Euclidean descent 提供三个不同环节：共同因子使差式仍来自同一实际对象；支撑对齐使内层差准确成为较低参数目标；严格下降负责终止。三者须同时保留，不能只取标量系数递推。

Yang 新稿按此要求建立共同来源上的传递。显式 SL 归一流使非零顶积目标不降，并在闭包中得到真实共同平衡代表；二次矩缺陷可由同一流的正积分无损消去。联合质量流允许各输入保留各自实际乘子，无须将它们误压成一个固定线性算子。

共同二维截面中，三切割的质量预算已得到全参数正分解；全部奇路径由同一个二维框架产生。一般 Yang 还缺完整奇偶输出块的原锐正性比较。正系数恒等式必须经过已证明的保正评价才能迁入此外代数问题；Quantum Pascal 不自动提供任意 RDM 的联合正性。

SS-SCX 在 de Wolf PR #13 的共同见证截面保留全部相关来源并同时降阶。Yang 包给出有明确见证前提的共同商映射；共同一体平衡本身不蕴含该湮灭前提。

## 后续：完整输出与保正评价

后续[共同输出与继承边界](https://github.com/felixfei-research/yang-conjecture/tree/c1b2b774bdd42846f4347a05e3bcc4944e8ad1b7/2026-12-06/direct-structure/joint-output)将全部六条奇路径和偶奇交叉纳入同一逐平面 Hodge 身份；双占据分量虽可准确消元，但自由完成通常破坏全空间共同平衡。只限制平面占据迹平衡仍与原 Yang 等价。

正系数下降的算子评价须保留实际乘法资格。同父态 RDM 的 Jordan 乘积可以不定，原多线性次数的全纯固定 PSD 回拉也不能逐点表达原锐缺口；另有固定逆次数权伴随源的精确平衡负族。这些结论明确了已证 CP / Pascal 接口的边界，没有削弱或改动 Quantum Pascal 原形式化定理。

## 合并与形式化边界

以 bdaa3bb 为完整基础树，接续 038a710、634b1e7 的并行历史；12 个缺失文件沿用原 Git blob，README 各分支新增节与旧正文保留。

lean 目录原有 29 个文件，其中 21 个 .lean 源码，全部保持原 blob。本次没有新增 Lean 声明，没有运行 Lean 构建，也不把旧构建日志当成本轮构建回执。

Yang 的十三个隔离精确入口（主包十项、增补三项）与解析审查属于其直接结构包。本同步只提供固定来源和方法适用边界；没有将一般 Yang 形式化完成。

完整提交、文件树和继承条目见 source.json。
