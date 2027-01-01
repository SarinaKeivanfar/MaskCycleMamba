# MaskCycleMamba

**MaskCycleMamba: Cycle-Consistent Unpaired Shadow Removal with a Pretrained Hybrid Mamba-Transformer Generator**

MaskCycleMamba is an unpaired shadow-removal framework combining a pretrained MambaVision-S encoder, a U-Net-style decoder with learned gated skip connections, and a lit-region perceptual loss.

## Authors

Sarina Keivanfar, Adib Nikjou, Mohammad Sadegh Helfroush, and Habibollah Danyali  
Shiraz University of Technology

## Requirements

- Linux
- Python: `<PYTHON_VERSION>`
- PyTorch: `<PYTORCH_VERSION>`
- CUDA: `<CUDA_VERSION>`
- `mamba-ssm`: `<MAMBA_SSM_VERSION>`
- `causal-conv1d`: `<CAUSAL_CONV1D_VERSION>`
- NVIDIA GPU

Replace the version placeholders with the versions used in your environment.

## Installation

```bash
git clone https://github.com/SarinaKeivanfar/MaskCycleMamba.git
cd MaskCycleMamba

# Install the dependencies listed in requirements.txt.
pip install -r requirements.txt
```

## Datasets

- **ISTD:** [Download](https://drive.google.com/file/d/1I0qw-65KBA6np8vIZzO6oeiOvcDBttAY/view) · [Authors' repository](https://github.com/DeepInsight-PCALab/ST-CGAN)
- **SRD:** [Training set](https://drive.google.com/file/d/1W8vBRJYDG9imMgr9I2XaA13tlFIEHOjS/view) · [Test set](https://drive.google.com/file/d/1GTi4BmQ0SJ7diDMmf-b7x2VismmXtfTo/view)

## Training

Training uses the unpaired shadow and shadow-free images from the ISTD training split.

```bash
# TODO: Replace the placeholders with the training script and its arguments.
python <training_script>.py <training_arguments>
```

## Evaluation

Run inference with the trained shadow-removal generator on the ISTD or SRD test images.

```bash
# TODO: Replace the placeholders with the evaluation script and its arguments.
python <evaluation_script>.py <checkpoint_path> <input_directory> <output_directory>
```

## Conference

Submitted to the [35th International Conference on Electrical Engineering (ICEE 2027)](https://iceeconf.ir/2027).

## Acknowledgements

We thank the authors of [Mask-ShadowGAN](https://github.com/xw-hu/Mask-ShadowGAN) for making their codebase publicly available, which served as the starting point for our implementation.
