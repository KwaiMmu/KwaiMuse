<div align="center">

<img src="assets/KwaiMuse.png" alt="KwaiMuse" width="100%">

### <img src="assets/KwaiMuse-logo.png" alt="KwaiMuse" width="320">

**KwaiMuse Team · Kuaishou**

[![arXiv](https://img.shields.io/badge/arXiv-2612.19171-B31B1B.svg)](https://arxiv.org/abs/2612.19171)
[![Hugging Face dataset](https://img.shields.io/badge/Dataset-KwaiMuse--Ecom--Bench-FFBC32.svg?logo=huggingface&logoColor=FFD21E)](https://huggingface.co/datasets/bjtuczy/KwaiMuse-Ecom-Bench/tree/main)
[![License](https://img.shields.io/badge/License-Apache_2.0-2878B5.svg)](LICENSE)

</div>

## 📖 Introduction

**KwaiMuse** turns product photos and a short request into a video demonstration with sound. A shopper can see how a skirt moves as the model turns, how a jacket fits from the back, or how the stitching on a leather cap looks up close.

Our presentation **Skills** draw on successful merchant videos to select camera angles, plan movements, and decide which details to show. KwaiMuse can start from a single frame, combine several views of the same product, or follow a pair of opening and closing keyframes.

<p align="center">
  <img src="assets/teaser.jpg" alt="Product photos and KwaiMuse video frames showing a jacket, a leather cap, a handbag, a patterned shirt, a pleated skirt, and a dress" width="90%">
</p>

## 📰 News

- **2026.12.23** · We released [KwaiMuse-Ecom-Bench](https://huggingface.co/datasets/bjtuczy/KwaiMuse-Ecom-Bench/tree/main) on Hugging Face with **13,425 images of 2,942 products**.
- **2026.12.09** · We published the [KwaiMuse Technical Report](https://arxiv.org/abs/2612.19171) on arXiv.

## 📊 Results

### Image-to-video

On **E-ComVideoBench**, KwaiMuse achieves the highest imaging quality (**74.39**) and motion smoothness (**99.21**) and the lowest anomaly rate (**7.93%**) among the image-to-video models we evaluated.

### Reference-to-video

With multiple product views, DM-Align improves subject consistency by **4.65 points** over supervised fine-tuning (SFT) and reduces the share of videos with visible anomalies from **13.52% to 8.14%**.

| Metric | KwaiMuse (SFT) | KwaiMuse (DM-Align) |
| --- | ---: | ---: |
| Imaging quality ↑ | **74.54** | 73.67 |
| Motion smoothness ↑ | 98.60 | **99.50** |
| Subject consistency ↑ | 94.58 | **99.23** |
| Background consistency ↑ | 94.42 | **97.64** |
| Anomaly rate ↓ | 13.52% | **8.14%** |
| Product fidelity ↑ | **7.95** | 7.47 |

KwaiMuse scores **8.74 points** above Vidu3 Q3 Pro on subject consistency (99.23 vs. 90.49) and ranks first on **three of four** audio-visual alignment metrics in the comparison with closed-source models.

<img src="assets/performance.png" alt="Reference-to-video comparisons. KwaiMuse DM-Align scores 99.50 on motion smoothness, 99.23 on subject consistency, 97.64 on background consistency, and 91.86% on anomaly-free videos." width="100%">

Read each group of bars from left to right. The **left panel** shows motion smoothness, subject consistency, and anomaly-free rate. The **right panel** shows background consistency, AV-Align (right axis), and anomaly-free rate.

### Human preference

Reviewers preferred KwaiMuse over Kling O3 more often across all four dimensions. The largest gap was in audio-visual alignment, where **42%** of judgments favored KwaiMuse, **33%** were ties, and **25%** favored Kling O3.

<img src="assets/human-preference.png" alt="Overall preference shares for KwaiMuse, ties, and the comparison model were 39/29/32 against Kling O3, 28/38/34 against Wan 3.0, and 35/33/32 against HappyHorse 1.0." width="100%">

The [technical report](https://arxiv.org/abs/2612.19171) gives the full comparisons in Tables 4–6 and Figure 5.

## ⚙️ Generation defaults

For **image-to-video**, the main product image sets the first frame. For **reference-to-video**, KwaiMuse uses the main image and one to four additional views, with the short edge of each reference set to 1,024 pixels.

| Setting | KwaiMuse default |
| --- | --- |
| Output size (width × height) | 576 × 576 for square images, 448 × 768 for portraits |
| Video length | 107 frames (4.46 seconds) |
| Frame rate | 24 fps |
| Audio sample rate | 32 kHz |
| Denoising steps | 20 |
| Timestep shift | 12 for video, 3 for audio |
| Seed | 42 |

<details>
<summary><strong>How we train KwaiMuse</strong></summary>

We fine-tune MiniMax-H3 on approximately 282,200 examples with Chinese or English instructions. We then train the model with rewards for visual quality, motion, audio-visual alignment, and product fidelity. In the final stage, DM-Align combines teacher guidance with preferences over completed videos. This lets the quality of a full demonstration guide earlier denoising steps.

<img src="assets/training.png" alt="KwaiMuse training stages from reference-conditioned supervised fine-tuning through multi-reward learning to joint optimization for few-step generation" width="100%">

</details>

## 🛍️ E-com Bench

**[Browse KwaiMuse-Ecom-Bench on Hugging Face](https://huggingface.co/datasets/bjtuczy/KwaiMuse-Ecom-Bench/tree/main)** for the product images used in E-ComVideoBench. Each product has its own folder under `filter_benchmark/`. Open an [example product](https://huggingface.co/datasets/bjtuczy/KwaiMuse-Ecom-Bench/tree/main/filter_benchmark/540428474512) to see the main image (`main.jpg`) and four additional views (`reference1.jpg` through `reference4.jpg`).

| Views per product | Products | Images |
| ---: | ---: | ---: |
| 2 | 135 | 270 |
| 3 | 203 | 609 |
| 4 | 474 | 1,896 |
| 5 | 2,130 | 10,650 |
| **Total** | **2,942** | **13,425** |

E-ComVideoBench evaluates visual quality, motion, temporal consistency, prompt adherence, audio-visual alignment, and product-specific errors. Two measures focus on the details shoppers rely on.

- **Anomaly rate ↓** measures the percentage of videos with a visible error, such as a bag strap disappearing as the bag turns.
- **Product fidelity ↑** scores how closely the product’s shape, lettering, and patterns match the reference on a scale of 1 to 10. The evaluator compares frames that show the item from a similar angle.

## 🖼️ Showcase

The left column shows the original garments. The center and right columns show frames from KwaiMuse videos. Look for the print on the shorts, the cut of the coat, and the striped collar as the models move.

<p align="center">
  <img src="assets/showcase.jpg" alt="Three clothing demonstrations pairing catalog images with generated frames of a printed outfit, a dark coat, and a navy sailor-collar dress" width="90%">
</p>

## 📄 License

This repository uses the [Apache License 2.0](LICENSE). The [KwaiMuse-Ecom-Bench dataset](https://huggingface.co/datasets/bjtuczy/KwaiMuse-Ecom-Bench) is also available under Apache 2.0.

## 🤝 Acknowledgements

We thank the [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), and [VBench](https://github.com/Vchitect/VBench) teams for sharing the models and evaluation tools used in KwaiMuse.

## 📝 Citation

If you use KwaiMuse or E-ComVideoBench in your research, please cite our [technical report](https://arxiv.org/abs/2612.19171).

```bibtex
@misc{zhang2026kwaimuse,
  title         = {{KwaiMuse} Technical Report},
  author        = {Boheng Zhang and Dewen Fan and Fan Yang and Fei Zuo and
                   Huan Ouyang and Jianzhong Xu and Weiquan Xu and Wenwu Ou and
                   Xinran Deng and Yibing Han and Zeyang Chen and Huaiqing Wang and
                   Jia Sun and Jiuzhou Lin and Jiyuan Wang},
  year          = {2026},
  eprint        = {2612.19171},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.19171}
}
```
