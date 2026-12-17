# ASBW: A Frequency-Domain Analysis Approach for Distinguishing GAN-Generated Images from Real Images

**Quang Huy Nguyen**$^1$ and **Van Huy Pham**$^2$

$^1$*Faculty of Information Technology, Ton Duc Thang University, Ho Chi Minh City, Vietnam* \
$^2$*School of Technology, University of Management and Technology Ho Chi Minh City, Ho Chi Minh City, Vietnam*


[![DCEST 2026](https://img.shields.io/badge/DCEST%202026-Proceedings-00629b.svg)](https://www.dcest.org/) ![ISBN](https://img.shields.io/badge/ISBN-978--604--346--546--4-1abfff.svg)

---

> [!NOTE]
> The paper is published in the **DCEST 2026** Proceedings (ISBN: `978-604-346-546-4`, pp. 95–105). I am currently unsure when the online version will be available, if you need a copy of the PDF, please feel free to email me at `nguyenquanghuy.st@tdtu.edu.vn` or `nqhuy.aie@gmail.com` and I will gladly send it to you.

## News

- **[Mar 2026]** 🏆 Our presentation received the **Outstanding Presentation Award** at **DCEST 2026**!
- **[Jan 2026]** 🎉 Our paper was accepted and selected for an oral presentation at **DCEST 2026** (The Digital Convergence in Economics, Society and Technology International Conference).

## Abstract

The rapid advancement of Generative Adversarial Networks (GANs) continues to challenge digital media integrity, while purely spatial-domain forensic models remain sensitive to overfitting and weakly generalizable artifacts. To address this, we propose the Adaptive Spectral-Band Weighting (ASBW) layer, a lightweight frequency-domain module that applies the Discrete Fourier Transform (DFT) and a compact Multi-Layer Perceptron (MLP) to reweight discriminative spectral cues caused by GAN generation. We evaluate ASBW insertion at different positions across the ResNet-18 pipeline (after each convolutional block), and compare these placement strategies with the baseline CNN. Results on the real/fake face benchmark show that ASBW effectiveness is strongly position-dependent: the full configuration achieves the best performance (**93.12%**), while placing ASBW after later blocks (e.g., Position 3: **92.22%**) consistently improves over the baseline (**89.77%**). These findings highlight that frequency-aware amplification is most beneficial when integrated with suitable feature hierarchy depth, and provide practical guidance for architecture design in GAN image forensics.

## Framework Overview

![ASBW Architecture](architecture.png)

*Overview of the proposed Adaptive Spectral-Band Weighting (ASBW) layer. Input feature maps are transformed via 2D Discrete Fourier Transform Magnitude (DFTM) to extract discriminative frequency cues, passed through an MLP (FC) to learn band-wise spectral weights, and rescaled channel-wise to amplify GAN forensic artifacts.*

## Results

Across different placement positions within the ResNet-18 backbone on the real/fake face benchmark, the **ASBW Full** configuration achieves the highest accuracy of **93.12%** (+3.35% over the **89.77%** baseline), while single-stage insertion at deeper blocks such as **Position 3** (**92.22%**) and **Position 2** (**91.25%**) also yields consistent gains.

![ASBW position ablation results](result.png)

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{nguyen2026asbw,
    title      = {ASBW: A Frequency-Domain Analysis Approach for Distinguishing GAN-Generated Images from Real Images},
    author     = {Nguyen, Quang Huy and Pham, Van Huy},
    booktitle  = {Proceedings of the Digital Convergence in Economics, Society and Technology (DCEST) 2026 International Conference},
    year       = {2026},
    pages      = {95-105},
    isbn       = {978-604-346-546-4}
}
```

> Q. H. Nguyen and V. H. Pham, "ASBW: A Frequency-Domain Analysis Approach for Distinguishing GAN-Generated Images from Real Images," *Proceedings of the Digital Convergence in Economics, Society and Technology (DCEST) 2026 International Conference*, 2026, pp. 95–105, ISBN: 978-604-346-546-4.

## Contact

- **Van Huy Pham** (Corresponding Author): huy.phamvan@umt.edu.vn
- **Quang Huy Nguyen**: nguyenquanghuy.st@tdtu.edu.vn / nqhuy.aie@gmail.com

> Or you can create an issue in this GitHub repository.
