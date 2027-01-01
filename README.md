# MaskCycleMamba

<div align="center">

### Cycle-Consistent Unpaired Shadow Removal with a Pretrained Hybrid Mamba-Transformer Generator

**Sarina Keivanfar · Adib Nikjou · Mohammad Sadegh Helfroush · Habibollah Danyali**

Shiraz University of Technology

<br>

[![Conference](https://img.shields.io/badge/ICEE-2027-blue)](https://iceeconf.ir/2027)
[![Backbone](https://img.shields.io/badge/Backbone-MambaVision--S-6f42c1)](https://github.com/NVlabs/MambaVision)

</div>

---

## Overview

MaskCycleMamba is an unpaired, mask-guided framework for shadow removal. It employs an ImageNet-pretrained MambaVision-S encoder and a U-Net-style decoder with learned gated skip connections. The framework follows a cycle-consistent training strategy and incorporates a lit-region perceptual constraint.

## Qualitative Results

<div align="center">
  <img src="assets/qualitative_results.png"
       alt="Qualitative shadow removal comparisons"
       width="100%">
</div>

## Quantitative Results

<div align="center">
  <img src="assets/results_istd.png"
       alt="Quantitative evaluation on the ISTD dataset"
       width="95%">
</div>

## Network Architecture

### Overall Architecture

<div align="center">
  <img src="assets/overall_architecture.png"
       alt="Overall architecture of MaskCycleMamba"
       width="100%">
</div>

### Subnetwork Architectures

<table width="100%">
  <tr>
    <td width="65%" align="center" valign="middle">
      <strong>Shadow-Removal Generator</strong>
      <br><br>
      <img src="assets/removal_generator.png"
           alt="Shadow-removal generator architecture"
           width="100%">
    </td>
    <td width="35%" align="center" valign="middle">
      <strong>Learned Skip Gate</strong>
      <br><br>
      <img src="assets/learned_skip_gate.png"
           alt="Learned skip gate architecture"
           width="65%">
      <br><br>
      <strong>Shadow-Synthesis Generator</strong>
      <br><br>
      <img src="assets/synthesis_generator.png"
           alt="Shadow-synthesis generator architecture"
           width="100%">
    </td>
  </tr>
</table>

---

## Installation

### Requirements

- Linux
- NVIDIA GPU
- Python `<PYTHON_VERSION>`
- PyTorch `<PYTORCH_VERSION>`
- CUDA `<CUDA_VERSION>`
- `mamba-ssm` `<MAMBA_SSM_VERSION>`
- `causal-conv1d` `<CAUSAL_CONV1D_VERSION>`

### Setup

```bash
git clone https://github.com/SarinaKeivanfar/MaskCycleMamba.git
cd MaskCycleMamba
pip install -r requirements.txt
```

## Datasets

The experiments use the following shadow-removal datasets:

| Dataset | Resources |
|:---|:---|
| **ISTD** | [Download dataset](https://drive.google.com/file/d/1I0qw-65KBA6np8vIZzO6oeiOvcDBttAY/view) · [Original repository](https://github.com/DeepInsight-PCALab/ST-CGAN) |
| **SRD** | [Training set](https://drive.google.com/file/d/1W8vBRJYDG9imMgr9I2XaA13tlFIEHOjS/view) · [Test set](https://drive.google.com/file/d/1GTi4BmQ0SJ7diDMmf-b7x2VismmXtfTo/view) |

## Training

```bash
# Training command
python <training_script>.py <training_arguments>
```

## Evaluation

```bash
# Evaluation command
python <evaluation_script>.py <checkpoint_path> <input_directory> <output_directory>
```

---

## Acknowledgements

This implementation builds upon the publicly available [Mask-ShadowGAN](https://github.com/xw-hu/Mask-ShadowGAN) codebase. We thank its authors for releasing their implementation.

The removal generator uses the [MambaVision](https://github.com/NVlabs/MambaVision) backbone.

---

<div align="center">
  <sub>Submitted to the <a href="https://iceeconf.ir/2027">35th International Conference on Electrical Engineering (ICEE 2027)</a>.</sub>
</div>
