<div align="center">

# ShelfPDF

**Offline Multilingual & Historical OCR Workbench + Everyday PDF Toolkit — Four Focused Workflows, Not 20 Scattered Pages.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Download%20Windows%20App-0078D4?style=flat-square&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#why-shelfpdf)
[![Hugging Face Models](https://img.shields.io/badge/Hugging%20Face-4%20Historical%20ONNX%20Models-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-Try%20Fraktur%20Online-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/Web-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)

**English** · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md)

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF OCR Workbench recognizing an 18th-century German Fraktur book scan offline" width="920" />
</p>

<p align="center">
  <em>18th-century German Fraktur scan recognized 100% offline on CPU — ShelfPDF also ships dedicated ~6 MB offline engines for <strong>Ancient Greek (Polytonic)</strong>, <strong>16th–19th c. Antiqua (EN/FR/Latin)</strong>, and <strong>Hebrew + Niqqud</strong> alongside 50+ modern languages.</em><br/>
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>Install from Microsoft Store</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows x64 Portable Zip</strong></a> ·
  <a href="https://shelfpdf.com"><strong>Try Free Online at shelfpdf.com</strong></a> ·
  <a href="https://media.shelfpdf.com/promo.mp4"><strong>1-Min Demo (MP4)</strong></a>
</p>

---

## Why ShelfPDF?

- **Built on PaddleOCR & ONNX Runtime (C++ CPU engine)**: Handles noisy scans, 50+ modern languages (CJK, Latin, Cyrillic, Korean, Russian), and mixed-language pages smoothly on ordinary CPUs.
- **4 Dedicated Historical & Academic OCR Engines (~6 MB FP16 each, Apache-2.0 open weights)**:
  - **[German Fraktur / Blackletter](https://shelfpdf.com/fraktur-ocr/)**: `5.95 MB` FP16 + dedicated `2.35 MB` multi-scale Fraktur line detector (`fraktur_det_r2`), plus 1-click diplomatic `ſ` ↔ modern `s` toggle.
  - **[Ancient Greek Polytonic](https://shelfpdf.com/ancient-greek-ocr/)**: `5.99 MB` FP16 with full breathing marks, accents (`ἀ, ἁ, ᾄ`), and Greek–Latin academic code-switching.
  - **[16th–19th c. Antiqua (EN / FR / Latin)](https://shelfpdf.com/antiqua-ocr/)**: `5.96 MB` FP16 resolving long `ſ → s` natively for Early Modern books and newspapers.
  - **[Hebrew + Niqqud (RTL & BiDi)](https://shelfpdf.com/hebrew-ocr/)**: `5.95 MB` FP16 handling both vocalized Niqqud scripture and modern unvocalized documents/digits, with 1-click `אֶ → א` strip-Niqqud switch.
- **Searchable PDF, reflowable Word (`.docx`) & side-by-side proofing**: Export scans as **dual-layer searchable PDFs** (original scan look preserved for `Ctrl+F`, copy/paste, and Zotero), **reflowable Word (`.docx`)** (clean reading-order paragraphs with automatic de-hyphenation, multi-column/vertical flow, headings, and RTL—built for comfortable editing rather than fixed-box layout facsimile), or UTF-8 `.txt`. Click any line to jump to its source box on the scan, inspect with boxes or text overlay, edit inline, run Find & Replace, select a crop area, or re-run specific pages with another engine.
- **Built for real multi-hundred-page books**: Open 600+ page scanned PDFs smoothly, pick any page range, watch text stream in side-by-side, and cancel anytime.
- **Zero signup, no watermarks, offline-ready**: Free forever on [shelfpdf.com](https://shelfpdf.com) and offline-capable on Windows (Microsoft Store & Portable Zip).

---

## Four Focused Workflows

| Workflow | What You Can Do |
|---|---|
| **01 · Multilingual & Historical OCR** | Extract text from scanned PDFs and images (50+ modern languages + Fraktur, Ancient Greek, Antiqua, Hebrew + Niqqud), side-by-side proofing (boxes, overlay, inline edit, find & replace), and export **searchable PDF**, **reflowable Word (`.docx`)**, or `.txt`. |
| **02 · Page Processing** | Visually inspect thumbnails, rotate left/right, crop scan margins across pages, split page ranges, and export PDF pages to images. |
| **03 · Batch PDF** | Drag-and-drop multiple PDFs to merge, compress (Low / Medium / High), encrypt, or decrypt locally in one pass. |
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

## Open-Weight Historical OCR Models & Published Benchmarks

All 4 specialized ~6 MB FP16 ONNX recognition models (plus the dedicated `2.35 MB` `fraktur_det_r2.onnx` line detector and dictionaries) are open-sourced under **Apache-2.0** in a single Hugging Face repository:

- **All 4 Historical Models (Unified Repo)**: [`cruziii/ppocr-historical-ocr-onnx`](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
- **Standalone Fraktur Repo & Browser WASM Demo**: [`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx) · [`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

| Dedicated Engine | Size (FP16) | Key Capability | Published Benchmark Result |
|---|---:|---|---|
| **[German Fraktur](https://shelfpdf.com/fraktur-ocr/)** | 5.95 MB (+2.35 MB det) | Diplomatic `ſ`, `aͤ/oͤ/uͤ` + 1-click `ſ → s` | **3.87%** norm / **6.91%** raw CER zero-shot on BnL `lines_fraktur` (3,507 lines, ICDAR 2026) |
| **[16–19c Antiqua](https://shelfpdf.com/antiqua-ocr/)** | 5.96 MB | EN / FR / Early Modern Latin, native `ſ → s` | **1.68%** raw CER on BnL `lines_antiqua` (4,821 lines, #1 vs ICDAR 2026 Table 4 baselines) |
| **[Ancient Greek](https://shelfpdf.com/ancient-greek-ocr/)** | 5.99 MB | Full polytonic diacritics (`ἀ, ἁ, ᾄ`) + Greek–Latin CS | **1.11%** NFC CER on `seal04_test` polytonic (`0.67%` `seal04_dev`, `1.20%` Greek–Latin CS) |
| **[Hebrew + Niqqud](https://shelfpdf.com/hebrew-ocr/)** | 5.95 MB | Vocalized Niqqud + modern RTL/BiDi + 1-click `אֶ → א` | **18.57%** full-page zero-shot CER (**#1 overall** vs 10 engines) on 65-page `HeOCR/p-mod-open-v0` |

<p align="center">
  <img src="assets/bnl-fraktur-benchmark.svg" alt="BnL Historical Fraktur OCR Benchmark (ICDAR 2026)" width="920" />
</p>

<p align="center">
  <img src="assets/bnl-antiqua-benchmark.svg" alt="BnL Historical Antiqua OCR Benchmark (ICDAR 2026)" width="920" />
</p>

<p align="center">
  <img src="assets/greek-polytonic-benchmark.svg" alt="Ancient Greek Polytonic OCR Benchmark (seal04_test)" width="920" />
</p>

<p align="center">
  <img src="assets/hebrew-benchmark.svg" alt="Hebrew Full-Page End-to-End OCR Benchmark (HeOCR p-mod-open-v0)" width="920" />
</p>

---

## Download & Usage

### Windows 10 / 11 (x64)
- **Microsoft Store (Recommended, signed & auto-updated)**: [Install ShelfPDF from Microsoft Store](https://apps.microsoft.com/detail/9P26WT27V4T3)
- **Installer & Portable Zip**: Download `Setup-x64.exe` or the portable `.zip` from [GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest) (no Python required).
- Select **Fraktur**, **Ancient Greek**, **Antiqua (16–19c)**, **Hebrew + Niqqud**, **Korean**, or **Russian** inside the OCR Workbench to download its compact signed offline pack (~6–13 MB) on demand.

### Web App
- **[shelfpdf.com](https://shelfpdf.com)** — free online OCR (all 8 engines) and 100% browser-local PDF page/batch tools.

---

## Open-Source Acknowledgements

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** (Apache-2.0) — OCR architecture & pretrained weights
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)** (Apache-2.0) — ONNX Runtime C++ OCR pipeline inspiration
- **Historical & Multilingual Benchmarks / Corpora**: [GT4HistOCR](https://zenodo.org/records/1344132) (CC-BY 4.0), [BnL Historical Newspapers](https://huggingface.co/datasets/MarcoPerson/bnl-historical-newspaper-ocr) (ICDAR 2026, `arXiv:2604.00725`), [fffoivos/greek-ocr-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-lines), and [HeOCR](https://huggingface.co/HeOCR) (CC0)
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**, **[OpenCV](https://opencv.org/)**, and **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## Support & Feedback

- **Bug reports & feature requests**: [GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **Email**: support@shelfpdf.com
- **Privacy Policy**: [shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **Terms**: [shelfpdf.com/terms/](https://shelfpdf.com/terms/)
