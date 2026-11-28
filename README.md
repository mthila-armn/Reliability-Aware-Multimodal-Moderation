# 🛡️ Reliability-Aware Multimodal Moderation for Bangla Memes

### When does reading the text in a meme actually help?

![Multimodal AI](https://img.shields.io/badge/Domain-Multimodal%20AI-purple)
![Bangla](https://img.shields.io/badge/Language-Bangla-green)
![Low Resource](https://img.shields.io/badge/Setting-Low%20Resource-orange)
![Reliability](https://img.shields.io/badge/Focus-Reliability%20%26%20Robustness-teal)
![Status](https://img.shields.io/badge/Status-Under%20Revision-lightgrey)

> 📄 **Paper under review.** The first round of reviews is in and the revision is under way. Code and full details will be released after publication.

---

## 🔎 Overview

Memes mix images with embedded text, which makes them hard to moderate automatically. A common approach is to read the text with **OCR** and combine it with the image, on the assumption that more modalities always help.

In low-resource languages such as **Bangla**, this assumption is fragile. OCR output is often noisy, and real-world images shared on social media are frequently compressed, blurred or low resolution, which makes the extracted text even less reliable.

This project takes a **reliability-first** view of multimodal meme moderation. Instead of building a bigger model, it asks when each part of the system can actually be trusted.

---

## 🎯 Central Question

> **When is an explicit OCR text pathway worth its extra cost, and what should a moderation system do when that text becomes unreliable?**

---

## 🏗️ Two Ways to Moderate a Meme

```text
   Modular pipeline                       Vision–language model
   ────────────────                       ─────────────────────
   Meme image                             Meme image
      │                                       │
      ├── Image understanding                 ▼
      ├── OCR → Text understanding        Direct multimodal
      └── Fusion                          reasoning
            │                                 │
            ▼                                 ▼
      Moderation decision                Moderation decision
```

We study both approaches under the same questions, so they can be compared fairly.

---

## 🧭 Research Directions

**1. Text utility**
Does the text extracted from a meme add real information beyond what the image already provides?

**2. Fusion design**
Do more sophisticated ways of combining image and text lead to better moderation, or just a more complex system?

**3. Robustness to real-world degradation**
How do image and text pathways behave when meme quality drops, as it often does on social media?

**4. Vision–language models**
How do modern vision–language models compare with modular pipelines, and does giving them the OCR text help?

**5. Reliability and calibration**
Can the system judge how confident it should be, and use that to decide which cases to handle automatically?

**6. Generalisation**
Do the conclusions hold beyond a single benchmark?

---

## 🚦 Deployment View: Human-in-the-Loop

```text
            Moderation model
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
  High confidence      Low confidence
        │                   │
        ▼                   ▼
 Automatic decision    Human review
```

Moderation is a high-stakes task. A useful system should not only be accurate, but should also know when **not** to decide on its own.

---

## 💡 Main Message

- More modalities do **not** automatically mean better moderation.
- The value of OCR text is **conditional**: it depends on input quality, the model and the setting.
- Robustness and reliability can matter more than architectural complexity.
- Trustworthy moderation needs systems that know **when to trust their inputs** and **when to defer to a human**.

---

## ⚠️ Repository Scope

The paper is currently under revision, so this repository gives a high-level description only. Implementation details, experimental configurations and results will be released once the paper is published.

---
