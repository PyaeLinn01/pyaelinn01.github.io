---
title: "myNRC-OCR: A Hybrid OCR Framework for Handwritten Myanmar NRCs Integrating YOLOv8, Tesseract LSTM, TrOCR, and Post-OCR Correction"
collection: publications
category: conferences
permalink: /publication/mynrcocr
excerpt: >-
  Accepted FULL paper introducing myNRC-OCR, a hybrid framework for robust text extraction from Myanmar National Registration Cards (NRCs).
date: 2026-07-10
venue: " 2026 23rd International Joint Conference on Computer Science and Software Engineering (JCSSE)"
paper_id: 1571249348
paper_type: "FULL paper"
paperurl: "https://ieeexplore.ieee.org/document/11597059"
slidesurl:
bibtexurl:
citation: 'Pyae Linn et al. (2026). "myNRC-OCR: A Hybrid OCR Framework for Handwritten Myanmar NRCs Integrating YOLOv8, Tesseract LSTM, TrOCR, and Post-OCR Correction." <i>JCSSE 2026</i>. FULL paper #1571249348.'
---
Handwritten OCR for Myanmar script is hindered by complex orthography, character stacking, and limited annotated data. We propose myNRC-OCR, a hybrid framework for robust text extraction from Myanmar National Registration Cards (NRCs). The pipeline utilizes YOLOv8 for field localization, followed by a comparative recognition study between Tesseract LSTM and Transformer-based TrOCR. Analysis reveals a shift from segmentation-based failures in LSTMs to generative hallucinations in Transformers. To mitigate these, we introduce a 3-tier post-processing module using syllable tokenization and rule-based normalization to enforce linguistic constraints. Results show that while Tesseract is computationally efficient, the fine-tuned TrOCR model achieves a superior Character Error Rate (CER) of 2.46%, effectively managing high-variance handwriting. This work provides a scalable methodology for digitizing low-resource Southeast Asian scripts and establishes a foundation for future Myanmar linguistic research.
