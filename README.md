# IGF-joint
The IGF-joint method presents a transformative paradigm for spatial joint design by integrating Topology Optimization (TO), Generative Adversarial Networks (GAN), and Reverse Engineering (RE).

Code and Data Availability

The source code and datasets for this project are currently being organized and will be uploaded shortly. Please stay tuned for updates.

# IGF-joint: Intelligent Generation Framework for Spatial Joint Design

[![DOI](https://img.shields.io/badge/DOI-10.xxxx/xxxxxx-blue)](https://doi.org/10.xxxx/xxxxxx)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)](https://www.tensorflow.org/)

## 📖 Overview

The **IGF-joint** (Intelligent Generative Framework for Joints) method presents a transformative paradigm for spatial joint design by integrating **Topology Optimization (TO)** , **Generative Adversarial Networks (GAN)** , and **Reverse Engineering (RE)** .

This framework enables the autonomous generation of high-performance bifurcated column joint configurations through a three-stage pipeline:

1. **Dataset Construction** — High-fidelity topology-optimized datasets (350 core designs → 4,200 augmented samples via rotation)
2. **Intelligent Generation** — 3D GAN-based generative model trained to learn latent topological distributions
3. **Solid Reconstruction** — Automated voxel-to-NURBS conversion through reverse engineering

The method was validated on the bifurcated column joints of the **Dalian Jinzhou Bay International Airport** , achieving simultaneous improvements in lightweighting (7.55% mass reduction), stiffness (34.71% displacement reduction), and stress distribution.

---

## 🏗️ Framework Overview

The complete workflow of the IGF-joint framework is illustrated below:

<img src="f5.jpg" alt="IGF-joint Framework Workflow" width="800">

*Figure 1: Technical roadmap of the proposed IGF-joint method, illustrating the integration of topology optimization, GAN-based generation, and reverse engineering.*

---

## 📊 Training Process

The adversarial training dynamics between the generator and discriminator networks progressively converge toward a Nash equilibrium, enabling IGF-joint to effectively capture the essential topological characteristics of bifurcated column joints.

<img src="f11.jpg" alt="Training Loss Curves" width="600">

*Figure 2: Evolutionary loss curves during the adversarial training process (generator and discriminator losses over 500 epochs).*

---

## 🎯 Generated Designs

### 45 Bifurcated Column Joint Designs

A representative set of 45 generated designs that passed the integrity screening process:

<img src="40.jpg" alt="45 Generated Joint Designs" width="800">

*Figure 3: Overview of 45 intelligently generated bifurcated column joint designs.*

### Representative STL Models

The top two ranked schemes are available as STL files for direct 3D printing or visualization:

| Scheme | Description | Download |
|:---:|:---|:---:|
| **Scheme No.1** | Top-ranked design with optimal comprehensive performance | [`01.stl`](01.stl) |
| **Scheme No.2** | Second-ranked design with balanced mechanical properties | [`02.stl`](02.stl) |

---

## 📁 Repository Structure
The dataset is one of the core resources of the project, and the enhanced version of the dataset can be downloaded using the link below:https://drive.google.com/drive/folders/1bkKwoAZ7giOfhT32xCwKwZvA-Oat0vvJ?usp=drive_link
