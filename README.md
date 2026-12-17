<div align="center">

# ShelfPDF

**Offline Multilingual OCR Workbench & Everyday PDF Toolkit — in Four Focused Workflows, Not 20 Scattered Pages.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-ShelfPDF-0078D4?style=flat-square&logo=windows&logoColor=fff)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0E4DA4?style=flat-square)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#why-shelfpdf)
[![Hugging Face Model](https://img.shields.io/badge/Hugging%20Face-Fraktur%20ONNX%20(5.95%20MB)-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-Try%20Fraktur%20Online-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/Web-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)

**English** · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md)

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF OCR Workbench recognizing an 18th-century German Fraktur book scan offline" width="920" />
</p>

<p align="center">
  <em>18th-century German Fraktur scan recognized 100% offline on CPU — side-by-side preview &amp; <code>.txt</code> export.</em><br/>
  <a href="https://media.shelfpdf.com/promo.mp4"><strong>Watch 1-Minute Product Demo (MP4)</strong></a> ·
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>Get on Microsoft Store</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows x64 Portable Zip</strong></a> ·
  <a href="https://shelfpdf.com"><strong>Try Online at shelfpdf.com</strong></a>
</p>

---

## Why ShelfPDF?

- **Built on PaddleOCR & ONNX Runtime (C++ CPU engine)**: Powered by quantized PP-OCR recognition models that handle noisy scans, complex scripts (Chinese, Japanese, Korean, Cyrillic, Latin), and mixed-language pages without manual engine switching.
- **Dedicated historical German Fraktur engine (open-weight ~6 MB ONNX)**: In addition to built-in CJK + Latin OCR, download compact offline packs on demand for **German Fraktur / Blackletter**, **Korean**, and **Russian**.
- **Built for real multi-hundred-page books & scans**: Open a 600-page scanned PDF smoothly, select any page range, watch text stream in side-by-side, cancel anytime, and export clean `.txt`.
- **Zero signup, no watermarks, offline-ready**: Desktop OCR and local PDF tools run completely on your machine — available on Windows desktop, web (`shelfpdf.com`), and mobile (Android).
- **Four focused workflows instead of ~20 fragmented pages**: OCR Workbench, Page Processing, Batch PDF, and Images to PDF.

---

## Four Focused Workflows

| Workflow | What You Can Do |
|---|---|
| **01 · Multilingual OCR Workbench** | Extract text from scanned PDFs and images (50+ languages + Fraktur), side-by-side scan preview, page range selection, live streaming results, `.txt` export. |
| **02 · Page Processing** | Visually inspect thumbnails, rotate left/right, crop margins across pages, split page ranges, and export PDF pages to images. |
| **03 · Batch PDF** | Drag-and-drop multiple PDFs to merge, compress (Low / Medium / High), encrypt, or decrypt in one pass. |
| **04 · Images to PDF** | Combine JPG, PNG, and BMP scans into a clean PDF document locally. |

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/02-home-four-workflows.png" alt="ShelfPDF Home — Four Workflows" /><br/><sub><b>Home:</b> Four clean workflows, 8 UI languages, zero clutter.</sub></td>
    <td width="50%"><img src="assets/screenshots/03-page-processing.png" alt="ShelfPDF Page Processing" /><br/><sub><b>Page Processing:</b> Thumbnail grid, split, PDF-to-images on 659-page books.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/04-page-crop-rotate.png" alt="ShelfPDF Visual Crop and Rotate" /><br/><sub><b>Page Editing:</b> Visual margin cropping &amp; rotation before OCR or export.</sub></td>
    <td width="50%"><img src="assets/screenshots/05-batch-pdf.png" alt="ShelfPDF Batch PDF Merge Compress Decrypt" /><br/><sub><b>Batch PDF:</b> Merge, compress, and encrypt/decrypt multiple PDFs offline.</sub></td>
  </tr>
</table>

---

## Open-Weight German Fraktur ONNX Model

Our fine-tuned **PaddleOCR-based German Fraktur / Blackletter** recognition model (`5.95 MB` FP16 / `11.80 MB` FP32, Apache-2.0) is open-sourced on Hugging Face — preserves diplomatic historical characters (`ſ`, `aͤ`, `oͤ`, `uͤ`, `⸗`, `ꝛ`) natively and runs on pure CPU:

- **Model Weights & Details**: [`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
- **Live Browser Demo (WebAssembly)**: [`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

---

## Download & Usage

### Windows 10 / 11 (x64)
1. **Microsoft Store (Recommended)**: Install directly from **[Microsoft Store](https://apps.microsoft.com/detail/9P26WT27V4T3)** with automatic updates.
2. **Portable Zip**: Or download the portable archive from **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)**, extract to any folder, and run `ShelfPDF.exe` (no Python setup or admin rights required).
3. Need **German Fraktur**, **Korean**, or **Russian**? Select the language inside the OCR Workbench to download the compact offline pack in one click.

### Web App & Mobile
- **Web (No Install)**: **[shelfpdf.com](https://shelfpdf.com)** — online OCR and 100% browser-local PDF page/batch tools.
- **Android**: See **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)**.

---

## Open-Source Acknowledgements

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** (Apache-2.0) — OCR architecture & pretrained weights
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)** (Apache-2.0) — ONNX Runtime C++ OCR pipeline inspiration
- **[GT4HistOCR](https://zenodo.org/records/1344132)** (Springmann et al., 2018, CC-BY 4.0) — historical German Fraktur training corpus
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**, **[OpenCV](https://opencv.org/)**, and **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## Support & Feedback

- **Bug reports & feature requests**: [GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **Email**: support@shelfpdf.com
- **Privacy Policy**: [shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **Terms**: [shelfpdf.com/terms/](https://shelfpdf.com/terms/)
