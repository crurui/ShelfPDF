<div align="center">

# ShelfPDF

**Offline-OCR für Fraktur & über 50 Sprachen + tägliche PDF-Werkzeuge — in vier klaren Workflows statt 20 verstreuten Seiten.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-ShelfPDF-0078D4?style=flat-square&logo=windows&logoColor=fff)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Platform](https://img.shields.io/badge/Plattform-Windows%2010%2F11%20x64-0E4DA4?style=flat-square)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#warum-shelfpdf)
[![Hugging Face Model](https://img.shields.io/badge/Hugging%20Face-Fraktur%20ONNX%20(5%2C95%20MB)-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-Fraktur%20online%20testen-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/Web-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)

[English](README.md) · [简体中文](README.zh-CN.md) · **Deutsch**

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF erkennt ein deutsches Fraktur-Buch aus dem 18. Jahrhundert vollständig offline" width="920" />
</p>

<p align="center">
  <em>Historischer Fraktur-Druck aus dem 18. Jahrhundert, 100 % offline auf der CPU erkannt — direkte Vorschau &amp; <code>.txt</code>-Export.</em><br/>
  <a href="https://media.shelfpdf.com/promo.mp4"><strong>1-Minuten-Demo ansehen (MP4)</strong></a> ·
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>Im Microsoft Store laden</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows x64 Portable</strong></a> ·
  <a href="https://shelfpdf.com"><strong>Online unter shelfpdf.com testen</strong></a>
</p>

---

## Warum ShelfPDF?

- **Basierend auf PaddleOCR & ONNX Runtime (C++-CPU-Engine)**: Quantisierte PP-OCR-Modelle meistern verrauschte Scans, CJK-, Kyrillisch- und Latein-Schriften sowie **mehrsprachige Seiten ohne manuelles Umschalten der Engine**.
- **Spezialisiertes Fraktur-Modell (~6 MB ONNX, Open-Weight)**: Moderne Sprachen sofort einsatzbereit; kompakte Offline-Sprachpakete für **deutsche Fraktur / gebrochene Schriften**, **Koreanisch** und **Russisch** direkt in der App nachladbar.
- **Gemacht für echte Bücher, Archive & Genealogie-Scans**: Öffnen Sie 600-seitige historische PDF-Scans flüssig, wählen Sie beliebige Seitenbereiche, verfolgen Sie die Erkennung live und exportieren Sie sauberes `.txt`.
- **Keine Anmeldung, keine Wasserzeichen, 100 % offline-fähig**: Verfügbar für Windows-Desktop, Web (`shelfpdf.com`) und Mobilgeräte (Android).
- **Vier fokussierte Workflows statt 20 verstreuter Einzeltools**: OCR-Workbench, Seitenbearbeitung, Batch-PDF und Bilder zu PDF.

---

## Vier fokussierte Workflows

| Workflow | Funktionen |
|---|---|
| **01 · Mehrsprachige OCR-Workbench** | Texterkennung aus gescannten PDFs & Bildern (50+ Sprachen + Fraktur), Original-und-Text-Vorschau, Seitenbereich, sofortiger Abbruch, `.txt`-Export. |
| **02 · Seitenbearbeitung** | Miniaturansicht für große Bücher, Drehen, visuelles Zuschneiden von Scanrändern, Teilen und PDF-zu-Bilder-Export. |
| **03 · Batch-PDF** | Mehrere PDFs lokal zusammenführen, komprimieren (Niedrig / Mittel / Hoch), verschlüsseln oder entschlüsseln. |
| **04 · Bilder zu PDF** | JPG-, PNG- und BMP-Scans offline zu einem PDF zusammenstellen. |

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/02-home-four-workflows.png" alt="ShelfPDF Startseite" /><br/><sub><b>Startseite:</b> Vier klare Workflows, 8 Oberflächensprachen (inkl. Deutsch).</sub></td>
    <td width="50%"><img src="assets/screenshots/03-page-processing.png" alt="ShelfPDF Seitenbearbeitung" /><br/><sub><b>Seitenbearbeitung:</b> 659-seitige Scans flüssig verwalten, teilen und exportieren.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/04-page-crop-rotate.png" alt="ShelfPDF Zuschneiden und Drehen" /><br/><sub><b>Zuschneiden &amp; Drehen:</b> Ränder vor der OCR-Erkennung sauber beschneiden.</sub></td>
    <td width="50%"><img src="assets/screenshots/05-batch-pdf.png" alt="ShelfPDF Batch PDF" /><br/><sub><b>Batch-PDF:</b> Zusammenführen, komprimieren und ver-/entschlüsseln offline.</sub></td>
  </tr>
</table>

---

## Open-Weight Fraktur-OCR-Modell (ONNX, Apache-2.0)

Unser auf PaddleOCR basierendes **Fraktur-Erkennungsmodell** (`5,95 MB` FP16 / `11,80 MB` FP32, Apache-2.0) ist offen auf Hugging Face verfügbar — bewahrt historische Zeichen diplomgetreu (`ſ`, `aͤ`, `oͤ`, `uͤ`, `⸗`, `ꝛ`) und läuft auf reiner CPU:

- **Modellgewichte & Details**: [`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx)
- **Browser-Demo (WebAssembly)**: [`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

---

## Download & Installation

### Windows 10 / 11 (x64)
1. **Microsoft Store (empfohlen)**: Direkt über den **[Microsoft Store](https://apps.microsoft.com/detail/9P26WT27V4T3)** mit automatischen Updates installieren.
2. **Portable-Archiv**: Oder das Portable-ZIP unter **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)** herunterladen, entpacken und `ShelfPDF.exe` starten (keine Python-Installation oder Admin-Rechte nötig).
3. Wählen Sie in der OCR-Workbench **Fraktur** (oder Koreanisch / Russisch), um das kompakte Offline-Modell per Klick zu laden.

### Web-App & Mobilgeräte
- **Web (ohne Installation)**: **[shelfpdf.com](https://shelfpdf.com)** — Online-OCR sowie 100 % lokale Browser-PDF-Werkzeuge.
- **Android**: Siehe **[GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest)**.

---

## Open-Source-Danksagung

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** (Apache-2.0) — Basisarchitektur & vortrainierte Gewichte
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)** (Apache-2.0) — Inspiration für die ONNX-Runtime-C++-Pipeline
- **[GT4HistOCR](https://zenodo.org/records/1344132)** (Springmann et al., 2018, CC-BY 4.0) — Historische Fraktur-Trainingsdaten
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**, **[OpenCV](https://opencv.org/)** & **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## Support & Kontakt

- **Fehlerberichte & Vorschläge**: [GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **E-Mail**: support@shelfpdf.com
- **Datenschutz**: [shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **Nutzungsbedingungen**: [shelfpdf.com/terms/](https://shelfpdf.com/terms/)
