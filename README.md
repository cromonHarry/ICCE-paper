# 🎮 Real-time Fighting Game Commentary Generation via Strategic Rationale Distillation

> **IEEE ICCE-Asia 2025** | Ritsumeikan University  
> Boyu Chuang, Menghan Zhang, Thai Van Nguyen, Yiyang Liu, Ruck Thawonmas

---

## Overview

This project presents a real-time AI commentary system for fighting games, built on **strategic rationale distillation** — a technique that transfers the deep reasoning of a large language model (GPT-4o) into a lightweight T5 model (248M parameters), enabling **sub-second commentary generation** on edge hardware.

The system is designed for the [DareFightingICE](https://www.ice.ci.ritsumei.ac.jp/~ftgaic/) platform and generates contextually appropriate commentary across four distinct styles: **Aggressive**, **Defensive**, **Technical**, and **Entertainment**.

---

## ✨ Key Results

| Model | Quality | Fluency | RTX 3080 | Quadro P2000 |
|-------|---------|---------|----------|--------------|
| GPT-4o (Teacher) | 3.26 | 4.04 | ~1.70s (API) | ~1.70s (API) |
| **Ours (Distilled T5)** | **2.17** | **4.04** | **0.357s** | **1.590s** |
| SLM (Direct Fine-tuning) | 1.02 | 1.24 | 0.420s | 1.987s |

- 🏆 **113% quality improvement** over direct fine-tuning
- ⚡ **15–20% faster inference** vs. direct fine-tuning baseline
- 🤝 **48.1% expert preference** vs. 51.2% for GPT-4o — with a model **20× smaller**
- 🥇 **Outperforms GPT-4o** in Technical commentary (52.5% vs. 45.0%)

---

## 🧠 Method

### 1. Combat Flow Structuring
Raw FightingICE frame data (180 frames / 3 seconds) is compressed from ~72,000 characters to ~577 characters by extracting only strategically meaningful events:
- HP changes (damage > 5)
- Energy fluctuations (ΔE ≥ 10)
- State transitions (STAND, CROUCH, AIR, DOWN)

```
Frame 2369: P1 CROUCH → Frame 2370: P1 damage -10 → Frame 2385: P1 energy +15 → Frame 2386: P1 STAND
```

### 2. Rationale Distillation Pipeline
Rather than imitating GPT-4o's outputs directly, the student model learns the *reasoning process*:

```
Combat Flow → GPT-4o generates strategic rationale r(i)
           → GPT-4o generates target commentary y(i)
           → Flan-T5 trained on (x(i), r(i)) → y(i)
```

The training objective:

$$\mathcal{L} = -\sum_{i=1}^{N}\sum_{t=1}^{T} \log P(y_t^{(i)} | x^{(i)}, r^{(i)}, \theta)$$

### 3. Commentary Styles

| Style | Target Audience | Tone |
|---|---|---|
| **Aggressive** | Casual viewers | Explosive, exclamatory |
| **Defensive** | Strategy-oriented viewers | Tactical, analytical |
| **Technical** | Competitive players | Frame data, combos |
| **Entertainment** | General audience | Narrative, dramatic |

---

## 📦 Dataset

- **Source**: 100 DareFightingICE games, diverse character matchups and skill levels
- **Segmentation**: 180-frame windows with 60-frame overlap
- **Total instances**: 22,672 (4 styles × 5,668 segments)
- **Split**: 8:1:1 (train / val / test), no battle overlap across splits

---

## 🖥️ Hardware Requirements

| Config | GPU | CPU | RAM |
|---|---|---|---|
| High-end | NVIDIA RTX 3080 (10GB) | Intel i9-10900K | 32GB |
| Edge device | NVIDIA Quadro P2000 (5GB) | Intel Xeon E5-2620 | 16GB |

The system meets the **3-second real-time requirement** on both configurations, with the P2000 achieving 1.590s — comparable to GPT-4o's API latency while running fully locally.

---

## 📄 Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{chuang2025fightingcommentary,
  title     = {Real-time Fighting Game Commentary Generation via Strategic Rationale Distillation},
  author    = {Chuang, Boyu and Zhang, Menghan and Nguyen, Thai Van and Liu, Yiyang and Thawonmas, Ruck},
  booktitle = {2025 IEEE/IEIE International Conference on Consumer Electronics-Asia (ICCE-Asia)},
  year      = {2025},
  doi       = {10.1109/ICCE-Asia67487.2025.11263552}
}
```

---

## 🙏 Acknowledgements

This work was supported in part by Grant-in-Aid for Scientific Research (C), No. 25K15412.  
The first author was also supported by the Society for the Advancement of Science and Technology at Ritsumeikan.

This project builds upon:
- [FightingICE](https://www.ice.ci.ritsumei.ac.jp/~ftgaic/) — the fighting game AI platform
- [RDRec](https://aclanthology.org/2024.acl-short.96/) (Wang et al., ACL 2024) — rationale distillation for recommendations
- [Flan-T5](https://arxiv.org/abs/2210.11416) (Raffel et al.) — the student model backbone
