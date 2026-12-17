<div align="center">

# ShelfPDF

**离线多语种 OCR 工作台与常用 PDF 工具箱 —— 四大专注流程，而非 20 个零散页面。**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-ShelfPDF-0078D4?style=flat-square&logo=windows&logoColor=fff)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Platform](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0E4DA4?style=flat-square)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/引擎-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#为什么选择-shelfpdf)
[![Hugging Face Model](https://img.shields.io/badge/Hugging%20Face-哥特体%20ONNX%20(5.95%20MB)-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-哥特体在线试测-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/官网-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)

[English](README.md) · **简体中文** · [Deutsch](README.de.md)

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF 桌面端离线识别 18 世纪德语哥特体扫描古籍实机截图" width="920" />
</p>

<p align="center">
  <em>18 世纪德语哥特体扫描古籍 100% 纯 CPU 离线识别 —— 左页预览对照，右侧实时流式出字并导出 <code>.txt</code>。</em><br/>
  <a href="https://media.shelfpdf.com/promo.mp4"><strong>观看 1 分钟演示视频 (MP4)</strong></a> ·
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>微软商店免费安装</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows x64 便携版</strong></a> ·
  <a href="https://shelfpdf.com"><strong>访问网页版 shelfpdf.com</strong></a>
</p>

---

## 为什么选择 ShelfPDF？

- **基于 PaddleOCR + ONNX Runtime（C++ 纯 CPU 引擎）**：内置量化多语种识别模型，从容应对噪点扫描件、中日韩/西里尔/拉丁复杂文字及**多语种混排页面，无需反复手动切换引擎**。
- **专属德语哥特体（Fraktur）开源轻量模型（约 6 MB ONNX）**：开箱自带高性能中英日拉丁识别，软件内一键按需下载轻量离线语言包，扩展支持**德语哥特体**、**韩语**与**俄语**。
- **专为几百页扫描书与古籍打造**：轻松打开 600+ 页扫描 PDF，自由指定页码范围，边识别边预览、随时取消，一键导出干净的 `.txt` 文本。
- **零注册、无水印、本地离线**：桌面端 OCR 与本地 PDF 工具全程在你的设备上运行，覆盖 Windows 桌面端、网页版（`shelfpdf.com`）与移动端（Android）。
- **四大专注工作流**：告别二十个零散微工具页面，把高频 OCR 与 PDF 处理收敛在四个直觉流程中。

---

## 四大核心工作流

| 工作流 | 核心功能 |
|---|---|
| **01 · 多语种 OCR 工作台** | 扫描 PDF 与图片文字提取（50+ 语种 + 德语哥特体），原页与文本左右对照、自定义页码范围、随时中断、导出 `.txt`。 |
| **02 · 页面处理** | 缩略图快速浏览、左/右旋转、可视化裁切页边、按页拆分、PDF 批量转图片。 |
| **03 · 批量 PDF** | 拖拽多个 PDF 文件，一次性完成合并、压缩（低 / 中 / 高）、加密或解密。 |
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

## 开源德语哥特体（Fraktur）ONNX 模型

基于 PaddleOCR 架构专项微调的 **德语哥特体 ONNX 识别模型**（FP16 `5.95 MB` / FP32 `11.80 MB`，Apache-2.0）已开源至 Hugging Face，原生保真外交体历史字形（长 `ſ`、`aͤ`/`oͤ`/`uͤ`、`⸗`、`ꝛ`），纯 CPU 即可高速运行：

- **开源模型权重与说明**：[`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
- **浏览器在线试测（WebAssembly）**：[`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

---

## 下载与使用

### Windows 10 / 11（64 位）
1. **微软商店（推荐）**：前往 **[Microsoft Store](https://apps.microsoft.com/detail/9P26WT27V4T3)** 一键安装并自动接收更新。
2. **绿色便携版**：也可在 **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)** 下载便携版压缩包，解压后双击 `ShelfPDF.exe` 即可运行（无需管理员权限，无需配置 Python 环境）。
3. 如需识别**德语哥特体**、**韩语**或**俄语**，在 OCR 工作台左上角切换语种即可一键下载轻量离线引擎包。

### 网页版与移动端
- **网页版（免安装）**：**[shelfpdf.com](https://shelfpdf.com)** —— 在线 OCR 与 100% 浏览器本地运行的 PDF 工具。
- **Android 移动端**：请关注 **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)**。

---

## 开源致谢

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)**（Apache-2.0）—— 底层识别架构与预训练权重
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)**（Apache-2.0）—— ONNX Runtime C++ 推理管线启发
- **[GT4HistOCR](https://zenodo.org/records/1344132)**（Springmann 等，2018，CC-BY 4.0）—— 德语哥特体历史训练语料
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**、**[OpenCV](https://opencv.org/)** 与 **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## 反馈与联系

- **问题反馈与功能建议**：[GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **官方客服邮箱**：support@shelfpdf.com
- **隐私政策**：[shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **服务条款**：[shelfpdf.com/terms/](https://shelfpdf.com/terms/)
