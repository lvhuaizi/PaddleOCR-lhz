# PaddleOCR 企业级使用指南：原理 · 场景配置 · 源码导航 · 企业部署

> 分析对象：本地仓库 `PaddleOCR/`（`main` 分支，commit `dab3fe3`，PaddleOCR 3.7.x）
> 文档定位：给企业级产品的工程师——边读原理、边**点击跳转到源码查看实现细节与 demo**，再落到工业级部署方法。

---

## 一、阅读指南（先读这段）

### 1.1 链接怎么用

本文所有内容点都带**可点击链接**，直接跳到本地仓库源码/文档：

- **单行**：`[pp_structurev3.py:31](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L31)` → 打开文件并定位到第 31 行。
- **区间**：`[pp_structurev3.py:307-528](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528)` → 定位到 307–528 行。
- **文件/目录**：`[paddleocr/_pipelines/](PaddleOCR/paddleocr/_pipelines/)` → 打开文件或目录。
- **用法文档（demo）**：`[PP-StructureV3 用法](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md)` → 打开官方使用教程（含 Python/CLI 示例）。

> 链接路径基准：本文档位于仓库**父目录**，故所有路径以 `PaddleOCR/` 开头。在 VSCode 中按 `Ctrl+Shift+V` 打开 Markdown 预览后 **Ctrl+点击** 即可跳转；`#L` 锚点在 VSCode 与 GitHub/GitLab 均生效（个别 VSCode 版本若未滚动到行，仍会打开文件）。

### 1.2 阅读顺序建议

- 只想知道「我该用哪个、怎么跑」→ 直接读 **第二章（选型地图）+ 第四章（场景配置）**；
- 想搞懂「为什么这么设计、怎么改」→ 读 **第三章（核心原理）**；
- 关心「效果怎么量化、上不去怎么办」→ 读 **第五章（准确率评估）+ 第六章（提升路径）**；
- 关心「怎么上线、怎么扛并发」→ 读 **第七章（企业级部署）**。

---

## 二、总览与选型地图

### 2.1 一句话定位

PaddleOCR 已从「OCR 工具」演进为「**文档 AI 引擎（Document AI Engine）**」：把 PDF/图片转成 LLM 可直接消费的结构化数据（JSON/Markdown）。两条解析路线并行：

| 路线 | 原理 | 输出 | 何时选 |
|---|---|---|---|
| **PP-StructureV3**（流水线） | 版面→OCR→表格→公式→印章→图表，各用专用小模型拼装 | 带**细粒度坐标**的 Markdown/JSON | 要坐标/表格单元格结构/模块可替换 |
| **PaddleOCR-VL**（端到端 VLM） | 单个 0.9B 视觉语言模型整页读取 | 纯 Markdown/JSON | 要端到端精度、直接入 RAG |

详见 [第三章核心原理](#三核心原理) 与 [两条路线源码](#34-两条解析路线的原理)。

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

完整时间线与选型含义见 [第九章](#九产品演进时间线2020-2026)。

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

> 每个场景给：**推荐方案 → 命令 → 关键配置项 → 源码 → 用法文档（demo）**。命令中的参数覆盖机制见 [create_config_from_structure](PaddleOCR/paddleocr/_pipelines/utils.py#L16-L30)。

### 4.1 通用 PDF → Markdown（入 RAG/知识库）

- **推荐**：PaddleOCR-VL（端到端精度最高，OmniDocBench v1.6 96.3%）。
- **命令**：`paddleocr doc_parser -i sample.pdf`（CLI 注册见 [paddleocr_vl.py](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L303)）
- **Python**：`from paddleocr import PaddleOCRVL; PaddleOCRVL().predict("sample.pdf")`
- **源码**：[PaddleOCRVL](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L37)；生成参数（temperature/top_p/max_new_tokens/min_pixels）见 [:100-155](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L100-L155)
- **demo/用法**：[PaddleOCR-VL 教程](PaddleOCR/docs/version3.x/pipeline_usage/PaddleOCR-VL.md) · [算法细节](PaddleOCR/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.6.md)

### 4.2 需要坐标 / 表格单元格结构 / 版面还原

- **推荐**：PP-StructureV3（输出细粒度坐标）。
- **命令**：`paddleocr pp_structurev3 -i sample.pdf`
- **Python**：`from paddleocr import PPStructureV3; PPStructureV3().predict("sample.pdf")`
- **源码**：[PPStructureV3](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L31) · [拼装结构](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L307-L528)
- **demo/用法**：[PP-StructureV3 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-StructureV3.md) · [算法细节](PaddleOCR/docs/version3.x/algorithm/PP-StructureV3/PP-StructureV3.md)

### 4.3 证件 / 票据 / 表单键值抽取（KIE）

- **推荐**：PP-ChatOCRv4-doc（OCR + LLM + MLLM + RAG 检索）。
- **命令**：`paddleocr pp_chatocrv4_doc -i cert.png -k 驾驶室准乘人数 --qianfan_api_key <key>`
- **Python**：`from paddleocr import PPChatOCRv4Doc`，流程 `visual_predict → build_vector → mllm_pred → chat`（[pp_chatocrv4_doc.py:84-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L84-L279)）
- **源码**：[PPChatOCRv4Doc](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L23) · [LLM 三段配置](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L417-L419)
- **demo/用法**：[PP-ChatOCRv4 教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-ChatOCRv4.md) · [算法与指标](PaddleOCR/docs/version3.x/algorithm/PP-ChatOCRv4/PP-ChatOCRv4.md)

### 4.4 表格密集文档

- **推荐**：PP-StructureV3（表格子产线）或 PaddleOCR-VL。
- **单独表格识别命令**：`paddleocr table_recognition_v2 -i table.png`
- **源码**：[TableRecognitionPipelineV2](PaddleOCR/paddleocr/_pipelines/table_recognition_v2.py#L25) · 训练配置 [configs/table/](PaddleOCR/configs/table/)
- **模块**：表格分类 [table_classification.py](PaddleOCR/paddleocr/_models/table_classification.py#L24)、结构识别 [table_structure_recognition.py](PaddleOCR/paddleocr/_models/table_structure_recognition.py#L34)、单元格检测 [table_cells_detection.py](PaddleOCR/paddleocr/_models/table_cells_detection.py#L24)
- **demo/用法**：[表格识别教程](PaddleOCR/docs/version3.x/pipeline_usage/table_recognition_v2.md) · [表格结构模块](PaddleOCR/docs/version3.x/module_usage/table_structure_recognition.md)

### 4.5 古籍 / 生僻字 / 印章 / 手写

- **推荐**：PaddleOCR-VL（VLM 对难例鲁棒性最强，天生融合印章/图表/古籍）。
- **命令**：`paddleocr doc_parser -i ancient.pdf`
- **单独印章**：`paddleocr seal_recognition -i seal.png`（[SealRecognition](PaddleOCR/paddleocr/_pipelines/seal_recognition.py#L25)、[seal_text_detection.py](PaddleOCR/paddleocr/_models/seal_text_detection.py#L27)）
- **demo/用法**：[印章识别教程](PaddleOCR/docs/version3.x/pipeline_usage/seal_recognition.md) · [印章模块](PaddleOCR/docs/version3.x/module_usage/seal_text_detection.md)

### 4.6 扫描件 / 拍照歪斜（预处理）

- **推荐**：开启 DocPreprocessor（方向分类 + UVDoc 弯曲矫正）。
- **命令**：`paddleocr doc_preprocessor -i scan.png`；在产线中开关 `use_doc_orientation_classify` / `use_doc_unwarping` / `use_textline_orientation`
- **源码**：[DocPreprocessor](PaddleOCR/paddleocr/_pipelines/doc_preprocessor.py#L25) · [方向分类模型](PaddleOCR/paddleocr/_models/doc_img_orientation_classification.py#L24) · [弯曲矫正模型](PaddleOCR/paddleocr/_models/text_image_unwarping.py#L34)
- **demo/用法**：[文档预处理教程](PaddleOCR/docs/version3.x/pipeline_usage/doc_preprocessor.md)

### 4.7 多语言 / 文档翻译

- **多语言 OCR**：`paddleocr ocr -i doc.png --lang=xx`（[PaddleOCR](PaddleOCR/paddleocr/_pipelines/ocr.py#L66)、语言路由 [_get_ocr_model_names](PaddleOCR/paddleocr/_pipelines/ocr.py#L361-L391)）
- **文档翻译**：`paddleocr pp_doctranslation -i doc.pdf`（[PPDocTranslation](PaddleOCR/paddleocr/_pipelines/pp_doctranslation.py#L24)）
- **demo/用法**：[OCR 教程](PaddleOCR/docs/version3.x/pipeline_usage/OCR.md) · [翻译教程](PaddleOCR/docs/version3.x/pipeline_usage/PP-DocTranslation.md)

---

## 五、准确率评估

### 5.1 分模块指标（各子任务口径不同）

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

### 5.2 端到端指标（整体解析质量）

- **OmniDocBench**：PaddleOCR-VL-1.6 达 **96.3%**，v1.5 达 94.5%（[算法文档](PaddleOCR/docs/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.6.md)）。
- **PP-ChatOCRv4** 信息抽取 Avg Recall **85.55%**（对比 GPT-4o 63.47%、Qwen2.5-VL-72B 80.26%，[算法文档](PaddleOCR/docs/version3.x/algorithm/PP-ChatOCRv4/PP-ChatOCRv4.md)）。

### 5.3 如何自建评测集跑分

1. **分模块评测**：[tools/eval.py](PaddleOCR/tools/eval.py#L35-L181) 加载训练 yaml + 权重，按 `Metric` 段计算指标。自建数据集按 [configs/](PaddleOCR/configs/) 对应任务的标注格式组织。
2. **产线级 benchmark（测速度）**：`PADDLE_PDX_PIPELINE_BENCHMARK=True` + `benchmark` API 采集端到端与逐模块耗时，见 [benchmark 文档](PaddleOCR/docs/version3.x/inference_deployment/others/benchmark.md)。
3. **文档级准确率**：用 OmniDocBench 公开基准，或自建「PDF + 人工标注 Markdown」对，用归一化编辑距离比对。

---

## 六、准确率提升路径

按「先定位、再施策」。

### 6.1 先分模块定位（诊断）

流水线串联，**前级错误会传导到后级**。依次检查：① 版面是否漏框/错分类 → ② 文本检测/识别是否漏字/错字 → ③ 表格/公式/印章各自是否正确 → ④ 阅读顺序/Markdown 还原是否正确。可单独跑对应子产线比对。

### 6.2 四类提升手段（由易到难）

**① 换更大/更专的模型（最快）**：同模块有精度梯度。例：版面 PP-DocLayout-S(70.9)→M(75.2)→L(90.4)→plus-L(83.2,20类)；识别 mobile(81.29)→server(86.38)。代价是耗时与体积上升（见 5.1 表与各模块 [module_usage](PaddleOCR/docs/version3.x/module_usage/module_overview.md)）。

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

## 七、企业级部署（工业级使用）

### 7.1 服务化部署（Serving / Docker / vLLM / Triton）

- **VLM 高并发三容器**（推荐生产方案）：`客户端 → FastAPI 网关 → Triton → vLLM`，见 [hps/README](PaddleOCR/deploy/paddleocr_vl_docker/hps/README.md)、[compose.yaml](PaddleOCR/deploy/paddleocr_vl_docker/hps/compose.yaml)、[pipeline_config_vllm.yaml](PaddleOCR/deploy/paddleocr_vl_docker/pipeline_config_vllm.yaml)。支持 9 种加速卡（[accelerators/](PaddleOCR/deploy/paddleocr_vl_docker/accelerators/)）。
- **服务化部署总览**：[serving 文档](PaddleOCR/docs/version3.x/inference_deployment/serving/serving.md)；官方托管 API 的多语言接入见 [paddleocr_official_api](PaddleOCR/docs/version3.x/inference_deployment/serving/paddleocr_official_api/overview.md)。
- **经典 C++ 部署**：[cpp 本地部署](PaddleOCR/docs/version3.x/inference_deployment/local_inference/cpp/cpp_local_deployment.md)、[deploy/cpp_infer](PaddleOCR/deploy/cpp_infer/)。
- 并发调优参数（`HPS_MAX_CONCURRENT_INFERENCE_REQUESTS`、Triton `max_batch_size`、`instance_group`）见 [hps/README:107-209](PaddleOCR/deploy/paddleocr_vl_docker/hps/README.md#L107-L209)。

### 7.2 高性能推理（FP16 / TensorRT / OpenVINO / 多进程）

- 引擎切换：`paddle_static`/`paddle_dynamic`/`transformers`/`onnxruntime`，见 [inference_engine 文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/inference_engine.md)。
- 加速组合：FP16、TensorRT、OpenVINO、MKLDNN（`precision=fp16`、`use_tensorrt`、`enable_mkldnn`），见 [high_performance_inference](PaddleOCR/docs/version3.x/inference_deployment/local_inference/high_performance_inference.md)。
- 并行：多 GPU 多进程见 [parallel_inference](PaddleOCR/docs/version3.x/inference_deployment/local_inference/parallel_inference.md)。
- 跨平台：Android/iOS 走 ONNX Runtime（[android](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/android_deployment.md)、[ios](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/ios_deployment.md)、[浏览器](PaddleOCR/docs/version3.x/inference_deployment/cross_platform/browser.md)、[paddleocr-js](PaddleOCR/paddleocr-js/README.md)）。

### 7.3 多语言 SDK

- **官方托管 API SDK**：[Python 客户端](PaddleOCR/paddleocr/_api_client/) · [Go](PaddleOCR/api_sdk/go/README.md) · [TypeScript](PaddleOCR/api_sdk/typescript/README.md)，submit→poll→fetch 模式见 [client.py](PaddleOCR/paddleocr/_api_client/client.py)。
- **C++**：[cpp 部署文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/cpp/cpp_local_deployment.md)。

### 7.4 Agent 集成（MCP / LangChain / Skills）

- **MCP 服务器**：暴露 `ocr`/`pp_structurev3`/`paddleocr_vl` 三个工具，推理来源 local/aistudio/qianfan/self_hosted（[providers.py:21-25](PaddleOCR/mcp_server/paddleocr_mcp/providers.py#L21-L25)）。用法：[mcp_server/README](PaddleOCR/mcp_server/README.md)、[集成文档](PaddleOCR/docs/version3.x/integrations/mcp_server.md)。
- **LangChain 加载器**：[PaddleOCRVLLoader](PaddleOCR/langchain-paddleocr/README.md)。
- **Agent Skills**：`paddleocr api` CLI 指令集（[skills/README](PaddleOCR/skills/README.md)、[集成文档](PaddleOCR/docs/version3.x/integrations/skills.md)）。

### 7.5 生产最佳实践

- **版本锁定**：3.0→3.7 一年发 8 个 minor、默认模型多次变更（mobile→server→medium），生产把 `paddleocr`/`paddlex`/模型权重三者一起锁定，升级按 minor 回归。
- **离线部署**：模型默认联网自动下载，离线要预拉模型/镜像（见 [安装文档](PaddleOCR/docs/version3.x/installation.md)）。
- **密钥安全**：`--qianfan_api_key` 等 CLI 明文传参不安全（[pp_chatocrv4_doc.py:671-672](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L671-L672) 有 FIXME），生产一律走环境变量。
- **性能监控**：产线级 benchmark 逐算子溯源（[benchmark 文档](PaddleOCR/docs/version3.x/inference_deployment/others/benchmark.md)）。
- **依赖分层**：核心 OCR 与文档解析可选依赖分离，按需装 `paddleocr[doc]` 等分组（[安装文档](PaddleOCR/docs/version3.x/installation.md)）。
- **引擎能力差异**：`transformers`/`onnxruntime` 下部分公式/表格模型不可用，需按引擎关模块或换模型（[inference_engine 文档](PaddleOCR/docs/version3.x/inference_deployment/local_inference/inference_engine.md)）。

### 7.6 模型压缩（量化 / 剪枝 / 自动压缩）

- [量化 quant](PaddleOCR/deploy/slim/quantization/README.md) · [剪枝 prune](PaddleOCR/deploy/slim/prune/README.md) · [自动压缩 auto_compression](PaddleOCR/deploy/slim/auto_compression/README.md)。导出量化/剪枝模型后体积与耗时下降、精度轻微损失。

---

## 八、多模态解析

三条路径，按「要什么」选择：

| 路径 | 实现 | 适合 |
|---|---|---|
| 端到端 VLM | [PaddleOCRVL](PaddleOCR/paddleocr/_pipelines/paddleocr_vl.py#L37) / [DocVLM](PaddleOCR/paddleocr/_models/doc_vlm.py#L22)（默认 PP-DocBee2-3B） | 整页图像→Markdown/JSON，融合图像+文本+版面 |
| 流水线+LLM/MLLM | [PPChatOCRv4Doc](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L23) | OCR 结构化→向量检索→MLLM→LLM 抽取 |
| 专用多模态子任务 | [ChartParsing](PaddleOCR/paddleocr/_models/chart_parsing.py#L22)（PP-Chart2Table）、[DocUnderstanding](PaddleOCR/paddleocr/_pipelines/doc_understanding.py#L26) | 图表→表格、`{image,query}` 问答 |

- PPChatOCRv4 数据流：`visual_predict（版面+OCR+表格+印章）→ build_vector（向量化）→ mllm_pred（PP-DocBee，可选）→ chat（LLM 抽取）`，见 [pp_chatocrv4_doc.py:84-279](PaddleOCR/paddleocr/_pipelines/pp_chatocrv4_doc.py#L84-L279)。
- demo/用法：[doc_vlm 模块](PaddleOCR/docs/version3.x/module_usage/doc_vlm.md)、[chart_parsing 模块](PaddleOCR/docs/version3.x/module_usage/chart_parsing.md)、[doc_understanding 教程](PaddleOCR/docs/version3.x/pipeline_usage/doc_understanding.md)。

---

## 九、产品演进时间线（2020–2026）

> 口径：日期取官方更新日志发布日（[README.md:63-133](PaddleOCR/README.md#L63-L133) 3.3–3.7/HPD、[docs/update/update.md](PaddleOCR/docs/update/update.md) 2020.05–3.2）。截至快照 commit `dab3fe3`。

### 9.1 三个阶段

| 阶段 | 时间 | 主线 |
|---|---|---|
| 工具期 | 2020–2022 | PP-OCR + PP-Structure V1/V2：检测/识别产业级，PDF→Word |
| 结构化期 | 2023–2024 | PP-OCRv4 + PP-ChatOCR + PaddleX 低代码：从版面走向 KIE |
| 文档 AI 期 | 2025–2026 | 3.x 重构 + PP-StructureV3 + PaddleOCR-VL：双轨 + Agent 生态 |

结构性转折只有两个：**2025.05 3.0**（推理层迁到 PaddleX 产线）和 **2025.10 3.3**（PaddleOCR-VL 加入，端到端变主推）。

### 9.2 关键节点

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

### 9.3 从时间线读出的 4 个选型判断

1. **3.x 小步快跑，生产必须锁版本**：3.0→3.7 约 13 个月发 8 个 minor，默认模型多次变（mobile→server→medium）。生产锁定 `paddleocr`+`paddlex`+模型权重，按 minor 回归。
2. **流水线与 VLM 节奏不同步**：PP-Structure V1→V3 近 4 年；PaddleOCR-VL 0.9B→1.6 仅 7 个月。且 3.7.x 的 `PPStructureV3` 仍只支持到 PP-OCRv5（[pp_structurev3.py:28](PaddleOCR/paddleocr/_pipelines/pp_structurev3.py#L28)），`PaddleOCR` 默认已是 v6——对比先对齐 `ocr_version`。
3. **旧代际有明确退役节奏**：`ppstructure/`（V2）已标注弃用将删除；新项目从 [paddleocr/](PaddleOCR/paddleocr/) 起步，别从 V2 脚本抄。KIE 同理：旧 `ppstructure/kie` 已停维护。
4. **Agent/生态接口近一年才补齐**：MCP 2025.06、PaddleOCR.js 2026.04、Skills/API SDK 在 3.7.x。核心解析走本地 `paddleocr` API，MCP/官方 API 作编排层，保留降级到本地推理的开关。

---

## 十、附：源码速查索引

> 全部为可点击链接（相对本仓库根目录）。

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
