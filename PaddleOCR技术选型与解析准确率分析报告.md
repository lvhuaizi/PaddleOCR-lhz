# PaddleOCR 企业级使用指南：原理 · 场景配置 · 源码导航 · 企业部署

> 分析对象：本地仓库 `PaddleOCR/`（`main` 分支，commit `dab3fe3`，PaddleOCR 3.7.x）
> 文档定位：给企业级产品的工程师——边读原理、边**点击跳转到源码查看实现细节与 demo**，再落到工业级部署方法。

---

## 一、阅读指南（先读这段）

### 1.1 链接怎么用

本文所有内容点都带**可点击链接**，直接跳到本地仓库源码/文档：

- **单行**：[`pp_structurev3.py:31`](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L31) → 打开文件并定位到第 31 行。
- **区间**：[`pp_structurev3.py:307-528`](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528) → 定位到 307–528 行。
- **文件/目录**：[`paddleocr/_pipelines/`](PaddleOCR/paddleocr/_pipelines/) → 打开文件或目录。
- **用法文档（demo）**：[PP-StructureV3 用法](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md) → 打开官方使用教程（含 Python/CLI 示例）。

> 链接路径基准：本文档位于仓库**父目录**，故所有路径以 `PaddleOCR/` 开头。在 VSCode 中按 `Ctrl+Shift+V` 打开 Markdown 预览后 **Ctrl+点击** 即可跳转；`#L` 锚点在 VSCode 与 GitHub/GitLab 均生效（个别 VSCode 版本若未滚动到行，仍会打开文件）。

### 1.2 阅读顺序建议

- 只想知道「我该用哪个、怎么跑」→ 直接读 **第二章（选型地图）+ 第四章 4.0（时间线与评估口径）+ 第四章（场景配置）**；
- 想搞懂「为什么这么设计、怎么改」→ 读 **第三章（核心原理）**；
- 想「按场景抄 demo、读文档、改源码做二次开发」→ 读 **第五章（开发地图）**；
- 关心「效果怎么量化、数据怎么造、代码怎么写」→ 读 **第六章 6.3–6.8（数据来源与评测 demo）+ 第七章（提升路径）**；
- 关心「怎么上线、怎么扛并发」→ 读 **第八章（企业级部署）**。

---

## 二、总览与选型地图

### 2.1 一句话定位

PaddleOCR 已从「OCR 工具」演进为「**文档 AI 引擎（Document AI Engine）**」：把 PDF/图片转成 LLM 可直接消费的结构化数据（JSON/Markdown）。两条解析路线并行：

| 路线 | 原理 | 输出 | 何时选 |
|---|---|---|---|
| **PP-StructureV3**（流水线） | 版面→OCR→表格→公式→印章→图表，各用专用小模型拼装 | 带**细粒度坐标**的 Markdown/JSON | 要坐标/表格单元格结构/模块可替换 |
| **PaddleOCR-VL**（端到端 VLM） | 单个 0.9B 视觉语言模型整页读取 | 纯 Markdown/JSON | 要端到端精度、直接入 RAG |

详见 [第三章核心原理](#三核心原理) 与 [两条路线源码](#35-两条解析路线的原理)；两条路线的开发地图（demo/文档/二次开发）见 **第五章**。

### 2.2 产品选型速查表

产品统一在 [paddleocr/__init__.py:17-43](PaddleOCR/paddleocr/__init__.py#L17-L43) 导出：

| 产品 | Python 类（点击看源码） | CLI 子命令 | 典型场景 |
|---|---|---|---|
| PP-OCR（v5/v6） | [PaddleOCR](PaddleOCR/paddleocr/_pipelines/ocr.py#L66) | `ocr` | 通用认字，100+ 语言 |
| **PP-StructureV3** | [PPStructureV3](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L31) | `pp_structurev3` | 复杂版面→带坐标 Markdown |
| **PaddleOCR-VL** | [PaddleOCRVL](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L37) | `doc_parser` | 端到端文档解析→Markdown/JSON |
| **PP-ChatOCRv4-doc** | [PPChatOCRv4Doc](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L23) | `pp_chatocrv4_doc` | 证件/表单键值抽取（KIE） |
| PP-DocTranslation | [PPDocTranslation](PaddleOCR/paddleocr/_pipelines/pp_doctranslation.py#L24) | `pp_doctranslation` | 版式保持的文档翻译 |
| 表格识别 | [TableRecognitionPipelineV2](PaddleOCR/paddleocr/_pipelines/table_recognition_v2.py#L25) | `table_recognition_v2` | 单独表格（有线/无线/单元格） |
| 公式识别 | [FormulaRecognitionPipeline](PaddleOCR/paddleocr/_pipelines/formula_recognition.py#L25) | `formula_recognition_pipeline` | 公式→LaTeX |
| 印章识别 | [SealRecognition](PaddleOCR/paddleocr/_pipelines/seal_recognition.py#L25) | `seal_recognition` | 印章环形文字 |
| 文档预处理 | [DocPreprocessor](PaddleOCR/paddleocr/_pipelines/doc_preprocessor.py#L25) | `doc_preprocessor` | 方向分类 + 弯曲矫正 |
| 文档理解 | [DocUnderstanding](PaddleOCR/paddleocr/_pipelines/doc_understanding.py#L26) | `doc_understanding` | `{image, query}` 多模态问答 |
| 文档 VLM | [DocVLM](PaddleOCR/paddleocr/_models/doc_vlm.py#L22) | — | 单模型 VLM，默认 `PP-DocBee2-3B` |
| 图表解析 | [ChartParsing](PaddleOCR/paddleocr/_models/chart_parsing.py#L22) | — | 饼图/柱状图→表格 |

> 另有 **HPD-Parsing**（高通量 VLM 解析，峰值 4752 tokens/s）目前只有文档，无 Python 类：[HPD-Parsing 用法](PaddleOCR/docs/version3.x/pipeline_usage/HPD-Parsing.md)。

### 2.3 选型边界速记（该用/不该用）

- **PP-OCR**：只「认字」用它；要版面/表格/公式结构化就升级，别硬凑。
- **PP-StructureV3**：要「可解释、带精细坐标、本地可控」用它；图像语义理解、页级 SOTA、非规则版面泛化不如 PaddleOCR-VL。
- **PaddleOCR-VL**：要页级 SOTA、古籍/印章/图表一站式 Markdown 用它；但 VLM 会幻觉、较慢、需 GPU/推理服务、无精细坐标。
- **PP-ChatOCRv4**：要证件/表单 KV 抽取用它；重度依赖外部 LLM API（默认千帆/文心）。
- **PP-DocTranslation**：要「版式保持的文档级翻译」用它；逐行翻译自接 API 更简单。

### 2.4 浓缩演进时间线

```
2020 ├ 05 开源（PP-OCR）         2021 ├ 08 PP-Structure V1
2022 ├ 08 PP-StructureV2         2023 ├ 08 PP-OCRv4 + PP-ChatOCR
2024 └ 10 2.9（PaddleX 低代码）   2025 ├ 05 3.0（PP-OCRv5/StructureV3/ChatOCRv4）
2025 └ 10 3.3（PaddleOCR-VL 0.9B）2026 ├ 05 3.6（VL-1.6，OmniDocBench 96.3%）
2026 ├ 06 3.7（PP-OCRv6）        └ 07 HPD-Parsing
```

完整时间线与选型含义见 [第十章](#十产品演进时间线2020-2026)。

---

## 三、核心原理

### 3.1 三层架构：研究代码与产品代码分离

| 层 | 目录 | 职责 | 状态 |
|---|---|---|---|
| 高层推理 API | [paddleocr/](PaddleOCR/paddleocr/) | 3.x 统一入口，薄封装 PaddleX | **当前主用** |
| 训练建模库 | [ppocr/](PaddleOCR/ppocr/) | 模型/损失/指标/数据/训练/导出 | 主用（训练侧） |
| 旧版推理 | [ppstructure/](PaddleOCR/ppstructure/) + `tools/infer/` | PP-StructureV2 流水线 | **已弃用**，将删除 |
| 训练配置 | [configs/](PaddleOCR/configs/) | det/rec/cls/table/kie/formula/sr/e2e 的 `.yml` | 训练侧 |
| 部署 | [deploy/](PaddleOCR/deploy/) | C++/ONNX/Lite/Android/iOS/Slim/VLM Docker | 主用 |

关键关系（每条都是源码事实）：

- 新版 `paddleocr/` 是**薄封装**，真正计算下沉到外部依赖 **PaddleX**：[base.py:18](PaddleOCR/paddleocr/_pipelines/base.py#L18) 调 `paddlex.create_pipeline(...)`，[models/base.py:17](PaddleOCR/paddleocr/_models/base.py#L17) 调 `paddlex.create_predictor(...)`。
- `ppocr/` 是**纯训练/算法库**，旧推理脚本依赖它；新版基本不直接依赖。
- `ppstructure/`（V2）已停止维护，[README:2-16](PaddleOCR/ppstructure/README.md#L2-L16) 明确推荐用第三代。

> **演进思想**：V2 手写的编排、bbox 匹配、段落恢复启发式（[predict_system.py](PaddleOCR/ppstructure/predict_system.py)、[recovery_to_markdown.py](PaddleOCR/ppstructure/recovery/recovery_to_markdown.py)）被 V3 的「产线+模块+yaml+多引擎」取代，训练与产线配置下沉到 PaddleX，PaddleOCR 只保留「组合与推理」薄层。**最该抄的是模块化+配置驱动+统一结果对象，最不该抄的是 V2 那套手写启发式。**

### 3.2 产线 = 模块组合，模块 = 多模型

一个「产线」由多个「模块/子产线」组合而成；每个模块有多个候选模型（`model_name` 切换）。PP-StructureV3、PP-ChatOCRv4 共用同一批底层模块（版面/OCR/表格/印章），只是组合与 `use_*` 开关不同。**复用靠组合，不靠继承。**

拼装不写在代码里，而在 YAML 配置里，靠点号路径寻址，例如 `SubPipelines.TableRecognition.SubPipelines.GeneralOCR.SubModules.TextDetection.model_name`（见 [pp_structurev3.py:410-487](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L410-L487)）。

### 3.3 配置驱动（YAML → 对象）

- 训练侧：[load_config](PaddleOCR/tools/program.py#L75-L85) 读 yaml → [merge_config](PaddleOCR/tools/program.py#L88-L115) 支持 `-o Global.epoch_num=100` 点分路径覆写。
- 推理侧：内置 PaddleX pipeline YAML 按名加载，用户参数经 [create_config_from_structure](PaddleOCR/paddleocr/_pipelines/utils.py#L16-L30) 把 `"SubPipelines.X.SubModules.Y.param"` 转嵌套 dict，再 [_merge_dicts](PaddleOCR/paddleocr/_pipelines/base.py#L33-L40) 深合并（[_get_merged_paddlex_config](PaddleOCR/paddleocr/_pipelines/base.py#L90-L100)）。可 [export_paddlex_config_to_yaml](PaddleOCR/paddleocr/_pipelines/base.py#L74-L77) 导出生效配置。

**配置与代码分离：改模型 = 改配置，不改代码。**

### 3.4 模型工厂 + 白名单注册

`ppocr/` 无全局 registry，而是「`build_xxx(config)` 工厂 + `support_dict` 白名单 + `eval(name)` 实例化」：

- 组装入口 [build_model](PaddleOCR/ppocr/modeling/architectures/__init__.py#L27-L35)；
- [BaseModel](PaddleOCR/ppocr/modeling/architectures/base_model.py#L27-L117) 按 `Transform → Backbone → Neck → Head` 顺序组装并逐层传 `in_channels`；
- 各模块工厂按 `model_type` 分发，如 [backbones/__init__.py:18-156](PaddleOCR/ppocr/modeling/backbones/__init__.py#L18-L156)。

### 3.5 两条解析路线的原理

**路线一：PP-StructureV3 流水线**（[pp_structurev3.py:307-528](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528) 拼装结构）：

```
PP-StructureV3
├── DocPreprocessor        方向分类 + 弯曲矫正(UVDoc)
├── LayoutDetection        版面区域检测(PP-DocLayout_plus-L，20类)
├── RegionDetection        版面子块检测(多栏报纸/杂志)
├── ChartRecognition       图表解析(PP-Chart2Table)
├── GeneralOCR             文本检测 + 文本行方向 + 文本识别
├── TableRecognition       表格：分类 + 有线/无线结构 + 单元格 + 表内OCR
├── SealRecognition        印章：检测 + 识别
└── FormulaRecognition     公式：PP-FormulaNet → LaTeX
```

数据流：**PDF/图片 →（方向+弯曲矫正）→ 版面检测 → 按区域类型分发（文本/表格/公式/图表）→ 阅读顺序恢复（多栏）→ Markdown/JSON/DOCX**。输出带每个元素坐标。

**路线二：PaddleOCR-VL 端到端**（[paddleocr_vl.py](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py)）：核心 PaddleOCR-VL-0.9B = NaViT 动态分辨率视觉编码器 + ERNIE-4.5-0.3B 语言模型；推理后端可外挂 vllm/sglang/fastdeploy/mlx/llama-cpp（[后端清单 :27-34](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L27-L34)）；后处理支持跨页表格合并、标题层级重排（[restructure_pages/concatenate_markdown_pages](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L216-L229)）。

> ⚠️ **对比陷阱**：两路线默认 OCR 版本不一致——`PaddleOCR`/`PaddleOCRVL` 默认 PP-OCRv6，`PPStructureV3` 默认 PP-OCRv5（[pp_structurev3.py:631-661](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L631-L661)）。对比「默认精度」前先对齐 `ocr_version`。

---

## 四、场景配置

> 每个场景给：**推荐方案 → 命令 → 关键配置项 → 源码 → demo/用法 → 可用时间点 → 选型原因 → 验收口径**；可执行评测 demo 统一放在第六章。先看 4.0 横向对比表，再按场景查细节。命令中的参数覆盖机制见 [create_config_from_structure](PaddleOCR/paddleocr/_pipelines/utils.py#L16-L30)；每个场景的开发地图（demo/文档/二次开发）见 **第五章**。

### 4.0 选型时间线与评估口径（先看这张表）

> 时间线口径：以官方更新日志发布日为准；当前仓库快照为 3.7.x（commit `dab3fe3`）。「可用起点」指该方案在生产可用的首个版本，不是算法最早出现的论文时间。

| 场景 | 推荐方案 | 可用时间线（引入 → 当前） | 选型原因（决定性因素 + 代价） | 准确率怎么评（详见第六章） |
|---|---|---|---|---|
| 4.1 通用 PDF→Markdown | PaddleOCR-VL | 3.3（2025.10）引入 → VL-1.5（2026.01）→ VL-1.6（2026.05，OmniDocBench v1.6 96.3%） | 页级端到端精度最高、Markdown 直出，适合 RAG；代价是无细粒度 bbox、需 GPU/推理服务、可能幻觉 | 文档级 NED + 表格 TEDS + 最差 5% 文档分数（[6.5](#65-文档级端到端评测-demo)） |
| 4.2 坐标 / 表格单元格 / 版面还原 | PP-StructureV3 | 3.0（2025.05）引入；3.7 仍是主力，OCR 子模块最高 PP-OCRv5 | 唯一同时给细粒度 bbox、表格单元格结构和可替换模块，本地可控；代价是整体精度低于 VL | 版面 mAP、检测 Hmean、识别 acc、表格 TEDS、文档级 NED（[6.1](#61-分模块指标各子任务口径不同)、[6.4](#64-模块级评测-demo)、[6.5](#65-文档级端到端评测-demo)） |
| 4.3 证件 / 票据 / 表单 KIE | PP-ChatOCRv4-doc | 3.0（2025.05）引入 | OCR + 向量检索 + LLM/MLLM 的 KV 抽取开箱即用；代价是强依赖外部 LLM（成本、合规、稳定性） | 字段级 exact/contain Recall 与 macro-F1（[6.6](#66-kie-字段抽取评测-demo)） |
| 4.4 表格密集文档 | TableRecognitionPipelineV2 / PP-StructureV3 表格子产线 | PaddleX 2.10（2025.03）产线可用 → 3.0（2025.05）统一 Python/CLI API | 表格分类 + 单元格检测 + 结构识别 + 表内 OCR 全链路，可单模块微调；代价是只解决表格 | 结构 acc + TEDS + 单元格 OCR 准确率（[6.1](#61-分模块指标各子任务口径不同)、[6.4](#64-模块级评测-demo)） |
| 4.5 古籍 / 生僻字 / 印章 / 手写 | PaddleOCR-VL（印章可单独跑 SealRecognition） | VL 3.3（2025.10）；VL-1.5（2026.01，3.4）加入印章识别 | VLM 对难例最鲁棒、古籍/印章/图表一站式；代价是速度慢、可能幻觉、无精细坐标 | 难例集元素级 NED/准确率；印章检测 Hmean；整体 NED（[6.1](#61-分模块指标各子任务口径不同)、[6.5](#65-文档级端到端评测-demo)） |
| 4.6 扫描件 / 拍照歪斜 | DocPreprocessor | PaddleX 2.10（2025.03）→ PaddleOCR 3.0（2025.05）统一 API | 方向分类 + UVDoc 弯曲矫正，零训练即插即用；代价是每页增加预处理耗时 | 方向 Top-1、矫正 CER；开/关预处理的端到端 A/B 差值（[6.1](#61-分模块指标各子任务口径不同)、[6.5](#65-文档级端到端评测-demo)） |
| 4.7 多语言 / 文档翻译 | PP-OCRv5/v6 多语种 + PPDocTranslation | 37 语种 3.1（2025.06）→ 109 语种 3.3（2025.10）；翻译 3.1（2025.06）引入 | 单模型覆盖多语种；翻译保留版式；代价是翻译质量依赖 LLM、逐行翻译自接 API 更简单 | 分语种识别 acc；翻译 BLEU/COMET + 版式保持抽检（[6.4](#64-模块级评测-demo)、[6.5](#65-文档级端到端评测-demo)） |

**怎么用这张表**：先用「可用时间线」确认目标版本能不能用（生产锁版本时尤其重要）；再用「选型原因」排除不匹配项；最后按「准确率怎么评」在第六章跑自建集，不要只引用官方平均分。

### 4.1 通用 PDF → Markdown（入 RAG/知识库）

- **推荐**：PaddleOCR-VL（端到端精度最高，OmniDocBench v1.6 96.3%）。
- **命令**：`paddleocr doc_parser -i sample.pdf`（CLI 注册见 [paddleocr_vl.py](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L303)）
- **Python**：`from paddleocr import PaddleOCRVL; PaddleOCRVL().predict("sample.pdf")`
- **源码**：[PaddleOCRVL](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L37)；生成参数（temperature/top_p/max_new_tokens/min_pixels）见 [:100-155](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L100-L155)
- **demo/用法**：[PaddleOCR-VL 教程](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md) · [算法细节](PaddleOCR/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.6.md)
- **可用时间点**：PaddleOCR-VL 于 3.3（2025.10）引入；3.4（2026.01）VL-1.5（OmniDocBench 94.5%）；3.6（2026.05）VL-1.6（OmniDocBench v1.6 96.3%，当前 SOTA）。
- **选型原因**：页级端到端精度最高、Markdown 直出适合 RAG；代价是无细粒度 bbox、需 GPU/推理服务、可能幻觉。
- **验收口径**：文档级 NED、表格 TEDS、最差 5% 文档分数三项一起看；只报平均值会掩盖长尾。RAG 场景再加一项「关键字段召回」。跑法见 [6.5](#65-文档级端到端评测-demo)。

### 4.2 需要坐标 / 表格单元格结构 / 版面还原

- **推荐**：PP-StructureV3（输出细粒度坐标）。
- **命令**：`paddleocr pp_structurev3 -i sample.pdf`
- **Python**：`from paddleocr import PPStructureV3; PPStructureV3().predict("sample.pdf")`
- **源码**：[PPStructureV3](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L31) · [拼装结构](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528)
- **demo/用法**：[PP-StructureV3 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md) · [算法细节](PaddleOCR/docs/version3.x/algorithm/PP-StructureV3/PP-StructureV3.md)
- **可用时间点**：PP-StructureV3 于 3.0（2025.05）引入；至今 3.7 仍是主力，OCR 子模块最高 PP-OCRv5。
- **选型原因**：唯一同时给细粒度 bbox、表格单元格结构和可替换模块，本地可控；代价是整体精度低于 VL。
- **验收口径**：先分模块定位（版面 mAP → 检测 Hmean → 识别 acc → 表格 TEDS），再做文档级 NED；模块跑法见 [6.4](#64-模块级评测-demo)，端到端见 [6.5](#65-文档级端到端评测-demo)。

### 4.3 证件 / 票据 / 表单键值抽取（KIE）

- **推荐**：PP-ChatOCRv4-doc（OCR + LLM + MLLM + RAG 检索）。
- **命令**：`paddleocr pp_chatocrv4_doc -i cert.png -k 驾驶室准乘人数 --qianfan_api_key <key>`
- **Python**：`from paddleocr import PPChatOCRv4Doc`，流程 `visual_predict → build_vector → mllm_pred → chat`（[pp_chatocrv4_doc.py:84-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L84-L279)）
- **源码**：[PPChatOCRv4Doc](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L23) · [LLM 三段配置](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L417-L419)
- **demo/用法**：[PP-ChatOCRv4 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-ChatOCRv4.md) · [算法与指标](PaddleOCR/docs/version3.x/algorithm/PP-ChatOCRv4/PP-ChatOCRv4.md)
- **可用时间点**：PP-ChatOCRv4-doc 于 3.0（2025.05）引入。
- **选型原因**：OCR + 向量检索 + LLM/MLLM 的 KV 抽取开箱即用；代价是强依赖外部 LLM（成本、合规、稳定性）。
- **验收口径**：按字段统计 exact match 和 contains recall，再算 macro-F1；LLM 输出有波动，固定 temperature 并至少跑 3 次取均值/方差。跑法见 [6.6](#66-kie-字段抽取评测-demo)。

### 4.4 表格密集文档

- **推荐**：PP-StructureV3（表格子产线）或 PaddleOCR-VL。
- **单独表格识别命令**：`paddleocr table_recognition_v2 -i table.png`
- **源码**：[TableRecognitionPipelineV2](PaddleOCR/paddleocr/_pipelines/table_recognition_v2.py#L25) · 训练配置 [configs/table/](PaddleOCR/configs/table/)
- **模块**：表格分类 [table_classification.py](PaddleOCR/paddleocr/_models/table_classification.py#L24)、结构识别 [table_structure_recognition.py](PaddleOCR/paddleocr/_models/table_structure_recognition.py#L34)、单元格检测 [table_cells_detection.py](PaddleOCR/paddleocr/_models/table_cells_detection.py#L24)
- **demo/用法**：[表格识别教程](PaddleOCR/docs/version3.x/pipeline_usage/table_recognition_v2.md) · [表格结构模块](PaddleOCR/docs/version3.x/module_usage/table_structure_recognition.md)
- **可用时间点**：TableRecognitionPipelineV2 于 PaddleX 2.10（2025.03）产线可用，3.0（2025.05）统一 Python/CLI API。
- **选型原因**：表格分类 + 单元格检测 + 结构识别 + 表内 OCR 全链路，可单模块微调；代价是只解决表格。
- **验收口径**：训练主指标 `acc` 只测结构 token 串，业务验收用 TEDS；同时单独统计单元格 OCR 准确率。跑法见 [6.4](#64-模块级评测-demo)。

### 4.5 古籍 / 生僻字 / 印章 / 手写

- **推荐**：PaddleOCR-VL（VLM 对难例鲁棒性最强，天生融合印章/图表/古籍）。
- **命令**：`paddleocr doc_parser -i ancient.pdf`
- **单独印章**：`paddleocr seal_recognition -i seal.png`（[SealRecognition](PaddleOCR/paddleocr/_pipelines/seal_recognition.py#L25)、[seal_text_detection.py](PaddleOCR/paddleocr/_models/seal_text_detection.py#L27)）
- **demo/用法**：[印章识别教程](PaddleOCR/docs/version3.x/pipeline_usage/seal_recognition.md) · [印章模块](PaddleOCR/docs/version3.x/module_usage/seal_text_detection.md)
- **可用时间点**：PaddleOCR-VL 于 3.3（2025.10）引入；VL-1.5（2026.01，3.4）加入印章识别。
- **选型原因**：VLM 对难例最鲁棒、古籍/印章/图表一站式；代价是速度慢、可能幻觉、无精细坐标。
- **验收口径**：必须自建难例集（古籍/印章/手写各 ≥ 50 页），按元素类型分别报 NED；不要用通用集平均分代替。跑法见 [6.5](#65-文档级端到端评测-demo)。

### 4.6 扫描件 / 拍照歪斜（预处理）

- **推荐**：开启 DocPreprocessor（方向分类 + UVDoc 弯曲矫正）。
- **命令**：`paddleocr doc_preprocessor -i scan.png`；在产线中开关 `use_doc_orientation_classify` / `use_doc_unwarping` / `use_textline_orientation`
- **源码**：[DocPreprocessor](PaddleOCR/paddleocr/_pipelines/doc_preprocessor.py#L25) · [方向分类模型](PaddleOCR/paddleocr/_models/doc_img_orientation_classification.py#L24) · [弯曲矫正模型](PaddleOCR/paddleocr/_models/text_image_unwarping.py#L34)
- **demo/用法**：[文档预处理教程](PaddleOCR/docs/version3.x/pipeline_usage/doc_preprocessor.md)
- **可用时间点**：DocPreprocessor 于 PaddleX 2.10（2025.03）→ PaddleOCR 3.0（2025.05）统一 API。
- **选型原因**：方向分类 + UVDoc 弯曲矫正，零训练即插即用；代价是每页增加预处理耗时。
- **验收口径**：在同一测试集上做「开/关预处理」A/B，比较端到端 NED 差值，而不是只看方向分类 Top-1。跑法见 [6.5](#65-文档级端到端评测-demo)。

### 4.7 多语言 / 文档翻译

- **多语言 OCR**：`paddleocr ocr -i doc.png --lang=xx`（[PaddleOCR](PaddleOCR/paddleocr/_pipelines/ocr.py#L66)、语言路由 [_get_ocr_model_names](PaddleOCR/paddleocr/_pipelines/ocr.py#L361-L391)）
- **文档翻译**：`paddleocr pp_doctranslation -i doc.pdf`（[PPDocTranslation](PaddleOCR/paddleocr/_pipelines/pp_doctranslation.py#L24)）
- **demo/用法**：[OCR 教程](PaddleOCR/docs/version3.x/pipeline_usage/OCR.md) · [翻译教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-DocTranslation.md)
- **可用时间点**：多语种识别 37 语种 3.1（2025.06）→ 109 语种 3.3（2025.10）；PP-DocTranslation 于 3.1（2025.06）引入。
- **选型原因**：单模型覆盖多语种；翻译保留版式。代价是翻译质量依赖 LLM、逐行翻译自接 API 更简单。
- **验收口径**：分语种报识别 acc（不要混算）；翻译用 BLEU/COMET + 人工抽检标题层级、表格、公式的版式保持。跑法见 [6.4](#64-模块级评测-demo)/[6.5](#65-文档级端到端评测-demo)。

---

## 五、开发地图：跑起来 · 读文档 · 抄源码 · 做定制

> 这一章面向**要写代码的人**：每个产线给「可跑 demo → 官方文档 → 结果字段 → 二次开发入口」，并告诉你**该读哪一层源码、能从中学到什么**。先读 5.0 的三层源码地图（所有产线共用），再按产线查 5.1–5.10。

**场景 → 本节速查**（从第四章来直接定位）：

| 第四章场景 | 用到的产线/模块 | 本节 |
|---|---|---|
| 4.1 通用 PDF→Markdown | PaddleOCR-VL | 5.3 |
| 4.2 坐标/表格/版面还原 | PP-StructureV3 | 5.2 |
| 4.3 证件/票据/表单 KIE | PP-ChatOCRv4-doc | 5.4 |
| 4.4 表格密集 | TableRecognitionPipelineV2 | 5.5 |
| 4.5 古籍/生僻字/印章/手写 | PaddleOCR-VL + SealRecognition | 5.3 / 5.6 |
| 4.6 扫描件/拍照歪斜 | DocPreprocessor | 5.8 |
| 4.7 多语言/文档翻译 | PaddleOCR + PPDocTranslation | 5.1 / 5.9 |

### 5.0 先读：三层源码地图 + 通用开发工作流

> ⚠️ **先搞清楚「源码在哪一层」**：PaddleOCR 代码分三层，想做的事不同，该读的目录完全不同。之前直接把场景指向 `paddleocr/` 的 file:line，那是**最薄的一层胶水代码**，看懂它学不到东西。

**三层源码地图**：

| 层 | 目录 | 装的是什么 | 什么时候读 / 能学到什么 |
|---|---|---|---|
| **产线层**（组装） | [paddleocr/_pipelines/](PaddleOCR/paddleocr/_pipelines/)、[paddleocr/_models/](PaddleOCR/paddleocr/_models/) | 把各模块拼成产线、参数覆盖、CLI 入口 | 只想「换模型 / 加开关 / 改默认参数」时读；`*_model_name`/`*_model_dir` 都在这层 |
| **训练层**（算法） | [ppocr/](PaddleOCR/ppocr/)、[configs/](PaddleOCR/configs/)、[tools/](PaddleOCR/tools/) | 模型/损失/指标/数据/训练脚本 | 想「理解算法、训练微调、改网络结构」时读；**这才是可借鉴的核心源码** |
| **部署层**（上线） | [deploy/](PaddleOCR/deploy/)（cpp_infer / slim / lite / paddleocr_vl_docker / paddle2onnx / android_demo / ios_demo） | C++/ONNX/Lite/移动端/Docker | 想「上线、加速、压缩、跨平台」时读 |

**通用开发四步**（每个产线都适用）：

1. **跑**：复制官方教程里的 demo（`docs/version3.x/pipeline_usage/*.md`）跑通。
2. **读**：按「结果字段」解析 `res`（字段逐产线列在 5.1–5.10）。
3. **改配置**：换 `*_model_name`、调开关/阈值；想看全量生效配置用 `export_paddlex_config_to_yaml()`（[base.py:74-77](PaddleOCR/paddleocr/_pipelines/base.py#L74-L77)）导出 YAML。
4. **定制**：训练 → 导出 → `*_model_dir` 回挂；或进 `ppocr/` 改算法。

**两条关键通道（最容易搞混，务必分清）**：

| 通道 | 参数 | 作用 |
|---|---|---|
| 换**官方**模型 | `*_model_name`（如 [ocr.py:73-79](PaddleOCR/paddleocr/_pipelines/ocr.py#L73-L79) 的 `text_detection_model_name`/`text_recognition_model_name`） | 指定模型名，PaddleX 自动下载权重 |
| 换**自训**权重 | `*_model_dir`（相邻的 `text_detection_model_dir` 等） | 指向本地/自训导出目录，不再自动下载 |

**训练 → 导出 → 回挂**（微调自己数据走这条；完整教程见 [text_detection.md:589「四、二次开发」](PaddleOCR/docs/version3.x/module_usage/text_detection.md#L589)）：

```bash
python tools/train.py -c configs/det/PP-OCRv5/PP-OCRv5_server_det.yml \
  -o Global.pretrained_model=官方权重 Train.dataset.data_dir=./data Train.dataset.label_file_list=./data/train.txt
python tools/export_model.py -c configs/det/PP-OCRv5/PP-OCRv5_server_det.yml \
  -o Global.pretrained_model=./output/best Global.save_inference_dir=./exported
# 再把 ./exported 作为 text_detection_model_dir 传给产线
```

（train 入口 [tools/train.py:46](PaddleOCR/tools/train.py#L46)、export 入口 [tools/export_model.py:28](PaddleOCR/tools/export_model.py#L28)、`-o` 点分路径覆盖 [program.py:88](PaddleOCR/tools/program.py#L88)）

**结果对象通用说明**：`predict()` 返回 PaddleX 结果对象列表；统一有 `res.print()`、`res.save_to_json()/save_to_img()/save_to_markdown()` 与 `res.json`（dict）、`res.img`、`res.markdown` 属性。字段含义逐产线见下。

### 5.1 通用 OCR（PaddleOCR）

> 对应场景 4.7 多语言；也是 PP-StructureV3 等产线的 OCR 子模块基础。

**可跑 demo**：

```python
from paddleocr import PaddleOCR
ocr = PaddleOCR()                 # 换语言/模型：PaddleOCR(lang="en", text_detection_model_name=..., text_recognition_model_name=...)
result = ocr.predict("doc.png")   # 支持图片 / PDF
for res in result:
    res.print()                   # 打印识别结果
    res.save_to_json("out")       # 存 JSON
```

```bash
paddleocr ocr -i doc.png --save_path ./output --device gpu:0
```

**docs 导读**：[OCR 教程](PaddleOCR/docs/version3.x/pipeline_usage/OCR.md)（Python 起手 #L1275、CLI #L833、参数表 #L876-L1237）· [算法 PP-OCRv5](PaddleOCR/docs/version3.x/algorithm/PP-OCRv5/PP-OCRv5.md) · [PP-OCRv6](PaddleOCR/docs/version3.x/algorithm/PP-OCRv6/PP-OCRv6.md)。

**结果字段**（详见 [OCR.md:1820-1860](PaddleOCR/docs/version3.x/pipeline_usage/OCR.md#L1820-L1860)）：`rec_texts`（识别文本）、`rec_scores`（置信度）、`dt_polys`/`rec_polys`（四点框）、`rec_boxes`（`[x_min, y_min, x_max, y_max]`）、`doc_preprocessor_res.angle`（方向）。

**二次开发**：
- 换模型：`text_detection_model_name` / `text_recognition_model_name`（[ocr.py:73-79](PaddleOCR/paddleocr/_pipelines/ocr.py#L73-L79)）；`lang`/`ocr_version` 均空时默认 **PP-OCRv6_medium**（[ocr.py:330-331](PaddleOCR/paddleocr/_pipelines/ocr.py#L330-L331)）。
- 训练配置：[configs/det/PP-OCRv5/PP-OCRv5_server_det.yml](PaddleOCR/configs/det/PP-OCRv5/PP-OCRv5_server_det.yml)、[configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml](PaddleOCR/configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml)；微调教程 [text_detection.md:589](PaddleOCR/docs/version3.x/module_usage/text_detection.md#L589)、[text_recognition.md:925](PaddleOCR/docs/version3.x/module_usage/text_recognition.md#L925)。
- 读源码（训练层）：检测 [det_db_head.py](PaddleOCR/ppocr/modeling/heads/det_db_head.py)（DBHead）+ [db_fpn.py](PaddleOCR/ppocr/modeling/necks/db_fpn.py)（LKPAN 特征融合）+ [det_db_loss.py](PaddleOCR/ppocr/losses/det_db_loss.py)；识别 [rec_ctc_head.py](PaddleOCR/ppocr/modeling/heads/rec_ctc_head.py)（CTCHead）+ [rec_svtrnet.py](PaddleOCR/ppocr/modeling/backbones/rec_svtrnet.py)（SVTR 骨干）+ [rnn.py](PaddleOCR/ppocr/modeling/necks/rnn.py)（序列编码）。

### 5.2 版面解析 PP-StructureV3

> 对应场景 4.2 坐标/表格/版面还原；4.4 表格也走它的表格子产线。

**可跑 demo**：

```python
from paddleocr import PPStructureV3
pipeline = PPStructureV3()          # 换子模块模型：layout_detection_model_name=...、text_recognition_model_name=...
result = pipeline.predict("sample.pdf")
for res in result:
    res.print()
    res.save_to_markdown("out")     # 存 Markdown
    res.save_to_json("out")         # 存 JSON（带坐标）
```

```bash
paddleocr pp_structurev3 -i sample.pdf --save_path ./output
```

**docs 导读**：[PP-StructureV3 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md)（Python #L1658、CLI #L1052、多页合并 Markdown #L1720-L1752）· [算法](PaddleOCR/docs/version3.x/algorithm/PP-StructureV3/PP-StructureV3.md)。

**结果字段**（详见 [PP-StructureV3.md:2750-2881](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md#L2750-L2881)）：`res.json["parsing_res_list"][].block_order`（阅读顺序，[#L2785](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md#L2785)）、`res.json["table_res_list"][].pred_html`（表格 HTML，[#L2833](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md#L2833)）、`res.json["overall_ocr_res"].rec_texts`（全文本）、`res.markdown["markdown_texts"]`（Markdown，[#L2881](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md#L2881)）。

**二次开发**：
- 换子模块模型：`pp_structurev3.py` 的 `__init__` 形参（layout/table/formula/seal/ocr 各自的 `*_model_name`，[#L34-87](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L34-L87)）；全部子模块注册与默认值在拼装字典 [#L307-528](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528)。
- ⚠️ OCR 子模块只到 **v5**（[#L28](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L28) 无 v6），v6 只在 [ocr.py](PaddleOCR/paddleocr/_pipelines/ocr.py#L58)。
- 各子模块训练：见 [module_usage/](PaddleOCR/docs/version3.x/module_usage/module_overview.md) 里 layout_detection、table_structure_recognition、seal_text_detection、formula_recognition 等的「四、二次开发」。

### 5.3 端到端文档解析 PaddleOCR-VL

> 对应场景 4.1 通用 PDF→Markdown；4.5 古籍/印章/手写（VLM 对难例最稳）。

**可跑 demo**：

```python
from paddleocr import PaddleOCRVL
pipeline = PaddleOCRVL()           # 换版本 pipeline_version="v1.6"，生成参数 temperature/top_p/max_new_tokens
result = pipeline.predict("sample.pdf", temperature=0.0)
md = pipeline.concatenate_markdown_pages([r.markdown for r in result])   # 多页合并
```

```bash
paddleocr doc_parser -i sample.pdf --save_path ./output
```

**docs 导读**：[PaddleOCR-VL 教程](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md)（Python #L622、CLI #L204、`restructure_pages` 跨页表格合并 #L673-L698）· [算法 VL-1.6](PaddleOCR/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.6.md)。

**结果字段**（详见 [PaddleOCR-VL.md:1374-1478](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md#L1374-L1478)）：`res.json["parsing_res_list"][].block_order`（[#L1406](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md#L1406)）、`res.markdown`（与 `save_to_markdown()` 一致，[#L1467](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md#L1467)）。**无细粒度 bbox**。

**二次开发**：
- 生成参数 [paddleocr_vl.py:119-123](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L119-L123)；推理后端六选一 [#L27-34](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L27-L34)；`restructure_pages` 后处理 [#L219-229](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L219-L229)。
- 模型类 [DocVLM](PaddleOCR/paddleocr/_models/doc_vlm.py#L22)（默认 PP-DocBee2-3B）；高并发部署 [deploy/paddleocr_vl_docker](PaddleOCR/deploy/paddleocr_vl_docker/)。

### 5.4 信息抽取 KIE（PP-ChatOCRv4-doc）

> 对应场景 4.3 证件/票据/表单键值抽取。⚠️ 不是单次 `predict`，是**四步调用**，且强依赖外部 LLM。

**可跑 demo**（四步骨架，完整 LLM 配置见教程）：

```python
from paddleocr import PPChatOCRv4Doc
pipeline = PPChatOCRv4Doc()
visual = pipeline.visual_predict("cert.png", use_common_ocr=True, use_seal_recognition=True)
visual_info = [r["visual_info"] for r in visual]
# build_vector() → mllm_pred() → chat()   需要 LLM/向量配置，见教程
```

```bash
paddleocr pp_chatocrv4_doc -i cert.png -k 驾驶室准乘人数 --qianfan_api_key <key>
```

**docs 导读**：[PP-ChatOCRv4 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-ChatOCRv4.md)（Python 四步 #L1345-L1404、CLI #L874）· [算法](PaddleOCR/docs/version3.x/algorithm/PP-ChatOCRv4/PP-ChatOCRv4.md)。

**结果字段**（详见 [PP-ChatOCRv4.md:2280-2360](PaddleOCR/docs/version3.x/pipeline_usage/PP-ChatOCRv4.md#L2280-L2360)）：`visual_predict` 返回 `res["visual_info"]`、`res["layout_parsing_result"]`；`mllm_pred` 返回 `res["mllm_res"]`；最终 `chat()` 得到 `chat_res`。

**二次开发**：
- 四步方法都在 [pp_chatocrv4_doc.py:104-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L104-L279)；LLM 三段配置（`LLM_Retriever` / `MLLM_Chat` / `LLM_Chat`）在 [#L417-419](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L417-L419)。
- ⚠️ `--qianfan_api_key` 明文传参不安全（源码 FIXME [#L671-672](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L671-L672)），生产走环境变量。
- KIE 训练（视觉图模型 SDMGR / token 级 LayoutLM）：[configs/kie/](PaddleOCR/configs/kie/)、[kie_sdmgr_head.py](PaddleOCR/ppocr/modeling/heads/kie_sdmgr_head.py)、[vqa_layoutlm.py](PaddleOCR/ppocr/modeling/backbones/vqa_layoutlm.py)。

### 5.5 表格 TableRecognitionPipelineV2

> 对应场景 4.4 表格密集；PP-StructureV3 内部也复用这条子产线。

**可跑 demo**：

```python
from paddleocr import TableRecognitionPipelineV2
pipeline = TableRecognitionPipelineV2()
result = pipeline.predict("table.png")
for res in result:
    res.save_to_xlsx("out")   # 表格（结构 + 单元格内容）
    res.save_to_html("out")   # HTML
    res.save_to_json("out")
```

```bash
paddleocr table_recognition_v2 -i table.png --save_path ./output
```

**docs 导读**：[表格识别教程](PaddleOCR/docs/version3.x/pipeline_usage/table_recognition_v2.md)（Python #L1304、CLI #L862、`save_to_xlsx/html/json` #L1314-L1316）· [表格结构模块](PaddleOCR/docs/version3.x/module_usage/table_structure_recognition.md)。

**结果字段**（详见 [table_recognition_v2.md:1910-2009](PaddleOCR/docs/version3.x/pipeline_usage/table_recognition_v2.md#L1910-L2009)）：`pred_html`（表格 HTML）、单元格检测与表内 OCR 结果；`res.json` 见 #L2009。

**二次开发**：
- 子模型（分类/结构/单元格）：[table_classification.py:21](PaddleOCR/paddleocr/_models/table_classification.py#L21)、[table_structure_recognition.py:23](PaddleOCR/paddleocr/_models/table_structure_recognition.py#L23)、[table_cells_detection.py:21](PaddleOCR/paddleocr/_models/table_cells_detection.py#L21)。
- 训练配置：[configs/table/SLANet_plus.yml](PaddleOCR/configs/table/SLANet_plus.yml)、[SLANeXt_wired.yml](PaddleOCR/configs/table/SLANeXt_wired.yml)、[SLANeXt_wireless.yml](PaddleOCR/configs/table/SLANeXt_wireless.yml)；源码 [table_att_head.py](PaddleOCR/ppocr/modeling/heads/table_att_head.py)（SLANet 注意力头）、[table_metric.py](PaddleOCR/ppocr/metrics/table_metric.py)（TEDS）。

### 5.6 印章 SealRecognition

> 对应场景 4.5 单独印章识别；PP-StructureV3 也含此子产线。

**可跑 demo**：

```python
from paddleocr import SealRecognition
pipeline = SealRecognition()
result = pipeline.predict("seal.png")
for res in result:
    res.print()
    res.save_to_json("out")
```

```bash
paddleocr seal_recognition -i seal.png --save_path ./output
```

**docs 导读**：[印章识别教程](PaddleOCR/docs/version3.x/pipeline_usage/seal_recognition.md)（Python #L1089、CLI #L717、字段 #L1614-L1729）· [印章模块](PaddleOCR/docs/version3.x/module_usage/seal_text_detection.md)。

**二次开发**：印章**没有独立建模**，复用 DB 检测栈（PPHGNet_small det + LKPAN + PFHeadLocal），见 [configs/det/PP-OCRv4/PP-OCRv4_server_seal_det.yml](PaddleOCR/configs/det/PP-OCRv4/PP-OCRv4_server_seal_det.yml)；模型入口 [seal_text_detection.py:24](PaddleOCR/paddleocr/_models/seal_text_detection.py#L24)。

### 5.7 公式 FormulaRecognitionPipeline

> 对应场景 4.2 的公式子模块；输出 LaTeX。

**可跑 demo**：

```python
from paddleocr import FormulaRecognitionPipeline
pipeline = FormulaRecognitionPipeline()
result = pipeline.predict("formula.png")
for res in result:
    res.save_to_json("out")   # 含 rec_formula（LaTeX）
```

```bash
paddleocr formula_recognition_pipeline -i formula.png --save_path ./output
```

**docs 导读**：[公式识别教程](PaddleOCR/docs/version3.x/pipeline_usage/formula_recognition.md)（Python #L729、CLI #L428、`rec_formula` #L1188）。

**二次开发**：公式有**三套实现**——LaTeX-OCR（[rec_latexocr_head.py](PaddleOCR/ppocr/modeling/heads/rec_latexocr_head.py)）、PP-FormulaNet（[rec_ppformulanet_head.py](PaddleOCR/ppocr/modeling/heads/rec_ppformulanet_head.py)，mBART）、UniMERNet（[rec_unimernet_head.py](PaddleOCR/ppocr/modeling/heads/rec_unimernet_head.py)）；配置在 [configs/rec/PP-FormuaNet/](PaddleOCR/configs/rec/PP-FormuaNet/)（注意目录拼写如此）、[LaTeX_OCR_rec.yaml](PaddleOCR/configs/rec/LaTeX_OCR_rec.yaml)、[UniMERNet.yaml](PaddleOCR/configs/rec/UniMERNet.yaml)。

### 5.8 预处理 DocPreprocessor

> 对应场景 4.6 扫描件/拍照歪斜；也可作为其它产线的 `use_doc_orientation_classify` / `use_doc_unwarping` 开关。

**可跑 demo**：

```python
from paddleocr import DocPreprocessor
pipeline = DocPreprocessor()
result = pipeline.predict("scan.png")
for res in result:
    res.save_to_json("out")   # 含矫正后的方向/角度
```

```bash
paddleocr doc_preprocessor -i scan.png --save_path ./output
```

**docs 导读**：[文档预处理教程](PaddleOCR/docs/version3.x/pipeline_usage/doc_preprocessor.md)（Python #L348、CLI #L146、结果示例 #L335）。

**二次开发**：方向分类 [doc_img_orientation_classification.py:21](PaddleOCR/paddleocr/_models/doc_img_orientation_classification.py#L21)（PP-LCNet_x1_0_doc_ori）、弯曲矫正 [text_image_unwarping.py:23](PaddleOCR/paddleocr/_models/text_image_unwarping.py#L23)（UVDoc）；在其它产线里用 `use_doc_orientation_classify` / `use_doc_unwarping` 开关开启。

### 5.9 文档翻译 PPDocTranslation

> 对应场景 4.7 版式保持的文档翻译；强依赖 LLM。

**可跑 demo**：

```python
from paddleocr import PPDocTranslation
pipeline = PPDocTranslation()
visual = pipeline.visual_predict("doc.pdf")   # 版面解析
translated = pipeline.translate(...)          # 翻译（需 LLM 配置，见教程）
```

```bash
paddleocr pp_doctranslation -i doc.pdf
```

**docs 导读**：[文档翻译教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-DocTranslation.md)（Python #L1367、CLI #L693、translate 返回 #L2632）。

**二次开发**：`visual_predict` [pp_doctranslation.py:175](PaddleOCR/paddleocr/_pipelines/pp_doctranslation.py#L175)、`translate` [#L279](PaddleOCR/paddleocr/_pipelines/pp_doctranslation.py#L279)。

### 5.10 多模态单模型（DocVLM / ChartParsing / DocUnderstanding）

> 不经过产线的单模型入口，适合自己编排多模态流程。

- **DocVLM**（文档 VLM，默认 PP-DocBee2-3B）：[doc_vlm.py:22](PaddleOCR/paddleocr/_models/doc_vlm.py#L22)，教程 [doc_vlm.md](PaddleOCR/docs/version3.x/module_usage/doc_vlm.md)。
- **ChartParsing**（图表→表格，PP-Chart2Table）：[chart_parsing.py:22](PaddleOCR/paddleocr/_models/chart_parsing.py#L22)，教程 [chart_parsing.md](PaddleOCR/docs/version3.x/module_usage/chart_parsing.md)。
- **DocUnderstanding**（`{image, query}` 文档问答）：[doc_understanding.py:26](PaddleOCR/paddleocr/_pipelines/doc_understanding.py#L26)，教程 [doc_understanding.md](PaddleOCR/docs/version3.x/pipeline_usage/doc_understanding.md)。

单模型通用入口：`from paddleocr import XxxModel; m = XxxModel(); m.predict(...)`，基类 [models/base.py:30-46](PaddleOCR/paddleocr/_models/base.py#L30-L46)。

---

## 六、准确率评估

### 6.1 分模块指标（各子任务口径不同）

复杂文档解析是多个子任务串联，**没有单一「总准确率」**，各模块有自己的指标：

| 子任务 | 指标 | 典型值 | 指标代码（点击跳转） |
|---|---|---|---|
| 文档方向分类 | Top-1 Acc | 99.06% | [cls_metric.py:16-48](PaddleOCR/ppocr/metrics/cls_metric.py#L16-L48) |
| 版面检测 | mAP(0.5) | PP-DocLayout_plus-L 83.2 | 走 PaddleDetection COCO，仓库内无实现 |
| 文本检测 | Hmean（P/R/F1） | PP-OCRv5_server_det 83.8 | [eval_det_iou.py:199-225](PaddleOCR/ppocr/metrics/eval_det_iou.py#L199-L225) |
| 文本识别 | Avg Accuracy（整串精确匹配） | PP-OCRv5_server_rec 86.38 | [rec_metric.py:23-78](PaddleOCR/ppocr/metrics/rec_metric.py#L23-L78) |
| 表格结构 | acc（token 精确匹配，训练主指标） | SLANet_plus 63.69 | [table_metric.py:18-70](PaddleOCR/ppocr/metrics/table_metric.py#L18-L70) |
| 公式 | BLEU（En/Zh） | PP-FormulaNet_plus-L 92.22/90.64 | [bleu.py:218-243](PaddleOCR/ppocr/metrics/bleu.py#L218-L243) |
| 印章检测 | Hmean | 98.40 | 同检测指标 |
| KIE | macro-F1（名为 hmean） | — | [kie_metric.py:42-62](PaddleOCR/ppocr/metrics/kie_metric.py#L42-L62) |

**指标计算口径（关键，避免误读）**：

- 检测 Hmean：`precision=matched/numDetCare`、`recall=matched/numGtCare`、`hmean=2PR/(P+R)`，全局求和后一次算（[eval_det_iou.py:199-225](PaddleOCR/ppocr/metrics/eval_det_iou.py#L199-L225)）。⚠️ 贪心匹配按索引顺序、不按置信度，`compute_ap` 已实现但未接入。
- 识别：`RecMetric` 输出 `acc`（整串精确匹配率，[rec_metric.py:52-53](PaddleOCR/ppocr/metrics/rec_metric.py#L52-L53)）与 `norm_edit_dis`（=1−Levenshtein 归一化距离，**是相似度不是 CER**，[rec_metric.py:51/60](PaddleOCR/ppocr/metrics/rec_metric.py#L51)）。官方「识别 Avg Accuracy」即 `acc`。
- 表格：训练主指标是 `TableMetric` 的 `acc`（结构 token 串精确匹配）；TEDS 是独立离线脚本（APTED 树编辑距离，[table_metric.py:160-188](PaddleOCR/ppstructure/table/table_metric/table_metric.py#L160-L188)），**不接入 `tools/eval.py` 主指标**。
- KIE：`KIEMetric` 返回的 `hmean` 实为各类 F1 的**宏平均**，不是检测的 P/R/H 三元组。

### 6.2 端到端指标（整体解析质量）

- **OmniDocBench**：PaddleOCR-VL-1.6 达 **96.3%**，v1.5 达 94.5%（[算法文档](PaddleOCR/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.6.md)）。
- **PP-ChatOCRv4** 信息抽取 Avg Recall **85.55%**（对比 GPT-4o 63.47%、Qwen2.5-VL-72B 80.26%，[算法文档](PaddleOCR/docs/version3.x/algorithm/PP-ChatOCRv4/PP-ChatOCRv4.md)）。

> 公开分数只能用作上限参考；自建集上的端到端评测流程见 [6.5](#65-文档级端到端评测-demo)。

### 6.3 评测数据来源与格式

#### 6.3.1 三种数据来源，用途不同

| 来源 | 用来回答什么 | 怎么拿 | 注意 |
|---|---|---|---|
| **官方演示数据** | 评测脚本能不能跑通 | PaddleX demo：[检测](https://paddle-model-ecology.bj.bcebos.com/paddlex/data/ocr_det_dataset_examples.tar) / [识别](https://paddle-model-ecology.bj.bcebos.com/paddlex/data/ocr_rec_dataset_examples.tar) / [表格](https://paddle-model-ecology.bj.bcebos.com/paddlex/data/table_rec_dataset_examples.tar) / [公式](https://paddle-model-ecology.bj.bcebos.com/paddlex/data/ocr_rec_latexocr_dataset_example.tar) | 只验证流程，不代表业务精度 |
| **公开基准** | 和 SOTA/竞品比处于什么位置 | [OmniDocBench](https://github.com/opendatalab/OmniDocBench)、[PubLayNet](https://github.com/ibm-aur-nlp/PubLayNet)、[PubTabNet](https://github.com/ibm-aur-nlp/PubTabNet)、[XFUND](https://github.com/doc-analysis/XFUND)、ICDAR2015 | 可能进过训练集；指标口径不完全一致 |
| **自建业务集** | 能不能上线、选哪个方案 | 生产抽样 → 人工标注 → 版本冻结 | **唯一能作为验收依据的数据** |

#### 6.3.2 自建集怎么抽、怎么标

- **按文档划分，不按页划分**：同一文档的所有页只能进入 train/val/test 之一，避免同文档泄漏。
- **分层抽样**：文档类型（合同/财报/论文/票据/古籍）、来源（电子 PDF/扫描/拍照）、语言、是否含表格/公式/印章/手写，每层都要有样本。
- **规模建议**：每种主要类型 ≥ 100 页，总量 ≥ 300 页；难例（倾斜、模糊、印章压字、无线表格、手写）≥ 20%。
- **GT 制作**：电子 PDF 先用 PyMuPDF 抽文本层做初稿，再人工校正为 Markdown；扫描件人工转写；表格单独存 GT HTML，公式存 LaTeX，KIE 存「字段 → 值」JSON。
- **质检与冻结**：抽 10% 双人独立标注，NED 一致性 < 0.95 的样本重新仲裁；test set 打 tag/hash，只用于最终验收，不参与调参。

```python
# 仅用于生成 GT 初稿：电子版 PDF 抽文本层，随后必须人工校正
import fitz  # pip install pymupdf

doc = fitz.open("eval_doc/pdf/report_001.pdf")
text = "\n".join(page.get_text("text") for page in doc)
with open("eval_doc/gt_md/report_001.md", "w", encoding="utf-8") as f:
    f.write(text)
```

#### 6.3.3 四种标注格式长什么样

**文本检测**（每行：图片相对路径 + `\t` + JSON）：

```text
images/img_61.jpg	[{"transcription": "MASA", "points": [[310, 104], [416, 141], [418, 216], [312, 179]]}, {"transcription": "###", "points": [[0, 0], [10, 0], [10, 10], [0, 10]]}]
```

- `points`：从左上角开始顺时针的四个点；`transcription="###"` 表示该框不参与评测/训练。

**文本识别**（每行：图片相对路径 + `\t` + 文本）：

```text
images/word_001.jpg	简单可依赖
images/word_002.jpg	用科技让复杂的世界更简单
```

- 图片路径相对 `Eval.dataset.data_dir`；分隔符默认 `\t`，文件用 UTF-8。

**表格结构**（每行一个 JSON；下面是最小示意，`cells` 与 `structure` 中的 `<td>` 及 `colspan/rowspan` 的 `>` 按顺序对应）：

```json
{"filename": "table_001.jpg", "html": {"cells": [{"tokens": ["指标"]}, {"tokens": ["本期"]}, {"tokens": ["营业收入"]}, {"tokens": ["1,234"]}], "structure": {"tokens": ["<tr>", "<td>", "</td>", "<td>", "</td>", "</tr>", "<tr>", "<td>", "</td>", "<td>", "</td>", "</tr>"]}}}
```

- 真实标注还会含 `<thead>/<tbody>/<b>/<i>`、`colspan/rowspan` 等 token；最省事的做法是直接下载 6.4 的表格 demo 数据看现成格式。

**KIE**（每个文档一个 GT JSON，评测时逐字段比对）：

```json
{"驾驶室准乘人数": "2", "车辆型号": "EQ1234"}
```

- 如果训练 KIE 模型，标注是 XFUND 风格（OCR 文本框 + `label` 字段）；如果只评测 PP-ChatOCRv4，用上面的「字段 → 值」JSON 即可。

### 6.4 模块级评测 Demo

> 目标：用 `tools/eval.py` 在自建集上复现官方指标。以下命令都在仓库根目录执行，路径按需替换。

#### 6.4.1 文本识别（最常用）

目录：

```text
eval_rec/
├── images/
│   ├── 0001.jpg
│   └── ...
└── val.txt
```

`val.txt`：

```text
images/0001.jpg	增值税专用发票
images/0002.jpg	2026年第一季度经营分析
```

把业务标注（CSV）转成 `val.txt`：

```python
import csv

with open("labels.csv", encoding="utf-8") as fin, \
     open("eval_rec/val.txt", "w", encoding="utf-8") as fout:
    for row in csv.DictReader(fin):          # 列名：image, text
        fout.write(f"{row['image']}\t{row['text']}\n")
```

跑评测：

```bash
python tools/eval.py \
  -c configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml \
  -o Global.pretrained_model=./weights/PP-OCRv5_server_rec_pretrained.pdparams \
     Eval.dataset.data_dir=./eval_rec \
     Eval.dataset.label_file_list='[./eval_rec/val.txt]'
```

输出（示意值）：

```text
metric eval ***************
acc:0.8638
norm_edit_dis:0.9256
```

- `acc` = 整串精确匹配率，就是官方表格里的 "Avg Accuracy"；`norm_edit_dis` = 1 − 归一化编辑距离，是**相似度不是 CER**（见 [6.1](#61-分模块指标各子任务口径不同)）。
- 想更贴近业务，可再按「字段/关键词是否命中」统计，而不是只看整串匹配。

#### 6.4.2 文本检测

目录同上，`val.txt` 换成检测格式（见 6.3.3）。跑：

```bash
python tools/eval.py \
  -c configs/det/PP-OCRv5/PP-OCRv5_server_det.yml \
  -o Global.pretrained_model=./weights/PP-OCRv5_server_det_pretrained.pdparams \
     Eval.dataset.data_dir=./eval_det \
     Eval.dataset.label_file_list='[./eval_det/val.txt]'
```

输出 `precision` / `recall` / `hmean`。注意 [6.1](#61-分模块指标各子任务口径不同) 的贪心匹配口径。

#### 6.4.3 表格结构

最快跑通：用官方 demo 数据。

```bash
wget https://paddle-model-ecology.bj.bcebos.com/paddlex/data/table_rec_dataset_examples.tar
tar -xf table_rec_dataset_examples.tar
python tools/eval.py \
  -c configs/table/SLANet_plus.yml \
  -o Global.pretrained_model=./weights/SLANet_plus_pretrained.pdparams \
     Eval.dataset.data_dir=./table_rec_dataset_examples \
     Eval.dataset.label_file_list='[./table_rec_dataset_examples/val.txt]'
```

输出 `acc` 是结构 token 串精确匹配，**不是 TEDS**；TEDS 见 6.5.2。

#### 6.4.4 公式（可选）

```bash
wget https://paddle-model-ecology.bj.bcebos.com/paddlex/data/ocr_rec_latexocr_dataset_example.tar
tar -xf ocr_rec_latexocr_dataset_example.tar
python tools/eval.py \
  -c configs/rec/PP-FormuaNet/PP-FormulaNet_plus-L.yaml \
  -o Global.pretrained_model=./weights/PP-FormulaNet_plus-L_pretrained.pdparams \
     Eval.dataset.data_dir=./ocr_rec_latexocr_dataset_example \
     Eval.dataset.label_file_list='[./ocr_rec_latexocr_dataset_example/val.txt]'
```

输出 `bleu_score`（官方表的 BLEU）与 `exp_rate`（exp_rate≤1/2/3 是不同容差下的整串命中率）。注意配置目录名在仓库里就是 `PP-FormuaNet`（拼写如此），不是 `PP-FormulaNet`。

### 6.5 文档级端到端评测 Demo

> 目标：回答「整份文档解析得好不好」。模块指标好不代表端到端好，因为前级错误会传导。

#### 6.5.1 数据怎么组织

```text
eval_doc/
├── pdf/
│   ├── contract_001.pdf
│   └── report_002.pdf
├── gt_md/
│   ├── contract_001.md
│   └── report_002.md
└── gt_tables/                  # 可选：表格单独评 TEDS
    ├── contract_001_t1.html
    └── report_002_t1.html
```

GT Markdown 示例：

````markdown
# 2026 年第一季度经营分析

## 一、总体情况

营业收入 **1,234 万元**，同比增长 12.3%。

| 指标 | 本期 | 同比 |
|---|---|---|
| 营业收入 | 1,234 | +12.3% |
| 净利润 | 210 | +8.1% |
````

- 同一份 PDF 先固定渲染参数（如 200 DPI）再评测，并记录 DPI。
- GT 不要用模型输出反填（循环评测）；扫描件人工转写，电子件抽文本层后人工校正。
- 表格在 `gt_md` 里保留 HTML 或 Markdown 均可，但 TEDS 需要 GT HTML。

#### 6.5.2 跑分脚本（NED + TEDS）

```python
# eval_doc_end2end.py
import re
from pathlib import Path

from paddleocr import PaddleOCRVL          # 换成 PPStructureV3 也可以
from rapidfuzz.distance import Levenshtein

ROOT = Path("eval_doc")
OUT = Path("pred_md")
pipeline = PaddleOCRVL()

def visible_text(md: str) -> str:
    md = re.sub(r"<[^>]+>", "", md)                        # HTML 标签
    md = re.sub(r"!\[[^\]]*\]\([^)]*\)", "", md)           # 图片
    md = re.sub(r"\[([^\]]*)\]\([^)]*\)", r"\1", md)       # 链接保留文字
    md = re.sub(r"^\s{0,3}#{1,6}\s*", "", md, flags=re.M)  # 标题符号
    md = re.sub(r"[*_`>|]", "", md)                        # 其余 Markdown 标记
    return re.sub(r"\s+", "", md)

def ned_acc(gt_md: str, pred_md: str) -> float:
    return 1.0 - Levenshtein.normalized_distance(
        visible_text(pred_md), visible_text(gt_md)
    )

OUT.mkdir(exist_ok=True)

scores = []
for pdf in sorted((ROOT / "pdf").glob("*.pdf")):
    pages = list(pipeline.predict(str(pdf), temperature=0.0))  # PPStructureV3 则去掉 temperature
    pred_md = pipeline.concatenate_markdown_pages([p.markdown for p in pages])
    gt_md = (ROOT / "gt_md" / f"{pdf.stem}.md").read_text(encoding="utf-8")

    (OUT / f"{pdf.stem}.md").write_text(pred_md, encoding="utf-8")

    acc = ned_acc(gt_md, pred_md)
    scores.append(acc)
    print(f"{pdf.stem}: {acc:.4f}")

print(f"N={len(scores)} 平均 NED 准确率={sum(scores)/len(scores):.4f}")
```

- `temperature=0.0` 固定解码，保证可复现；正式对比还要固定 `max_new_tokens`、模型版本、推理后端。
- `concatenate_markdown_pages` 按页序合并多页 Markdown，避免同 PDF 多页结果互相覆盖。
- `rapidfuzz` 是 `ppocr` 训练侧依赖；只装了 `paddleocr` 的话先 `pip install rapidfuzz`。

表格 TEDS（与 NED 分开报）：

```python
from pathlib import Path

from paddleocr import PPStructureV3
from ppstructure.table.table_metric.table_metric import TEDS

structure = PPStructureV3()
teds = TEDS(n_jobs=4)

# 以单份 PDF 为例：预测 HTML 从 PP-StructureV3 结果中取
pred_htmls = []
for res in structure.predict("eval_doc/pdf/report_002.pdf"):
    for table in res.json.get("table_res_list", []):
        pred_htmls.append(table["pred_html"])

gt_htmls = [
    Path("eval_doc/gt_tables/report_002_t1.html").read_text(encoding="utf-8")
]

# 实际评测时按「文档 + 表格编号」对齐；这里要求数量、顺序一一对应
assert len(pred_htmls) == len(gt_htmls)
scores = teds.batch_evaluate_html(pred_htmls, gt_htmls)
print(f"TEDS={sum(scores)/len(scores):.4f}")
```

- TEDS 脚本在 `ppstructure/`（旧目录）但仍是仓库内唯一实现；需要 `lxml`、`apted`。
- 只看文本不看结构时，NED 会把表格内容当普通文本；表格入数仓必须单独看 TEDS。

#### 6.5.3 阅读顺序与结构指标（可选）

- **标题层级**：抽 GT 与预测的标题文本序列，算有序匹配率。
- **阅读顺序**：按 `block_order` 对比 GT 段落序号，算相邻正确率或 Kendall tau。
- **跨页表格**：统计跨页表格合并正确率（PaddleOCR-VL 的 `restructure_pages` 支持）。

这些指标没有统一脚本，按业务定义写十几行 Python 即可；关键是**评测口径在跑之前就固定**。

### 6.6 KIE 字段抽取评测 Demo

数据组织：

```text
kie_eval/
├── images/
│   └── cert_001.png
├── gt/
│   └── cert_001.json
└── keys.json
```

`gt/cert_001.json`：

```json
{"驾驶室准乘人数": "2", "车辆型号": "EQ1234"}
```

`keys.json`：

```json
["驾驶室准乘人数", "车辆型号"]
```

评测脚本：

```python
# eval_kie.py
import json
import os
from pathlib import Path

from paddleocr import PPChatOCRv4Doc

chat_bot_config = {
    "module_name": "chat_bot",
    "model_name": "ernie-3.5-8k",
    "base_url": "https://qianfan.baidubce.com/v2",
    "api_type": "openai",
    "api_key": os.environ["QIANFAN_API_KEY"],
}
retriever_config = {
    "module_name": "retriever",
    "model_name": "embedding-v1",
    "base_url": "https://qianfan.baidubce.com/v2",
    "api_type": "qianfan",
    "api_key": os.environ["QIANFAN_API_KEY"],
}
mllm_chat_bot_config = {
    "module_name": "chat_bot",
    "model_name": "PP-DocBee2",
    "base_url": "http://127.0.0.1:8080/",   # 本地 MLLM 服务
    "api_type": "openai",
    "api_key": "api_key",
}

pipeline = PPChatOCRv4Doc()

def predict_fields(img_path: str, keys: list[str]) -> dict:
    visual = pipeline.visual_predict(
        input=img_path,
        use_doc_orientation_classify=False,
        use_doc_unwarping=False,
        use_common_ocr=True,
        use_seal_recognition=True,
        use_table_recognition=True,
    )
    visual_info = [r["visual_info"] for r in visual]
    vector_info = pipeline.build_vector(
        visual_info, flag_save_bytes_vector=True, retriever_config=retriever_config
    )
    mllm_res = pipeline.mllm_pred(
        input=img_path, key_list=keys, mllm_chat_bot_config=mllm_chat_bot_config
    )
    chat = pipeline.chat(
        key_list=keys,
        visual_info=visual_info,
        vector_info=vector_info,
        mllm_predict_info=mllm_res["mllm_res"],
        chat_bot_config=chat_bot_config,
        retriever_config=retriever_config,
    )
    return chat["chat_res"]

keys = json.loads(Path("kie_eval/keys.json").read_text(encoding="utf-8"))

exact = contains = total = 0
for img in sorted(Path("kie_eval/images").glob("*.png")):
    gt = json.loads((Path("kie_eval/gt") / f"{img.stem}.json").read_text(encoding="utf-8"))
    pred = predict_fields(str(img), keys)
    for k in keys:
        pred_v = str(pred.get(k, "")).strip()
        gt_v = str(gt[k]).strip()
        total += 1
        exact += pred_v == gt_v
        contains += gt_v in pred_v

print(f"field exact acc={exact/total:.4f} contains recall={contains/total:.4f}")
```

- `keys.json` 是评测字段清单；实际调用传 GT 的 key 即可。
- LLM 输出有波动：固定 temperature（服务支持时）、同一份数据跑 3 次，报告均值和方差。
- 长字段（地址、金额）同时报 exact 和 contains；数值字段先做单位/千分位归一化。
- 密钥走环境变量，不要写进代码（见 [8.5](#85-生产最佳实践)）。

### 6.7 推理速度 Benchmark Demo

第一层：端到端延迟与吞吐。

```python
# bench_latency.py
import statistics
import time

from paddleocr import PaddleOCR

pipeline = PaddleOCR()
image = "sample.png"

for _ in range(10):            # warmup
    pipeline.predict(image)

lat = []
for _ in range(100):
    t0 = time.perf_counter()
    pipeline.predict(image)
    lat.append((time.perf_counter() - t0) * 1000)

lat.sort()
p50 = statistics.median(lat)
p95 = lat[min(len(lat) - 1, int(len(lat) * 0.95))]
print(f"p50={p50:.1f}ms p95={p95:.1f}ms QPS={1000 / statistics.mean(lat):.2f}")
```

第二层：逐算子耗时（定位瓶颈）。

```python
import os

os.environ["PADDLE_PDX_PIPELINE_BENCHMARK"] = "True"

from paddleocr import PaddleOCR, benchmark

pipeline = PaddleOCR()
benchmark.start_warmup()
for _ in range(50):
    pipeline.predict("sample.png")
benchmark.stop_warmup()
for _ in range(100):
    pipeline.predict("sample.png")
benchmark.print_pipeline_data()
benchmark.save_pipeline_data("./benchmark")   # 输出 detail.csv / summary.csv
```

- 报耗时必须带硬件、精度（fp16/fp32）、引擎、batch、输入分辨率；否则数字不可比。
- 高并发看 QPS 和尾延迟（p95/p99），不要只看单张平均值。

### 6.8 结果解读与验收建议

- **先定业务口径，再选指标**：整页入 RAG 看「关键信息是否可用」，不一定追 NED；表格入数仓必须看 TEDS；KIE 看字段级 F1。
- **分层报告**：按文档类型、扫描方式、语言、是否含表格/公式/印章分组，平均值会掩盖短板。
- **看长尾**：报 P5（最差 5%）分数和 badcase 清单，生产体验由长尾决定。
- **给区间**：100–300 页的测试集，NED 的置信区间通常有 ±2–3 个百分点；对外汇报用「均值 ± 95% CI」，不要给单点。
- **公平对比**：对齐 `ocr_version`（见 [3.5](#35-两条解析路线的原理) 的警告）、图像 DPI、是否开预处理、推理引擎、模型版本；记录 commit。
- **冻结协议**：同一 test set、同一参数、同一硬件；升级 minor 版本必须重跑回归（见 [8.5](#85-生产最佳实践)）。
- **显著性**：小样本用 bootstrap 或配对检验；差异小于置信区间时不要宣称「更好」。

```python
# bootstrap 95% 置信区间
import numpy as np

rng = np.random.default_rng(0)
boot = [rng.choice(scores, len(scores), replace=True).mean() for _ in range(2000)]
lo, hi = np.quantile(boot, [0.025, 0.975])
print(f"mean={np.mean(scores):.4f} 95% CI=[{lo:.4f}, {hi:.4f}]")
```

---

## 七、准确率提升路径

按「先定位、再施策」。

### 7.1 先分模块定位（诊断）

流水线串联，**前级错误会传导到后级**。依次检查：① 版面是否漏框/错分类 → ② 文本检测/识别是否漏字/错字 → ③ 表格/公式/印章各自是否正确 → ④ 阅读顺序/Markdown 还原是否正确。可单独跑对应子产线比对。

### 7.2 四类提升手段（由易到难）

**① 换更大/更专的模型（最快）**：同模块有精度梯度。例：版面 PP-DocLayout-S(70.9)→M(75.2)→L(90.4)→plus-L(83.2,20类)；识别 mobile(81.29)→server(86.38)。代价是耗时与体积上升（见 6.1 表与各模块 [module_usage](PaddleOCR/docs/version3.x/module_usage/module_overview.md)）。

**② 预处理与后处理调参（零训练成本）**：
- 版面：`layout_threshold`(0.5)、`layout_merge_bboxes_mode`(large/small/union)、`layout_unclip_ratio`；
- 文本检测：`text_det_thresh`(0.3)、`text_det_box_thresh`(0.6)、`text_det_unclip_ratio`(2.0)、`text_det_limit_side_len`；
- 文本识别：`text_rec_score_thresh`(0.0)；
- 开关：`use_doc_orientation_classify` / `use_doc_unwarping` / `use_textline_orientation`（扫描/拍摄件建议开）；`use_table_recognition` / `use_seal_recognition` / `use_chart_parsing` 按文档类型开关，避免无用模块引入噪声。

**③ 数据微调（针对你的场景，最有效）**：每模块支持二次训练，训练后无缝集成回产线。以识别为例，最小路径：

```bash
python tools/train.py -c configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml \
  -o Global.pretrained_model=官方权重 Global.save_model_dir=./output \
     Train.dataset.data_dir=./data Train.dataset.label_file_list=./data/train.txt \
     Eval.dataset.data_dir=./data Eval.dataset.label_file_list=./data/val.txt
```

- 关键点：`-o` 点分路径覆盖（[merge_config](PaddleOCR/tools/program.py#L88-L115)）；换字符字典时 rec 头 `out_channels` **自动按字典长度回填**（[train.py:80-142](PaddleOCR/tools/train.py#L80-L142)），无需手改结构。
- 完整链路：训练 [train.py](PaddleOCR/tools/train.py) → 评估 [eval.py](PaddleOCR/tools/eval.py) → 导出 [export_model.py](PaddleOCR/tools/export_model.py) → 产线用 `model_dir` 指回。模板配置：[configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml](PaddleOCR/configs/rec/PP-OCRv5/PP-OCRv5_server_rec.yml)。

**④ VLM 兜底（最省事）**：流水线某模块反复调不好，直接切 PaddleOCR-VL 端到端（或 PP-ChatOCRv4 的 MLLM 模块），用大模型覆盖古籍/生僻字/印章/复杂图表等难例。

---

## 八、企业级部署（工业级使用）

### 8.1 服务化部署（Serving / Docker / vLLM / Triton）

- **VLM 高并发三容器**（推荐生产方案）：`客户端 → FastAPI 网关 → Triton → vLLM`，见 [hps/README](PaddleOCR/deploy/paddleocr_vl_docker/hps/README.md)、[compose.yaml](PaddleOCR/deploy/paddleocr_vl_docker/hps/compose.yaml)、[pipeline_config_vllm.yaml](PaddleOCR/deploy/paddleocr_vl_docker/pipeline_config_vllm.yaml)。支持 9 种加速卡（[accelerators/](PaddleOCR/deploy/paddleocr_vl_docker/accelerators/)）。
- **服务化部署总览**：[serving 文档](PaddleOCR/docs/version3.x/inference_deployment/serving/serving.md)；官方托管 API 的多语言接入见 [paddleocr_official_api](PaddleOCR/docs/version3.x/inference_deployment/serving/paddleocr_official_api/overview.md)。
- **经典 C++ 部署**：[cpp 本地部署](PaddleOCR/docs/version3.x/inference_deployment/local_inference/cpp/cpp_local_deployment.md)、[deploy/cpp_infer](PaddleOCR/deploy/cpp_infer/)。
- 并发调优参数（`HPS_MAX_CONCURRENT_INFERENCE_REQUESTS`、Triton `max_batch_size`、`instance_group`）见 [hps/README:107-209](PaddleOCR/deploy/paddleocr_vl_docker/hps/README.md#L107-L209)。

### 8.2 高性能推理（FP16 / TensorRT / OpenVINO / 多进程）

- 引擎切换：`paddle_static`/`paddle_dynamic`/`transformers`/`onnxruntime`，见 [inference_engine 文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/inference_engine.md)。
- 加速组合：FP16、TensorRT、OpenVINO、MKLDNN（`precision=fp16`、`use_tensorrt`、`enable_mkldnn`），见 [high_performance_inference](PaddleOCR/docs/version3.x/inference_deployment/local_inference/high_performance_inference.md)。
- 并行：多 GPU 多进程见 [parallel_inference](PaddleOCR/docs/version3.x/inference_deployment/local_inference/parallel_inference.md)。
- 跨平台：Android/iOS 走 ONNX Runtime（[android](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/android_deployment.md)、[ios](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/ios_deployment.md)、[浏览器](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/browser.md)、[paddleocr-js](PaddleOCR/paddleocr-js/README.md)）。

### 8.3 多语言 SDK

- **官方托管 API SDK**：[Python 客户端](PaddleOCR/paddleocr/_api_client/) · [Go](PaddleOCR/api_sdk/go/README.md) · [TypeScript](PaddleOCR/api_sdk/typescript/README.md)，submit→poll→fetch 模式见 [client.py](PaddleOCR/paddleocr/_api_client/client.py)。
- **C++**：[cpp 部署文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/cpp/cpp_local_deployment.md)。

### 8.4 Agent 集成（MCP / LangChain / Skills）

- **MCP 服务器**：暴露 `ocr`/`pp_structurev3`/`paddleocr_vl` 三个工具，推理来源 local/aistudio/qianfan/self_hosted（[providers.py:21-25](PaddleOCR/mcp_server/paddleocr_mcp/providers.py#L21-L25)）。用法：[mcp_server/README](PaddleOCR/mcp_server/README.md)、[集成文档](PaddleOCR/docs/version3.x/integrations/mcp_server.md)。
- **LangChain 加载器**：[PaddleOCRVLLoader](PaddleOCR/langchain-paddleocr/README.md)。
- **Agent Skills**：`paddleocr api` CLI 指令集（[skills/README](PaddleOCR/skills/README.md)、[集成文档](PaddleOCR/docs/version3.x/integrations/skills.md)）。

### 8.5 生产最佳实践

- **版本锁定**：3.0→3.7 一年发 8 个 minor、默认模型多次变更（mobile→server→medium），生产把 `paddleocr`/`paddlex`/模型权重三者一起锁定，升级按 minor 回归。
- **离线部署**：模型默认联网自动下载，离线要预拉模型/镜像（见 [安装文档](PaddleOCR/docs/version3.x/installation.md)）。
- **密钥安全**：`--qianfan_api_key` 等 CLI 明文传参不安全（[pp_chatocrv4_doc.py:671-672](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L671-L672) 有 FIXME），生产一律走环境变量。
- **性能监控**：产线级 benchmark 逐算子溯源（[benchmark 文档](PaddleOCR/docs/version3.x/inference_deployment/others/benchmark.md)）。
- **依赖分层**：核心 OCR 与文档解析可选依赖分离，按需装 `paddleocr[doc]` 等分组（[安装文档](PaddleOCR/docs/version3.x/installation.md)）。
- **引擎能力差异**：`transformers`/`onnxruntime` 下部分公式/表格模型不可用，需按引擎关模块或换模型（[inference_engine 文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/inference_engine.md)）。

### 8.6 模型压缩（量化 / 剪枝 / 自动压缩）

- [量化 quant](PaddleOCR/deploy/slim/quantization/README.md) · [剪枝 prune](PaddleOCR/deploy/slim/prune/README.md) · [自动压缩 auto_compression](PaddleOCR/deploy/slim/auto_compression/README.md)。导出量化/剪枝模型后体积与耗时下降、精度轻微损失。

---

## 九、多模态解析

三条路径，按「要什么」选择：

| 路径 | 实现 | 适合 |
|---|---|---|
| 端到端 VLM | [PaddleOCRVL](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L37) / [DocVLM](PaddleOCR/paddleocr/_models/doc_vlm.py#L22)（默认 PP-DocBee2-3B） | 整页图像→Markdown/JSON，融合图像+文本+版面 |
| 流水线+LLM/MLLM | [PPChatOCRv4Doc](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L23) | OCR 结构化→向量检索→MLLM→LLM 抽取 |
| 专用多模态子任务 | [ChartParsing](PaddleOCR/paddleocr/_models/chart_parsing.py#L22)（PP-Chart2Table）、[DocUnderstanding](PaddleOCR/paddleocr/_pipelines/doc_understanding.py#L26) | 图表→表格、`{image,query}` 问答 |

- PPChatOCRv4 数据流：`visual_predict（版面+OCR+表格+印章）→ build_vector（向量化）→ mllm_pred（PP-DocBee，可选）→ chat（LLM 抽取）`，见 [pp_chatocrv4_doc.py:84-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L84-L279)。
- demo/用法：[doc_vlm 模块](PaddleOCR/docs/version3.x/module_usage/doc_vlm.md)、[chart_parsing 模块](PaddleOCR/docs/version3.x/module_usage/chart_parsing.md)、[doc_understanding 教程](PaddleOCR/docs/version3.x/pipeline_usage/doc_understanding.md)。

---

## 十、产品演进时间线（2020-2026）

> 口径：日期取官方更新日志发布日（[README.md:63-133](PaddleOCR/README.md#L63-L133) 3.3–3.7/HPD、[docs/update/update.md](PaddleOCR/docs/update/update.md) 2020.05–3.2）。截至快照 commit `dab3fe3`。

### 10.1 三个阶段

| 阶段 | 时间 | 主线 |
|---|---|---|
| 工具期 | 2020–2022 | PP-OCR + PP-Structure V1/V2：检测/识别产业级，PDF→Word |
| 结构化期 | 2023–2024 | PP-OCRv4 + PP-ChatOCR + PaddleX 低代码：从版面走向 KIE |
| 文档 AI 期 | 2025–2026 | 3.x 重构 + PP-StructureV3 + PaddleOCR-VL：双轨 + Agent 生态 |

结构性转折只有两个：**2025.05 3.0**（推理层迁到 PaddleX 产线）和 **2025.10 3.3**（PaddleOCR-VL 加入，端到端变主推）。

### 10.2 关键节点

| 时间 | 版本/事件 | 对选型的含义 |
|---|---|---|
| 2020.05 | 开源（PP-OCR 起点） | PP-OCR 系列起点 |
| 2021.08 | 2.2 PP-Structure 首发 | 文档解析线诞生 |
| 2022.08 | 2.6 PP-StructureV2 | PDF→Word 一行命令，第一次产品化 |
| 2023.08 | 2.7 PP-OCRv4 + PP-ChatOCR | OCR 换代 + KIE 线开始 |
| 2024.10 | 2.9 PaddleX 低代码 | 3.x 产线化前奏 |
| 2025.03 | 2.10 12 模型 + 4 产线 | 3.x 模块清单预演 |
| 2025.05 | 3.0 PP-OCRv5/StructureV3/ChatOCRv4 | 当前 API/CLI 形态起点 |
| 2025.06 | 3.1 MCP Server | Agent 接入起点 |
| 2025.10 | 3.3 PaddleOCR-VL 0.9B（109 语言） | 端到端 VLM 线加入 |
| 2026.01 | 3.4 VL-1.5（OmniDocBench 94.5%） | VLM 进第一梯队 |
| 2026.05 | 3.6 VL-1.6（OmniDocBench v1.6 96.3%） | 当前精度 SOTA |
| 2026.06 | 3.7 PP-OCRv6（tiny/small/medium） | 当前 OCR 基线 |
| 2026.07 | HPD-Parsing | 高吞吐新选项 |

### 10.3 从时间线读出的 4 个选型判断

1. **3.x 小步快跑，生产必须锁版本**：3.0→3.7 约 13 个月发 8 个 minor，默认模型多次变（mobile→server→medium）。生产锁定 `paddleocr`+`paddlex`+模型权重，按 minor 回归。
2. **流水线与 VLM 节奏不同步**：PP-Structure V1→V3 近 4 年；PaddleOCR-VL 0.9B→1.6 仅 7 个月。且 3.7.x 的 `PPStructureV3` 仍只支持到 PP-OCRv5（[pp_structurev3.py:28](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L28)），`PaddleOCR` 默认已是 v6——对比先对齐 `ocr_version`。
3. **旧代际有明确退役节奏**：`ppstructure/`（V2）已标注弃用将删除；新项目从 [paddleocr/](PaddleOCR/paddleocr/) 起步，别从 V2 脚本抄。KIE 同理：旧 `ppstructure/kie` 已停维护。
4. **Agent/生态接口近一年才补齐**：MCP 2025.06、PaddleOCR.js 2026.04、Skills/API SDK 在 3.7.x。核心解析走本地 `paddleocr` API，MCP/官方 API 作编排层，保留降级到本地推理的开关。

---

## 十一、附：源码速查索引

> 全部为可点击链接（相对本仓库根目录）。按场景组织的开发地图（demo/文档/二次开发）见 **第五章**。

**高层 API（推理侧）**
- 统一导出：[paddleocr/__init__.py:17-43](PaddleOCR/paddleocr/__init__.py#L17-L43)
- 产线基类（配置合并）：[base.py:33-109](PaddleOCR/paddleocr/_pipelines/base.py#L33-L109)
- 配置覆盖协议：[utils.py:16-30](PaddleOCR/paddleocr/_pipelines/utils.py#L16-L30)
- PP-StructureV3 拼装：[pp_structurev3.py:307-528](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528)
- PaddleOCR-VL 后端：[paddleocr_vl.py:27-34](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L27-L34)
- PP-ChatOCRv4 RAG 流程：[pp_chatocrv4_doc.py:84-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L84-L279)
- 单模型基类：[models/base.py:30-82](PaddleOCR/paddleocr/_models/base.py#L30-L82)

**训练建模库（ppocr）**
- 模型工厂：[architectures/__init__.py:27-35](PaddleOCR/ppocr/modeling/architectures/__init__.py#L27-L35)
- 模型组装：[base_model.py:27-117](PaddleOCR/ppocr/modeling/architectures/base_model.py#L27-L117)
- Backbone 工厂：[backbones/__init__.py:18-156](PaddleOCR/ppocr/modeling/backbones/__init__.py#L18-L156)
- 检测 Hmean：[eval_det_iou.py:199-225](PaddleOCR/ppocr/metrics/eval_det_iou.py#L199-L225)
- 识别 Acc/相似度：[rec_metric.py:23-78](PaddleOCR/ppocr/metrics/rec_metric.py#L23-L78)
- 表格 acc：[table_metric.py:18-70](PaddleOCR/ppocr/metrics/table_metric.py#L18-L70)
- KIE macro-F1：[kie_metric.py:42-62](PaddleOCR/ppocr/metrics/kie_metric.py#L42-L62)

**旧版（已弃用）**
- StructureSystem：[predict_system.py:44-202](PaddleOCR/ppstructure/predict_system.py#L44-L202)
- 表格 TEDS：[table_metric.py:109-235](PaddleOCR/ppstructure/table/table_metric/table_metric.py#L109-L235)

**训练/导出链路**
- 训练：[train.py](PaddleOCR/tools/train.py) · 评估：[eval.py](PaddleOCR/tools/eval.py) · 导出：[export_model.py:419-547](PaddleOCR/ppocr/utils/export_model.py#L419-L547)
- 配置加载/合并：[program.py:75-115](PaddleOCR/tools/program.py#L75-L115)

**部署与生态**
- VLM 高并发部署：[hps/README](PaddleOCR/deploy/paddleocr_vl_docker/hps/README.md) · [compose.yaml](PaddleOCR/deploy/paddleocr_vl_docker/hps/compose.yaml)
- MCP：[mcp_server/README](PaddleOCR/mcp_server/README.md) · LangChain：[langchain-paddleocr/README](PaddleOCR/langchain-paddleocr/README.md) · Skills：[skills/README](PaddleOCR/skills/README.md)
- 浏览器 SDK：[paddleocr-js/README](PaddleOCR/paddleocr-js/README.md) · Go SDK：[api_sdk/go/README](PaddleOCR/api_sdk/go/README.md) · TS SDK：[api_sdk/typescript/README](PaddleOCR/api_sdk/typescript/README.md)

**文档**
- 产线总览：[pipeline_overview](PaddleOCR/docs/version3.x/pipeline_usage/pipeline_overview.md) · 模型清单：[model_list](PaddleOCR/docs/version3.x/model_list.md) · benchmark：[benchmark](PaddleOCR/docs/version3.x/inference_deployment/others/benchmark.md)
