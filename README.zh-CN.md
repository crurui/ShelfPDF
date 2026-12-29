<div align="center">

# ShelfPDF

**离线多语种与古籍 OCR 工作台 + 常用 PDF 工具箱 —— 四大专注流程，而非 20 个零散页面。**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-下载%20Windows%20官方版-0078D4?style=flat-square&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/引擎-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#为什么选择-shelfpdf)
[![Hugging Face Models](https://img.shields.io/badge/Hugging%20Face-4%20款开源古籍%20ONNX%20模型-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-哥特体浏览器在线试测-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/海外主站-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)
[![CN Mirror](https://img.shields.io/badge/中国大陆直连-cn.shelfpdf.com-16744C?style=flat-square)](https://cn.shelfpdf.com)

[English](README.md) · **简体中文** · [Deutsch](README.de.md)

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF 桌面端离线识别 18 世纪德语哥特体扫描古籍实机截图" width="920" />
</p>

<p align="center">
  <em>18 世纪德语哥特体扫描古籍纯 CPU 离线识别实景 —— 除 50+ 现代语言外，ShelfPDF 同时内置约 6 MB 的 <strong>德语哥特体（Fraktur）</strong>、<strong>古希腊语多调体</strong>、<strong>16–19 世纪旧罗马体（Antiqua）</strong> 与 <strong>希伯来语 + 元音点（Niqqud）</strong> 四大专属离线引擎。</em><br/>
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>微软商店安装 Windows 版（国内高速直连）</strong></a> ·
  <a href="https://cn.shelfpdf.com"><strong>网页版（中国大陆直连镜像）</strong></a> ·
  <a href="https://shelfpdf.com"><strong>国际主站 shelfpdf.com</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows 便携版</strong></a>
</p>

---

## 为什么选择 ShelfPDF？

- **基于 PaddleOCR + ONNX Runtime（C++ 纯 CPU 引擎）**：开箱覆盖中英日韩俄等 50+ 现代语言，支持多语种混排与噪点扫描件，普通电脑无显卡亦可高速运行。
- **4 款专属历史古籍与学术 OCR 引擎（每款仅 ~6 MB FP16，Apache-2.0 开源权重）**：
  - **[德语哥特体（Fraktur）](https://shelfpdf.com/fraktur-ocr/)**：`5.95 MB` FP16 + 专属 `2.35 MB` 多尺度哥特体切行检测器（`fraktur_det_r2`），内置一键外交体 `ſ` ↔ 现代 `s` 切换开关；
  - **[古希腊语多调体（Polytonic Greek）](https://shelfpdf.com/ancient-greek-ocr/)**：`5.99 MB` FP16，完整保留呼吸符、重音符（`ἀ, ἁ, ᾄ`）并支持英/拉/古希腊语混排；
  - **[16–19 世纪旧罗马体（Antiqua）](https://shelfpdf.com/antiqua-ocr/)**：`5.96 MB` FP16，英/法/近代早期拉丁三语合一，原生消除长 `ſ` 误认 `f` 问题；
  - **[希伯来语 + 元音点（Hebrew + Niqqud）](https://shelfpdf.com/hebrew-ocr/)**：`5.95 MB` FP16，原生 RTL/BiDi 混排，兼顾带元音点经籍与现代扫描公文，内置一键 `אֶ → א` 去元音点开关。
- **双层可搜索 PDF、流式 Word（`.docx`）与原稿对照校改**：可将扫描件导出为保留原稿外观的**双层可搜索 PDF**（支持阅读器 / Zotero 全文搜索、选取与复制）、**流式可编辑 Word（`.docx`）**（按真实阅读顺序自动合段、去连字符、适配多栏/竖排/标题与 RTL，主打干净顺手的连续编辑，而非文本框死锁坐标的严格版式复刻）或 UTF-8 `.txt`；点击识别结果即可反向定位原文，支持识别框/显影叠加、行内改字、查找替换、框选识别区域与单页换引擎重跑。
- **专为几百页扫描大书打造**：流畅打开 600+ 页扫描 PDF，自由选择页码范围，边识别边流式预览、随时取消。
- **零注册、无水印、离线优先**：网页版（[shelfpdf.com](https://shelfpdf.com)）永久免费，Windows 桌面版支持完全离线运行。

---

## 四大核心工作流

| 工作流 | 核心功能 |
|---|---|
| **01 · 多语种与古籍 OCR 工作台** | 扫描 PDF 与图片识别（50+ 语种 + 4 大古籍引擎），左右原页双向对照校改（识别框/显影、行内编辑、查找替换），导出**双层可搜索 PDF**、**流式 Word（`.docx`）**或 `.txt`。 |
| **02 · 页面处理** | 缩略图快速浏览、左/右旋转、可视化裁切页边、按页拆分、PDF 批量转图片。 |
| **03 · 批量 PDF** | 拖拽多个 PDF 文件，纯本地一次性完成合并、压缩（低 / 中 / 高）、加密或解密。 |
| **04 · 图片转 PDF** | 本地批量将 JPG / PNG / BMP 扫描图合成整洁的 PDF 文件。 |

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/02-home-four-workflows.png" alt="ShelfPDF 首页四大流程" /><br/><sub><b>首页：</b>四大专注流程，支持 8 种界面语言，无弹窗干扰。</sub></td>
    <td width="50%"><img src="assets/screenshots/03-page-processing.png" alt="ShelfPDF 页面处理" /><br/><sub><b>页面处理：</b>659 页扫描书流畅加载缩略图、拆分与导出图片。</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/04-page-crop-rotate.png" alt="ShelfPDF 可视化裁边旋转" /><br/><sub><b>页面编辑：</b>可视化框选裁边与旋转，先去黑边再识别更准确。</sub></td>
    <td width="50%"><img src="assets/screenshots/05-batch-pdf.png" alt="ShelfPDF 批量 PDF 处理" /><br/><sub><b>批量 PDF：</b>纯本地多文件合并、压缩、加密与解密。</sub></td>
  </tr>
</table>

---

## 开源古籍 OCR 模型与公开基准评测

全部 4 款约 6 MB FP16 轻量 ONNX 识别模型（含专属 `2.35 MB` 哥特体切行检测器 `fraktur_det_r2.onnx` 与词表）已按 **Apache-2.0** 协议统一开源在同一个 Hugging Face 仓库中：

- **4 款古籍模型统一仓库**：[`cruziii/ppocr-historical-ocr-onnx`](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
- **哥特体独立仓 & 浏览器 WASM 在线试测**：[`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx) · [`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

| 专属引擎 | 体积 (FP16) | 核心特性 | 公开基准实测成绩 |
|---|---:|---|---|
| **[德语哥特体 Fraktur](https://shelfpdf.com/fraktur-ocr/)** | 5.95 MB (+2.35 MB 检测) | 保留外交体 `ſ`/`aͤ` + 一键 `ſ → s` | BnL `lines_fraktur`（3,507 行）零样本 **3.87%** 归一 / **6.91%** 原始 CER（ICDAR 2026） |
| **[16–19 世纪 Antiqua](https://shelfpdf.com/antiqua-ocr/)** | 5.96 MB | 英/法/近代拉丁三语合一，原生 `ſ → s` | BnL `lines_antiqua`（4,821 行）**1.68%** 原始 CER（超 ICDAR 2026 Table 4 全部基线） |
| **[古希腊语多调体](https://shelfpdf.com/ancient-greek-ocr/)** | 5.99 MB | 完整呼吸符/重音（`ἀ, ἁ, ᾄ`）+ 希拉混排 | `seal04_test` 多调体 **1.11%** CER（`seal04_dev` **0.67%**，希拉混排 **1.20%**） |
| **[希伯来语 + 元音点](https://shelfpdf.com/hebrew-ocr/)** | 5.95 MB | 元音点 Niqqud + 现代 RTL/BiDi + 一键 `אֶ → א` | 零样本 65 页整页 `HeOCR/p-mod-open-v0` **18.57%** CER（**全场第 1**，超全部 10 款引擎） |

<p align="center">
  <img src="assets/bnl-fraktur-benchmark.svg" alt="BnL 历史德语哥特体旧报评测对比（ICDAR 2026）" width="920" />
</p>

<p align="center">
  <img src="assets/bnl-antiqua-benchmark.svg" alt="BnL 16–19 世纪旧罗马体评测对比（ICDAR 2026）" width="920" />
</p>

<p align="center">
  <img src="assets/greek-polytonic-benchmark.svg" alt="古希腊语多调体 seal04_test 评测对比" width="920" />
</p>

<p align="center">
  <img src="assets/hebrew-benchmark.svg" alt="希伯来语 HeOCR p-mod-open-v0 全页端到端盲测对比" width="920" />
</p>

---

## 下载与使用

### Windows 10 / 11（64 位）
- **Microsoft Store（推荐，微软官方签名、国内直连高速下载）**：[前往微软商店安装 ShelfPDF](https://apps.microsoft.com/detail/9P26WT27V4T3)
- **安装包 & 绿色便携版**：前往 [GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest) 下载 `Setup-x64.exe` 安装程序或免安装便携压缩包，无需 Python 环境。
- 在 OCR 工作台下拉菜单选择**德语哥特体 / 古希腊语 / 旧罗马体 / 希伯来语 / 韩语 / 俄语**，即可按需一键下载约 6–13 MB 离线模型包。

### 网页版（免费、免安装）
- **中国大陆直连镜像（推荐）**：**[cn.shelfpdf.com](https://cn.shelfpdf.com)** —— 面向中国大陆网络环境提供的直连访问镜像；如需更稳定的大文件与离线体验，推荐通过上方 **Microsoft Store** 直接安装 Windows 桌面版。
- **国际主站**：**[shelfpdf.com](https://shelfpdf.com)** —— 全球边缘加速，覆盖全 8 款 OCR 引擎与 100% 浏览器本地 PDF 工具。

---

## 开源致谢

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)**（Apache-2.0）—— 底层识别架构与预训练权重
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)**（Apache-2.0）—— ONNX Runtime C++ 推理管线启发
- **公开评测与历史语料**：[GT4HistOCR](https://zenodo.org/records/1344132)（CC-BY 4.0）、[BnL Historical Newspapers](https://huggingface.co/datasets/MarcoPerson/bnl-historical-newspaper-ocr)（ICDAR 2026，`arXiv:2604.00725`）、[fffoivos/greek-ocr-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-lines)、[HeOCR](https://huggingface.co/HeOCR)（CC0）
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**、**[OpenCV](https://opencv.org/)** 与 **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## 反馈与联系

- **问题反馈与功能建议**：[GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **官方客服邮箱**：support@shelfpdf.com
- **隐私政策**：[shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **服务条款**：[shelfpdf.com/terms/](https://shelfpdf.com/terms/)
