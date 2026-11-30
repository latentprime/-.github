# 潜元 LatentPrime

**面向具身智能研发的开源仿真开发平台。** 把数据采集、模型训练、仿真评测与环境编辑收进同一套系统，一台 Linux + GPU 就能跑完整个闭环。

### 核心能力

- **数据采集**：仿真遥操、真机遥操、UMI、EGO 四种方式，采完即入库
- **模型训练**：框架中立，挂载数据与代码即可跑，产出可复现
- **仿真评测**：内置评测任务库，支持自定义出题，双指标（Score + SR）
- **环境编辑**：在线编辑场景与资产，改完直接用于采集与评测
- **本体适配**：URDF / YAML 接入，换本体不用改流程

### 上手

```bash
git clone https://github.com/latentprime/sim.git
cd sim
```

按 docs/QUICKSTART.md 执行，30 分钟内建成。

- 快速开始：https://github.com/latentprime/sim/blob/main/docs/QUICKSTART.md
- 功能范围：https://github.com/latentprime/sim/blob/main/docs/SCOPE.md

Apache-2.0 ｜ 安全问题请按 SECURITY.md 私下报告
