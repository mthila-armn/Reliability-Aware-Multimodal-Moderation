# 🛡️ Reliability-Aware Multimodal Moderation for Bangla Memes

### Studying OCR Utility, Multimodal Fusion, Robustness, and Vision–Language Models Under Text Uncertainty

![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Multimodal AI](https://img.shields.io/badge/Domain-Multimodal%20AI-purple)
![Bangla](https://img.shields.io/badge/Language-Bangla-green)
![OCR](https://img.shields.io/badge/OCR-EasyOCR-blue)
![CLIP](https://img.shields.io/badge/Vision-CLIP-orange)
![XLM-R](https://img.shields.io/badge/Text-XLM--R-yellow)
![VLM](https://img.shields.io/badge/VLM-Qwen-blueviolet)
![Reliability](https://img.shields.io/badge/Focus-Reliability%20%26%20Robustness-teal)

This repository accompanies the research:

**Reliability-Aware Multimodal Moderation Under OCR Uncertainty:  
Bounding Text-Pathway Utility Across Fusion, Corruption, and Vision–Language Models for Bangla Memes**

The project investigates whether an explicit OCR-based text pathway is actually necessary for low-resource multimodal meme moderation, and how its usefulness changes when OCR quality becomes unreliable.

---

# 🔎 Overview

The study compares two broad approaches:

```text
Modular Multimodal Moderation
        │
        ├── OCR
        ├── Text Encoder
        ├── Image Encoder
        └── Fusion Head

               vs.

Vision–Language Models
        │
        └── Direct Multimodal Inference
```

The analysis focuses on:

- OCR text-pathway utility
- multimodal fusion
- confidence-aware gating
- corruption robustness
- text-region sensitivity
- lightweight text adaptation
- vision–language model comparison
- calibration
- selective prediction
- external validation

---

# 🎯 Main Research Question

The central question is:

> **When is the explicit OCR pathway worth its additional deployment cost?**

Rather than assuming that additional modalities always improve performance, the study directly tests whether OCR contributes meaningful information beyond image representations.

---

# 🗂️ Datasets

The primary benchmark is:

```text
BanglaAbuseMeme
4,043 Bangla memes
```

The study performs multi-task prediction for:

```text
Abuse
Sarcasm
Vulgarity
Sentiment
```

External evaluation is also conducted using:

```text
BHM
MUTE
```

---

# 🏗️ System Architecture

The core multimodal pipeline is:

```text
Bangla Meme
     │
     ├───────────────┐
     │               │
     ▼               ▼
Image Encoder      EasyOCR
     │               │
     ▼               ▼
Visual Features   OCR Text
                     │
                     ▼
                 Text Encoder
                     │
                     ▼
                 Text Features
     │               │
     └───────┬───────┘
             ▼
        Fusion Module
             │
             ▼
       Multi-Task Head
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
   Abuse  Sarcasm  Vulgarity
             │
             ▼
          Sentiment
```

---

# 🧠 Encoders

The experiments include frozen visual and textual representations from models such as:

```text
Vision
├── CLIP
└── ViT

Text
├── XLM-R
├── MuRIL
└── CLIP Text Encoder
```

OCR is performed using:

```text
EasyOCR
Bangla + English
```

---

# 🔀 Fusion Strategies

Several multimodal configurations are studied, including:

```text
Image Only
Text Only
Concatenation
Projected Concatenation
Confidence-Blind Gating
Confidence-Aware Gating
```

The goal is not simply to build a more complicated fusion mechanism, but to test whether increasing fusion complexity provides meaningful predictive benefit.

---

# 🚦 OCR Confidence-Aware Fusion

A confidence-aware fusion variant incorporates OCR-quality information alongside visual and textual representations.

Conceptually:

```text
Image Features
      +
Text Features
      +
OCR Reliability Information
      │
      ▼
Confidence-Aware Fusion
```

The study evaluates both:

```text
Does the gate respond to OCR quality?
```

and:

```text
Does that response improve prediction?
```

These are treated as separate questions.

---

# 🌫️ Robustness Evaluation

The models are evaluated under multiple forms of image degradation, including:

```text
JPEG Compression
Blur
Downsampling
```

For each corrupted image, OCR is recomputed from the degraded pixels.

This makes the analysis reflect realistic OCR deterioration rather than artificially corrupting only the extracted text.

---

# 🛡️ Corruption-Aware Training

A degradation-augmented training strategy is also evaluated.

The goal is to improve robustness when:

```text
Image Quality ↓
      │
      ▼
OCR Quality ↓
      │
      ▼
Text Pathway Reliability Changes
```

The experiments show that the usefulness of OCR depends strongly on input quality.

---

# 🔬 Text-Region Sensitivity

The study investigates whether visual encoders depend on rendered meme text by comparing:

```text
Text-Region Occlusion
          vs.
Matched Random-Region Occlusion
```

This control is important because masking text regions also removes visual content behind the text.

The study therefore avoids making unsupported claims that the vision encoder is directly reading Bangla text.

---

# 🤖 Vision–Language Model Comparison

The modular pipeline is compared against contemporary vision–language models including configurations based on:

```text
Qwen2.5-VL
Qwen3-VL
```

The evaluation studies:

```text
Image-Only Input
Image + OCR Input
OCR-Only Input
Prompt Sensitivity
Lightweight Adaptation
```

The results show that OCR utility is not identical across different VLM architectures.

---

# 📐 Reliability Analysis

The study goes beyond classification accuracy and evaluates:

```text
Calibration
Selective Prediction
Risk–Coverage Trade-offs
```

Temperature scaling is used to improve confidence calibration before selective prediction analysis.

The goal is to support a human-in-the-loop moderation setting:

```text
High Confidence
      │
      ▼
Automatic Decision

Low Confidence
      │
      ▼
Human Review
```

---

# 📊 Statistical Evaluation

The experimental protocol includes controlled statistical analysis using methods such as:

```text
Cross-Validation
Multiple Random Seeds
Paired Statistical Testing
Multiple-Comparison Correction
Bootstrap Analysis
Permutation Testing
McNemar Testing
```

A pre-defined practical margin is used to evaluate whether the OCR pathway provides a meaningful benefit rather than relying only on statistical significance.

---

# 💡 Key Findings

The study supports several main conclusions.

### 1. OCR utility is conditional

The explicit OCR pathway is not consistently beneficial across all input conditions.

```text
Clean Input
Mild Corruption
Strong Corruption
```

can produce different modality-utility patterns.

---

### 2. More complex fusion does not automatically improve moderation

Confidence-aware gating can learn to respond to OCR quality without necessarily outperforming simpler fusion.

---

### 3. Image features already carry substantial predictive information

Under the evaluated frozen-feature setting, adding explicit OCR produces relatively limited additional benefit on clean inputs.

---

### 4. Robustness training can be more useful than fusion complexity

When OCR deteriorates under corrupted inputs, degradation-aware training improves stability.

---

### 5. VLM performance is model- and prompt-dependent

The evaluated vision–language systems show substantial variation depending on:

```text
Model
Prompt
Input Condition
OCR Availability
```

---

### 6. Reliability matters for deployment

Calibration and selective prediction provide a practical mechanism for deciding which predictions should be automated and which should be deferred for human review.

---

# 🌍 External Validation

The same general frozen-feature fusion framework is also evaluated on:

```text
BHM
MUTE
```

The external results show that transcript quality can materially affect whether explicit text helps or hurts.

This supports the broader conclusion that OCR should not automatically be treated as a uniformly beneficial modality.

---

# ⚠️ Public Repository Scope

This public repository documents the overall research framework and selected implementation components.

To protect ongoing research and preserve reproducibility for the formal publication, some experimental details may not be exposed directly in this README, including:

```text
Exact Prompt Templates
Complete Hyperparameter Search
Full Per-Run Outputs
Detailed Statistical Tables
Intermediate Experimental Artifacts
Exact Reproduction Configuration
```

The complete methodological description and validated results are provided in the associated research manuscript.

---

## 🛡️ Reliability-Aware Bangla Meme Moderation

**Studying when OCR-based text, visual representations, multimodal fusion, and vision–language models provide reliable value for low-resource Bangla meme moderation.**
