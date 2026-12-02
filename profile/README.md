# 潜元 LatentPrime

**面向具身智能研发的开源仿真开发平台。** 把数据采集、数据标注、模型训练、仿真评测与环境编辑收进同一套系统，一台 Linux + GPU 就能跑完整个闭环。

---

### 核心能力

- **数据采集**：仿真遥操、真机遥操、UMI 等多种方式，会话管理与数据回传
- **数据标注**：人工标注与质检流转（不含自动预标注）
- **模型训练**：任务提交、日志实时查看、checkpoint 与结果回放
- **仿真评测**：内置评测任务库，支持自定义出题、报告生成与回放
- **环境编辑**：在线创建与编辑场景，改动直通引擎（不含场景生成）
- **本体适配**：URDF / YAML 一键接入，环境内可替换本体

### 上手

```bash
git clone https://github.com/latentprime/sim.git
cd sim
./scripts/install.sh
```

按 `docs/QUICKSTART.md` 执行，30 分钟内建成。

- [快速开始](https://github.com/latentprime/sim/blob/main/docs/QUICKSTART.md)
- [版本边界说明](https://github.com/latentprime/sim/blob/main/docs/SCOPE.md)
- [常见问题](https://github.com/latentprime/sim/blob/main/docs/FAQ.md)

### 关于我们

潜空间具身智能(武汉)科技有限公司 ｜ Apache-2.0 ｜ 商业授权与合作：`lukan@lsei.cn` ｜ 安全问题请按 [SECURITY.md](https://github.com/latentprime/sim/blob/main/SECURITY.md) 私下报告。

<p align="center">
  <img src="profile/wechat-official.png" width="160" alt="潜元 LatentPrime 微信公众号"><br>
  <sub>扫码关注微信公众号，获取版本更新与技术动态</sub>
</p>
