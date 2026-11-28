# 21 家企业广告算法 2024–2026 公开进展（检索笔记）

> 检索日期：2026-11-28。来源：企业博客、技术大会论文、官方帮助文档与财经披露，仅供撰写 `build_summaries.py` 综述时交叉核对。

## 跨主题对照

| 公司 | 2024–2026 代表产品/模型 | 链路位置 | 公开效果线索 |
|------|---------------------------|----------|--------------|
| Google | **AI Max**、AI Brief、FUE | 搜索/购物投放产品 | 转化 uplift 约 7–27%（官方 beta 披露） |
| Meta | **Andromeda**、**GEM**、Lattice | 检索→排序 | 检索质量 +8%；IG/FB 转化 +3–5% 档 |
| 百度 | **GRAB**、COBRA | 精排 CTR / 召回 | 收入约 +2.5–3%；召回转化 +3–4% |
| 腾讯 | **广告投放 3.0**、**LFM4Ads** | 基建/表征迁移 | 稳定性 +26%；GMV +2.45% |
| 阿里妈妈 | **URM**、**MIM**、LMA2 | 召回/多模态 CTR | 展示召回消耗 +3.1%；大促 CTR +5% |
| 字节 | **UBMax/UBMax Pro**、LONGER | 托管投放/精排 | 起量时间压缩、全域 GMV 协同 |
| 京东 | **GRAM**、京小通 | 搜索召排一体 | 广告收入约 +2.46%；CTR +1.27% |
| 快手 | **GAVE/CBD**（续建） | 出价 | 此前披露收入 +3% 档 |
| 美团 | **EGA/EGA-V2** | 端到端 LBS 广告 | RPM +15.2% 档（论文 A/B） |
| B站 | AI 选人/素材 2025 | 商单+效果 | 效果广告增速 +50% 档（财报口径） |
| 爱奇艺 | **奇炬** | 效果平台 | oCPX+在线深度守效率 |
| 华为 | **鲸灵** Agent | 智能投放 | Agent 化工作流 |
| 360 | **oCPX 2.0** | 目标出价 | 无效点击过滤加强 |
| 拼多多 | **商品推广** | 全站托管 | 净投产/净成交 oCPX |
| 小红书 | **首屏** 等搜索位 | 搜索种草 | 封面优选/MCB |
| 携程 | **Eagle** 中台 | 工程/策略 DAG | 搜广推统一编排，非单一排序模型 |

## 分主体要点

### Google AI Max
2025 年全球 beta 将 broad match、无关键词扩展、动态文案与 Final URL 扩展产品化；2026 扩展 Shopping/Travel，Gemini **AI Brief** 约束品牌话术。DSA 向 AI Max 迁移时间表延至 2027。

### Meta Andromeda + GEM
Andromeda 专注从千万级广告库检索数千候选（Grace Hopper/MTIA）；GEM 负责后续排序。与 Lattice 前段延伸构成统一大模型栈。

### 百度 GRAB / COBRA
GRAB：序列优先 Transformer CTR，Scaling 随行为长度；COBRA：稀疏 ID + 稠密向量生成式召回，BeamFusion 融合多样性。

### 腾讯 LFM4Ads & 投放 3.0
3.0 用唯一广告 ID 与资产库压缩同质计划；LFM4Ads 预训练迁移 U/R/C 表征至下游，Q4 2024 起多场景上线。

### 阿里 URM / MIM
URM：LLM Prompt 多任务召回，异步推理；MIM：视觉兴趣 Pre-train→Post-train→CTR，多期大促显著提 CTR。

### 字节 UBMax Pro
智擎版以「项目唯一性」与产品粒度学习替代堆计划；全域推广协同自然流量，短剧等场景全量。

### 京东 GRAM
Query/Product 共享 Code，一次 forward 召排；JS 散度相关分替代传统粗排，P99 约 30–50ms 披露。

### 美团 EGA
RQ-VAE 层次 token，联合生成 POI+创意+位次；token 级出价与支付网络解耦保 IC。

### 其余
B站 2025 强化 AI 商单选人；爱奇艺奇炬统一效果；华为鲸灵 Agent；360 oCPX2.0；拼多多商品推广；小红书首屏竞价；携程 Eagle 策略 DAG 与 UnifiedPB 数据基座。

## 撰写说明

本笔记不替代完整版综述；三份成品由 `python3 scripts/build_summaries.py` 生成（`SUMMARY_DATE=2026-11-28`）。