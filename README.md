# Reactive Control for Discrete-Action Vision-Language Navigation

[![Paper](https://img.shields.io/badge/Paper-arXiv-red)](https://arxiv.org/abs/YOUR_ARXIV_ID)
[![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://YOUR_ORG.github.io/reactive-vln)
[![Models](https://img.shields.io/badge/Models-HuggingFace-yellow)](https://huggingface.co/YOUR_ORG/reactive-vln-controller)

> **Reactive Control for Discrete-Action Vision-Language Navigation: Bridging CoT-VLN Planners and Smooth Execution**  
> Lakmina Gamage, Vishwani Geeganage, B.H. Sudantha, Chinthaka Premachandra  
> *University of Moratuwa & Shibaura Institute of Technology*

[Project Page](https://YOUR_ORG.github.io/reactive-vln) | [Paper](https://arxiv.org/abs/YOUR_ARXIV_ID) | [Models](https://huggingface.co/YOUR_ORG/reactive-vln-controller)

## Overview

This repository contains the code and models for our work on reactive control for vision-language navigation. We address the planning-execution gap in discrete VLN systems by introducing a learned low-level controller that provides per-step reactive obstacle avoidance without modifying the frozen VLM planner.

### Key Results
- **100% collision-free navigation** on HM3D minival
- **95% task completion rate** vs 85% for raw VLM execution
- **144K parameter** compact CNN-based controller
- **Single-GPU training** via offline replay regime

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_ORG/reactive-vln.git
cd reactive-vln

# Create conda environment
conda create -n reactive-vln python=3.9
conda activate reactive-vln

# Install dependencies
pip install -r requirements.txt

# Install Habitat-sim
conda install habitat-sim -c conda-forge -c aihabitat
```

## Quick Start

### 1. Download Pretrained Models

```bash
# Download PPO controller checkpoint
python scripts/download_models.py --model ppo-controller

# Download FantasyVLN checkpoint (optional, can use from HuggingFace)
python scripts/download_models.py --model fantasyvln
```

### 2. Run Evaluation

```bash
# Evaluate PPO controller on HM3D minival
python eval.py \
  --controller ppo \
  --scenes hm3d_minival \
  --episodes 20 \
  --checkpoint checkpoints/ppo_controller.pth
```

### 3. Train Your Own Controller

```bash
# Phase 1: Collect VLM rollouts
python collect_rollouts.py \
  --planner fantasyvln \
  --scenes hm3d_minival \
  --num_episodes 20 \
  --output_dir data/rollouts

# Phase 2: Train PPO controller
python train_controller.py \
  --rollout_dir data/rollouts \
  --num_updates 1400 \
  --save_dir checkpoints/
```

## Project Structure

```
reactive-vln/
├── configs/              # Configuration files
├── src/
│   ├── controller/      # PPO controller implementation
│   ├── planner/         # VLM planner wrappers
│   ├── env/             # Habitat environment setup
│   └── utils/           # Utility functions
├── scripts/             # Training and evaluation scripts
├── checkpoints/         # Model checkpoints
└── data/               # Rollout data
```

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{gamage2026reactive,
  title={Reactive Control for Discrete-Action Vision-Language Navigation: Bridging CoT-VLN Planners and Smooth Execution},
  author={Gamage, Lakmina and Geeganage, Vishwani and Sudantha, B.H. and Premachandra, Chinthaka},
  booktitle={IEEE Conference},
  year={2026}
}
```

## Acknowledgements

- [FantasyVLN](https://github.com/acvlab/FantasyVLN) for the base VLM planner
- [Habitat-sim](https://github.com/facebookresearch/habitat-sim) for the simulation platform
- [HM3D](https://aihabitat.org/datasets/hm3d/) for the dataset

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
