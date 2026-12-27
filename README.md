<div align="center">

# 🛡️ Adversarial Resilience for Digital Images

### Deep reinforcement learning, steganalysis and adversarial training against poison and evasion attacks

**Code, result logs and evaluation for the PhD thesis of Kainat Rizwan**<br>
National Textile University, Faisalabad, Pakistan

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Stable-Baselines3](https://img.shields.io/badge/RL-Stable--Baselines3%20PPO-0A7E8C)
![IBM ART](https://img.shields.io/badge/Attacks-IBM%20ART-052FAD)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Pro-F9AB00?logo=googlecolab&logoColor=white)
[![IEEE Access](https://img.shields.io/badge/IEEE%20Access-2025-00629B?logo=ieee&logoColor=white)](https://doi.org/10.1109/ACCESS.2025.3636942)

[Frameworks](#-the-three-frameworks) • [Results](#-key-results) • [Quick start](#-quick-start) • [Findings](#-what-the-experiments-show) • [Citation](#-citation)

</div>

---

## 📖 About

> **Thesis:** *Autonomous Detection and Resilience by Steganalysis with Deep Reinforcement Learning in Cybersecurity for Digital Images against Poison and Evasion Adversarial Attacks*

Image classifiers can be attacked in two ways. An attacker can **poison** the training data, or make tiny changes to an image so that the trained model is fooled (**evasion**). This repository contains three defence frameworks, one for each technical chapter of the thesis, and the full evaluation of each.

```mermaid
flowchart LR
    A[Digital images] --> B{Attack}
    B -->|Evasion| C[RNAF<br/>Chapter 4]
    B -->|Poisoning| D[RDAPAA<br/>Chapter 5]
    B -->|Evasion, CNN and transformer| E[RDAEAA<br/>Chapter 6]
    P((PPO agent)) -.-> C
    P -.-> D
    P -.-> E
    C --> R[Evaluation with<br/>controls and ablations]
    D --> R
    E --> R
```

## 🧩 The three frameworks

| Framework | Defends against | How it works | Notebook |
|:--|:--|:--|:-:|
| **RNAF**<br>ResilienceNet Adversarial Framework | Evasion | Adversarial training with a PPO-controlled share of attacked images, and a steganalysis (SRM) detector with a PPO-set threshold | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DrKainatRizwan/phd-thesis-code/blob/main/RNAF_Chapter4_with_results.ipynb) |
| **RDAPAA**<br>Resilience Defense Algorithm for Poison Adversarial Attacks | Backdoor poisoning | Label check of the training images, then a PPO agent that chooses the training action of each epoch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DrKainatRizwan/phd-thesis-code/blob/main/RDAPAA_Chapter5_Reimplementation.ipynb) |
| **RDAEAA**<br>Resilience Defense Algorithm for Evasion Adversarial Attacks | Evasion | PPO-scheduled adversarial training, compared on a CNN and a vision transformer | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DrKainatRizwan/phd-thesis-code/blob/main/RDAEAA_Chapter6_Reimplementation.ipynb) |

## 📊 Key results

### RNAF: accuracy under white-box attack

CIFAR-10, WideResNet-94-16, 1,000 test images, accuracy in %.

| Model | Clean | FGSM 4/255 | PGD-20 4/255 | FGSM 8/255 | PGD-20 8/255 |
|:--|:-:|:-:|:-:|:-:|:-:|
| **RNAF** | **94.7** | **88.1** | **87.2** | **79.0** | **73.1** |
| Robust starting classifier, unchanged | 93.8 | 87.4 | 86.5 | 77.9 | 74.1 |

<p align="center"><img src="rnaf_results.png" width="620" alt="Accuracy under PGD-20 for attack budgets from 0 to 16/255. RNAF and its robust starting classifier stay close together, a classifier without a defence falls to 0."></p>

<sub>The chart shows 73.0 at 8/255. The table comes from a second training run with the same actions; the two runs differ by 0.1 points.</sub>

### RDAPAA: the backdoor is stopped

Imagenette subset, DeiT-Small, 10% poisoned training images, mean of three runs, in %.

| Model | Clean accuracy | Poison success rate (lower is better) |
|:--|:-:|:-:|
| No defence | 98.2 | 100.0 |
| **RDAPAA** | **97.7** | **0.1** |
| Label check only | 98.2 | 0.0 |

<p align="center"><img src="rdapaa_results.png" width="720" alt="Poison success rate of ten training methods. All methods with the label check are at or near 0, the poisoned methods without it are at or near 100."></p>

### RDAEAA: CNN and transformer under one threat model

CIFAR-10, white-box PGD-20, accuracy in %. The CNN values are the mean of two runs.

| Model | Test images | 4/255 | 8/255 |
|:--|:-:|:-:|:-:|
| No defence | 1,000 | 0.0 | 0.0 |
| **RDAEAA, CNN** (PreActResNet-18) | 1,000 | **75.1** | **57.6** |
| **RDAEAA, transformer** (XCiT-S12) | 1,000 | **77.0** | **55.4** |
| *Additional comparison, published weights:* | | | |
| Hybrid of XCiT-S12 and WideResNet-94-16 | 300 | 84.3 | 72.0 |
| WideResNet-94-16 alone | 300 | 85.7 | 76.3 |
| XCiT-S12 alone | 300 | 78.0 | 59.0 |

<p align="center"><img src="rdaeaa_results.png" width="720" alt="PGD-20 accuracy at 8/255 for a CNN and a transformer with five defences and without a defence."></p>

## 🚀 Quick start

**See the results in about a minute, without a GPU**

1. Press an **Open in Colab** badge above.
2. Choose **Runtime > Run all**.
3. The notebook reads its embedded logs and builds every table.

**Repeat the training on a GPU**

| Notebook | Switch to set to `True` | GPU |
|:--|:--|:--|
| RNAF | `RUN_EXPERIMENTS` | L4 or A100, at least 22 GB of memory |
| RDAPAA | `RUN_TRAINING` | T4 |
| RDAEAA | `RUN_TRAINING` | T4 |

Main packages: `adversarial-robustness-toolbox==1.20.1`, `stable-baselines3==2.9.2`, `timm==1.0.32`, `torchattacks==3.5.1`, `gymnasium`.

## 🔍 What the experiments show

- **Robust pre-training matters most.** RNAF and RDAEAA start from published robust classifiers, and most of their robustness comes from there.
- **The label check stops the poisoning attack.** It removed all poisoned images in the three runs with 10% poisoning.
- **PPO is integrated in all three frameworks.** The training agents of RNAF and RDAEAA tried all actions in their practice runs. The final policy of RNAF lowered the share of attacked images, and the policy of RDAEAA chose adversarial training with PGD in every segment. Fixed and random schedules gave similar robust accuracy (PGD-20 at 8/255: 73.1 to 73.2 against 73.0 for RNAF, 57.7 to 58.9 against 57.6 for the RDAEAA CNN).
- **The detector is tested against an informed attacker.** It is almost perfect if the attacker does not know it (F1 98 to 99.9%). An attacker who knows it can pass it.
- **The main experiments use natural images** (CIFAR-10 and Imagenette). Their results do not transfer directly to malware images.

## 🔬 Transparency

- Every notebook contains its code, its result logs and its tables in one file.
- This implementation dates from December 2026. It is not the code behind the earlier published values, and its results differ from them. The RNAF notebook shows both sets of values side by side.
- The experiments ran on Google Colab Pro: the controls and RDAPAA on an NVIDIA A100, and the PPO training of RNAF and RDAEAA and the detector, two-budget, joint-attack and black-box experiments of RNAF on an NVIDIA L4. The hybrid comparison ran on a CPU.

## 📚 Citation

```bibtex
@article{rizwan2025rnaf,
  author  = {Rizwan, K. and Habib, M. A. and Raza, S. and Ahmad, M.},
  title   = {{RNAF}: {ResilienceNet} Adversarial Framework Using Deep Reinforcement
             Learning for Adversarial Attacks on Digital Images},
  journal = {IEEE Access},
  volume  = {13},
  year    = {2025},
  doi     = {10.1109/ACCESS.2025.3636942}
}
```

## 🙏 Acknowledgements

This work builds on published models and tools: robust weights by Wang et al. (ICML 2023), Bartoldson et al. (ICML 2024), Gowal et al. (NeurIPS 2021) and Debenedetti et al. (2022), [RobustBench](https://robustbench.github.io/), the [IBM Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox), [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) and [timm](https://github.com/huggingface/pytorch-image-models). Full sources are listed in each notebook.

<div align="center">

**Kainat Rizwan** · PhD Computer Science · National Textile University, Faisalabad

</div>
