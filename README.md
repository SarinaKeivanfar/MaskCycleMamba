<div align="center">

# MaskCycleMamba

### Cycle-Consistent Unpaired Shadow Removal with a Pretrained Hybrid Mamba-Transformer Generator

**Sarina Keivanfar · Adib Nikjou · Mohammad Sadegh Helfroush · Habibollah Danyali**  
Shiraz University of Technology

[![Conference](https://img.shields.io/badge/ICEE-2027-blue)](https://iceeconf.ir/2027)
[![Backbone](https://img.shields.io/badge/Backbone-MambaVision--S-6f42c1)](https://github.com/NVlabs/MambaVision)

</div>

---

## Overview

MaskCycleMamba is an unpaired, mask-guided framework for shadow removal. The removal generator uses an ImageNet-pretrained MambaVision-S encoder and a U-Net-style decoder with learned gated skip connections. Training follows a cycle-consistent framework with a lit-region perceptual constraint.

## Qualitative Results

<div align="center">
  <img src="assets/qualitative_results.png" alt="Qualitative comparison of shadow-removal results" width="100%">
</div>

## Quantitative Results

**ISTD — Main comparison**

<div align="center">
  <img src="assets/results_istd.png" alt="Quantitative comparison on ISTD" width="95%">
</div>

**ISTD — Ablation study**

<div align="center">
  <img src="assets/results_ablation.png" alt="Ablation study on ISTD" width="95%">
</div>

**SRD — Cross-dataset evaluation**

<div align="center">
  <img src="assets/results_srd.png" alt="Cross-dataset evaluation on SRD" width="95%">
</div>

## Network Architecture

<div align="center">
  <img src="assets/overall_architecture.png" alt="Overall MaskCycleMamba architecture" width="100%">
</div>

### Subnetworks

<table>
  <tr>
    <td align="center" valign="top"><b>Shadow-Removal Generator</b><br><img src="assets/removal_generator.png" alt="Shadow-removal generator" width="100%"></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top"><b>Shadow-Synthesis Generator</b><br><img src="assets/synthesis_generator.png" alt="Shadow-synthesis generator" width="100%"></td>
    <td align="center" valign="top"><b>Learned Skip Gate</b><br><img src="assets/learned_skip_gate.png" alt="Learned skip gate" width="100%"></td>
  </tr>
</table>
---

## Installation

### Requirements

- Linux
- NVIDIA GPU
- Python: `<PYTHON_VERSION>`
- PyTorch: `<PYTORCH_VERSION>`
- CUDA: `<CUDA_VERSION>`
- `mamba-ssm`: `<MAMBA_SSM_VERSION>`
- `causal-conv1d`: `<CAUSAL_CONV1D_VERSION>`

Replace the version placeholders with the versions used in your environment.

### Setup

```bash
git clone https://github.com/SarinaKeivanfar/MaskCycleMamba.git
cd MaskCycleMamba
pip install -r requirements.txt
```

## Datasets

- **ISTD:** [Download dataset](https://drive.google.com/file/d/1I0qw-65KBA6np8vIZzO6oeiOvcDBttAY/view) · [Original repository](https://github.com/DeepInsight-PCALab/ST-CGAN)
- **SRD:** [Training set](https://drive.google.com/file/d/1W8vBRJYDG9imMgr9I2XaA13tlFIEHOjS/view) · [Test set](https://drive.google.com/file/d/1GTi4BmQ0SJ7diDMmf-b7x2VismmXtfTo/view)

## Training

```bash
# TODO: Add the training command.
python <training_script>.py <training_arguments>
```

## Evaluation

```bash
# TODO: Add the evaluation command.
python <evaluation_script>.py <checkpoint_path> <input_directory> <output_directory>
```

## Acknowledgements

This implementation builds upon the publicly available [Mask-ShadowGAN](https://github.com/xw-hu/Mask-ShadowGAN) codebase. We thank its authors for releasing their code. The removal generator uses the [MambaVision](https://github.com/NVlabs/MambaVision) backbone.

---

<div align="center">
  <sub>Submitted to the <a href="https://iceeconf.ir/2027">35th International Conference on Electrical Engineering (ICEE 2027)</a>.</sub>
</div>
