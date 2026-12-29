<div align="center">

# ShelfPDF

**Offline-OCR für Fraktur, Altgriechisch, Antiqua, Hebräisch & 50+ Sprachen + tägliche PDF-Werkzeuge — in vier klaren Workflows.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Windows%20App%20laden-0078D4?style=flat-square&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9P26WT27V4T3)
[![Latest Release](https://img.shields.io/github/v/release/crurui/ShelfPDF?style=flat-square&color=D12229&label=Release)](https://github.com/crurui/ShelfPDF/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-PaddleOCR%20%2B%20ONNX%20Runtime-181818?style=flat-square)](#warum-shelfpdf)
[![Hugging Face Models](https://img.shields.io/badge/Hugging%20Face-4%20Historische%20ONNX%20Modelle-F0B400?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
[![Live Space](https://img.shields.io/badge/HF%20Space-Fraktur%20online%20testen-181818?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)
[![Website](https://img.shields.io/badge/Web-shelfpdf.com-D12229?style=flat-square)](https://shelfpdf.com)

[English](README.md) · [简体中文](README.zh-CN.md) · **Deutsch**

</div>

---

<p align="center">
  <img src="assets/screenshots/01-fraktur-ocr-workbench.png" alt="ShelfPDF erkennt ein deutsches Fraktur-Buch aus dem 18. Jahrhundert vollständig offline" width="920" />
</p>

<p align="center">
  <em>Historischer Fraktur-Druck aus dem 18. Jahrhundert, 100 % offline auf der CPU erkannt — neben 50+ modernen Sprachen bietet ShelfPDF vier spezialisierte ~6-MB-Engines für <strong>Deutsche Fraktur</strong>, <strong>Altgriechisch (Polytonisch)</strong>, <strong>Antiqua (16.–19. Jh.)</strong> und <strong>Hebräisch + Niqqud</strong>.</em><br/>
  <a href="https://apps.microsoft.com/detail/9P26WT27V4T3"><strong>Aus dem Microsoft Store laden</strong></a> ·
  <a href="https://github.com/crurui/ShelfPDF/releases/latest"><strong>Windows x64 Portable</strong></a> ·
  <a href="https://shelfpdf.com/de"><strong>Online unter shelfpdf.com testen</strong></a> ·
  <a href="https://media.shelfpdf.com/promo.mp4"><strong>1-Min-Demo (MP4)</strong></a>
</p>

---

## Warum ShelfPDF?

- **Basierend auf PaddleOCR & ONNX Runtime (C++-CPU-Engine)**: Quantisierte PP-OCR-Modelle für 50+ moderne Sprachen (Latein, CJK, Kyrillisch, Koreanisch, Russisch) ohne GPU-Pflicht.
- **4 spezialisierte historische OCR-Engines (~6 MB FP16 pro Modell, Apache-2.0 Open Weights)**:
  - **[Deutsche Fraktur / gebrochene Schriften](https://shelfpdf.com/fraktur-ocr/)**: `5,95 MB` FP16 + eigener Fraktur-Zeilendetektor (`fraktur_det_r2`, `2,35 MB`) und 1-Klick-Umschalter zwischen diplomgetreuem `ſ` und modernem `s`.
  - **[Altgriechisch (Polytonisch)](https://shelfpdf.com/ancient-greek-ocr/)**: `5,99 MB` FP16 mit Spiritus, Akzenten (`ἀ, ἁ, ᾄ`) und griechisch-lateinischem Mischsatz.
  - **[Antiqua 16.–19. Jh. (EN / FR / Latein)](https://shelfpdf.com/antiqua-ocr/)**: `5,96 MB` FP16 mit nativer Lang-s-Auflösung (`ſ → s`).
  - **[Hebräisch + Niqqud (RTL & BiDi)](https://shelfpdf.com/hebrew-ocr/)**: `5,95 MB` FP16 für vokalisierte und moderne Dokumente inkl. 1-Klick-Schalter `אֶ → א`.
- **Durchsuchbare PDF, fließendes Word (`.docx`) & Korrektur direkt am Scan**: Exportieren Sie Scans als **durchsuchbare PDF** (Originaloptik bleibt erhalten — ideal für `Strg+F`, Kopieren und Zotero), als **fließendes Word-Dokument (`.docx`)** in sauberer Lesereihenfolge (Absatzerkennung, Silbentrennungs-Bereinigung, Mehrspalten-/Vertikalfluss, Überschriften & RTL — optimiert zum Weiterbearbeiten statt starrer Layout-Kopie) oder als `.txt`. Ein Klick auf den Text springt direkt zur Stelle im Scan; Rahmen, Texteinblendung, Zeilenbearbeitung, Suchen & Ersetzen sowie Bereichsauswahl sind integriert.
- **Gemacht für echte Bücher, Adressbücher & Genealogie-Scans**: Öffnen Sie 600-seitige historische PDFs flüssig ohne Seiten-Credits, wählen Sie beliebige Seitenbereiche und starten Sie einzelne Seiten bei Bedarf mit einer anderen Engine neu.
- **Keine Anmeldung, keine Wasserzeichen, 100 % offline-fähig**: Kostenlos im Web ([shelfpdf.com](https://shelfpdf.com/de)) und offline unter Windows.

---

## Vier fokussierte Workflows

| Workflow | Funktionen |
|---|---|
| **01 · OCR-Workbench** | Texterkennung aus gescannten PDFs & Bildern (50+ Sprachen + 4 historische Engines), Korrektur am Original (Rahmen, Einblendung, Suchen & Ersetzen), Export als **durchsuchbare PDF**, **fließendes Word (`.docx`)** oder `.txt`. |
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

## Open-Weight-Modelle & offizielle Benchmarks (ONNX, Apache-2.0)

Alle 4 historischen ~6-MB-Modelle (inkl. des eigenen Fraktur-Zeilendetektors `fraktur_det_r2.onnx` und Wörterbüchern) stehen gebündelt in einem Hugging-Face-Repository bereit:

- **Alle 4 Modelle in einem Repo**: [`cruziii/ppocr-historical-ocr-onnx`](https://huggingface.co/cruziii/ppocr-historical-ocr-onnx)
- **Fraktur-Einzelrepo & Browser-WASM-Demo**: [`cruziii/ppocr-fraktur-onnx`](https://huggingface.co/cruziii/ppocr-fraktur-onnx) · [`cruziii/fraktur-ocr-demo`](https://huggingface.co/spaces/cruziii/fraktur-ocr-demo)

| Spezial-Engine | Größe (FP16) | Besonderheit | Offizielles Benchmark-Ergebnis |
|---|---:|---|---|
| **[Deutsche Fraktur](https://shelfpdf.com/fraktur-ocr/)** | 5,95 MB (+2,35 MB Det) | Diplomgetreu (`ſ`, `aͤ/oͤ/uͤ`) + 1-Klick `ſ → s` | **3,87 %** norm. / **6,91 %** roh Zero-Shot auf BnL `lines_fraktur` (3.507 Zeilen, ICDAR 2026) |
| **[Antiqua 16.–19. Jh.](https://shelfpdf.com/antiqua-ocr/)** | 5,96 MB | EN / FR / Frühneuzeit-Latein, `ſ → s` | **1,68 %** CER auf BnL `lines_antiqua` (4.821 Zeilen, #1 vs. ICDAR-2026-Baselines) |
| **[Altgriechisch](https://shelfpdf.com/ancient-greek-ocr/)** | 5,99 MB | Volle polytonische Diakritika + Griechisch-Latein | **1,11 %** NFC-CER auf `seal04_test` (`0,67 %` `seal04_dev`, `1,20 %` Mischsatz) |
| **[Hebräisch + Niqqud](https://shelfpdf.com/hebrew-ocr/)** | 5,95 MB | Niqqud + modernes RTL/BiDi + 1-Klick `אֶ → א` | **18,57 %** Vollseiten-CER (**#1 gesamt** vs. 10 Engines) auf 65 Seiten `HeOCR/p-mod-open-v0` |

<p align="center">
  <img src="assets/bnl-fraktur-benchmark.svg" alt="BnL Fraktur OCR Benchmark (ICDAR 2026)" width="920" />
</p>

<p align="center">
  <img src="assets/bnl-antiqua-benchmark.svg" alt="BnL Antiqua OCR Benchmark (ICDAR 2026)" width="920" />
</p>

<p align="center">
  <img src="assets/greek-polytonic-benchmark.svg" alt="Altgriechisch Polytonisch OCR Benchmark (seal04_test)" width="920" />
</p>

<p align="center">
  <img src="assets/hebrew-benchmark.svg" alt="Hebräisch Vollseiten-OCR Benchmark (HeOCR p-mod-open-v0)" width="920" />
</p>

---

## Download & Installation

### Windows 10 / 11 (x64)
- **Microsoft Store (Empfohlen, signiert)**: [ShelfPDF im Microsoft Store installieren](https://apps.microsoft.com/detail/9P26WT27V4T3)
- **Installer & Portable Zip**: `Setup-x64.exe` oder das portable Archiv unter [GitHub Releases](https://github.com/crurui/ShelfPDF/releases/latest) herunterladen (kein Python nötig).
- Wählen Sie in der OCR-Workbench **Fraktur**, **Altgriechisch**, **Antiqua**, **Hebräisch**, **Koreanisch** oder **Russisch**, um das signierte Offline-Paket (~6–13 MB) per Klick zu laden.

### Web-App
- **[shelfpdf.com/de](https://shelfpdf.com/de)** — kostenlose Online-OCR (alle 8 Engines) sowie 100 % lokale Browser-PDF-Werkzeuge.

---

## Open-Source-Danksagung

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** (Apache-2.0) — Basisarchitektur & vortrainierte Gewichte
- **[RapidOCR](https://github.com/RapidAI/RapidOCR)** (Apache-2.0) — Inspiration für die ONNX-Runtime-C++-Pipeline
- **Korpora & Benchmarks**: [GT4HistOCR](https://zenodo.org/records/1344132) (CC-BY 4.0), [BnL Historical Newspapers](https://huggingface.co/datasets/MarcoPerson/bnl-historical-newspaper-ocr) (ICDAR 2026, `arXiv:2604.00725`), [fffoivos/greek-ocr-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-lines), [HeOCR](https://huggingface.co/HeOCR) (CC0)
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**, **[OpenCV](https://opencv.org/)** & **[PDFium](https://pdfium.googlesource.com/pdfium/)**

---

## Support & Kontakt

- **Fehlerberichte & Vorschläge**: [GitHub Issues](https://github.com/crurui/ShelfPDF/issues)
- **E-Mail**: support@shelfpdf.com
- **Datenschutz**: [shelfpdf.com/privacy/](https://shelfpdf.com/privacy/) · **Nutzungsbedingungen**: [shelfpdf.com/terms/](https://shelfpdf.com/terms/)
