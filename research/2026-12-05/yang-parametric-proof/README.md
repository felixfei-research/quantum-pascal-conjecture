# Yang 参数证明的跨项目同步

2026-12-05。Quantum Pascal 的原有理特征标序证明、中心乘积恒等式和带符号平移修正继续以 f2bb5e28325d272d37b88f7389f7b967423f6409 为已发布基准。本次仅增加跨项目研究记录。

## 已完成的 Yang 进展

[Yang 250cc80](https://github.com/felixfei-research/yang-conjecture/tree/250cc80ce0874805e32ce1d1cca5f582b02f6d60/2026-12-05/parametric-proof) 已证明固定混合次数 10×12 的原锐界在全部允许偶维成立，输入为任意独立复外形式。原有 d≤40 结果与新 s=32/d 四段区间证书相接，不再留下中间维数缺口。

新证书完整保留 154 个实际 Gram 块和 447 个非范数极化等式；准确有理节点右逆及完整 Bernstein 系数由 Arb 严格包围，50,064 个严格正主子式和余项预算均通过。配对接触恢复有限维原常数。

[证明](https://github.com/felixfei-research/yang-conjecture/tree/250cc80ce0874805e32ce1d1cca5f582b02f6d60/2026-12-05/parametric-proof/证明.md)和[复算程序](https://github.com/felixfei-research/yang-conjecture/tree/250cc80ce0874805e32ce1d1cca5f582b02f6d60/2026-12-05/parametric-proof/replay.py)保存于上述不可变 Yang 提交。一般混合次数与奇数环境未由这一固定次数证书解决。

## 与本项目的关系

Quantum Pascal 的欧几里得下降、特征标正性及有符号修正，是已有的正源与传递工具。Yang 仍须分别证明这些源在实际共同输入上的评价关系、配对接触和完整矩阵权的正预算。正特征标本身不能替代这些义务。

本轮继续实现已有短 Fischer 双参数来源及 det² 接触传递，并从 CLR 3748d66 的单删除机制重推 Yang 自身驻点下的条件矩阵正性。尚未给出能够覆盖所有混合次数的联合正权继承。

## 归属与复核

本次同步读取并匹配了本项目 34 个文本 blob；没有重新构建 Lean，也未修改既有 Lean 定理、发布证明或作者贡献。Felix Dongting Fei、Chenxi Shan 的原作者归属与引用信息仍见仓库首页及 CITATION.cff。Yang/CLR 的旧结果、外部定理及本轮新推导各保留原归属。
