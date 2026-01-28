# VSG-Transformer

**VSG-Transformer: A Vision-Based Subtitle Generator — Text Reconstruction via Subtle Vibrations from Videos**

**Author:** Yan Wang  
**Email:** 3120225246@bit.edu.cn  

[![Paper](https://img.shields.io/badge/Paper-Sensors%202025-blue)](#citation)
[![Project Page](https://img.shields.io/badge/Project-Page-brightgreen)](#license--usage)
[![Video](https://img.shields.io/badge/Project-Video-orange)](#license--usage)
[![License](https://img.shields.io/badge/License-Research%20Only-red)](#license--usage)


---

## Overview

This repository contains the data and code used in the paper:

> **A Vision-Based Subtitle Generator: Text Reconstruction via Subtle Vibrations from Videos**  
> Yan Wang, Yan Wang, Xin Zhang, and Xuefeng Ding  
> *Sensors*, 2025

The project investigates vibration-to-text as a generative task and proposes **VSG-Transformer**, which reconstructs text from subtle, sound-induced vibrations captured in high-speed videos.

---

## Project Video

A short video demonstration and explanation are available here:

- ▶️ **Project video:** [VIDEO](https://youtu.be/FLw-quDNizQ)

---

## Data Description

This repository provides both raw data and processed representations used in the paper.

### 1) Raw High-Speed Videos (Native 16 kHz)
High-speed video recordings capturing subtle, sound-induced vibrations of everyday objects (e.g., a bag of potato chips).  
Videos are recorded at a native frame rate of 16 kHz with a spatial resolution of 128 × 128 pixels.

### 2) PAS Dataset (Pseudo-Acoustic Signals)
Pseudo-acoustic signals (PASs) extracted from raw videos using the phase-based motion estimation (PME) pipeline described in the paper.  
Multiple PAS generation strategies are included for analysis and ablation, such as:
- Percentile-based pooling (e.g., *t = 0.80*, *t = 0.85*)
- Weighted averaging
- Other variants evaluated in the manuscript

PASs are intermediate representations designed for vibration-to-text inference and are **not optimized for perceptual audio quality**.

---

## Data Download

Due to the large data volume, datasets and pretrained models are hosted externally.

- **Raw high-speed videos (16 kHz):**  
  👉 RAW_VIDEO_DATA_LINK

- **PAS datasets (multiple generation strategies):**  
  👉 PAS_DATASET_LINK

- **Pretrained VSG-Transformer models (Base / Large):**  
  👉 MODEL_CHECKPOINT_LINK

## Code Description

This repository provides the complete implementation of the proposed **VSG-Transformer** framework, together with data processing utilities and baseline methods used in the paper.

### 1) VSG-Transformer (Base / Large)
  👉 VSG_TRANSFORMER_CODE

- Full implementation of the proposed VSG-Transformer architecture  
- Two model variants are provided:
  - **Base model** (HuBERT-Base, ~95M parameters)
  - **Large model** (HuBERT-Large, ~317M parameters)
- Input: pseudo-acoustic signals (PAS)
- Supported functionalities:
  - Direct PAS-to-text inference
  - Training and fine-tuning on PAS datasets
  - Batch inference with majority voting across multiple PASs

Pretrained checkpoints are provided for reproducibility.

---

### 2) PAS Extraction (PME Pipeline)
  👉 PAS_EXTRACTION_CODE

- Phase-based motion estimation (PME) implementation
- Pixel-level displacement extraction using multi-scale, multi-orientation phase representations
- PAS generation with configurable strategies, including:
  - Percentile-based pooling
  - Weighted averaging
- Demo scripts are provided to reproduce PAS extraction from raw high-speed videos

---

### 3) AISHELL-1 Integration
  👉 AISHELL-1_CODE

- Data loading and preprocessing scripts compatible with the AISHELL-1 corpus
- Used during Stage-1 training to establish ASR capability
- The original AISHELL-1 dataset is publicly available and not redistributed here

---

### 4) Visual Microphone + ASR Baseline
  👉 VISUAL_MICROPHONE_ASR_CODE

- Reference implementation of a conventional two-step pipeline:
  1. Video-based audio recovery from object vibrations
  2. Automatic speech recognition (ASR) on recovered audio
- Used as a task-relevant baseline for comparison with the proposed end-to-end VSG framework

---

All code is provided for **research and academic use only**.





