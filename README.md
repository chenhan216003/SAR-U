# SAR-U# SAR-UW: Segmentation-Assessment-Reconstruction Framework for Underwater Target-Specific 3D Reconstruction
[![Paper](https://img.shields.io/badge/Paper-Under%20Review-orange)](https://arxiv.org/abs/xxxx.xxxxx)  
*(Replace with actual arXiv/Journal link once available; remove if not submitted)*


## Overview
SAR-UW is a closed-loop optimization framework tailored for high-fidelity 3D reconstruction of underwater targets (e.g., shipwrecks, subsea structures). It addresses two critical bottlenecks in underwater vision:  
1. **Cascading segmentation-reconstruction errors** (common in traditional one-way pipelines)  
2. **Optical degradation** (light scattering/absorption in turbid/low-light water)  

By integrating three core modules—*Geometry-Consistency Iterative Optimization (GCIO)*, *Hierarchical Adaptive Assessment Optimization (HAAO)*, and *Physics-Enhanced Underwater Reconstruction (PEUR)*—SAR-UW achieves **millimeter-level geometric accuracy** even under dynamic occlusions and harsh aquatic conditions.

## Experimental Results
### 1. Dataset Details
Experiments use a **synthetic underwater dataset** built with Blender 3.6:  
- 6 hull CAD models: Yacht, Tugboat, Passenger Ship, Destroyer, Battleship, Cargo Ship  
- 2 illumination conditions:  
  - Well-lit: 700–1000 lux  
  - Dimly-lit: 0–50 lux  
- 200 frames/scene (2K resolution: 1920×1080); split into 160 (train) / 40 (test)  
- Annotations: 5 manually labeled frames/scene for few-shot segmentation  
- Dynamic occluders: 5–8 animated fishes (random trajectories) + wavelength-dependent light attenuation  


### 2. Quantitative Performance
#### Reconstruction Accuracy & Efficiency (vs. SOTA Baselines)
| Method       | Well-Lit CD (mm) | Dimly-Lit CD (mm) | Training Time (min) |
|--------------|------------------|-------------------|----------------------|
| 2DGS [26]    | 4.04 ± 0.05      | 4.91 ± 0.08       | 23                   |
| 3DGS [19]    | 4.04 ± 0.06      | 4.91 ± 0.07       | 16                   |
| GSDF [27]    | 4.00 ± 0.04      | 4.87 ± 0.06       | 52                   |
| PGSR [28]    | 3.87 ± 0.08      | 4.73 ± 0.09       | 30                   |
| **SAR-UW**   | 3.45 ± 0.06      | 4.16 ± 0.07       | 25                   |

*CD = Chamfer Distance (lower = better geometric accuracy); tested on NVIDIA A6000 (48 GB).*

#### Rendering Quality Metrics
| Method       | Well-Lit Env. |          |          | Dimly-Lit Env. |          |          |
|--------------|---------------|----------|----------|----------------|----------|----------|
|              | PSNR (dB)     | SSIM     | LPIPS    | PSNR (dB)      | SSIM     | LPIPS    |
| 2DGS [26]    | 26.23         | 0.971    | 0.062    | 27.15          | 0.965    | 0.085    |
| 3DGS [19]    | 26.31         | 0.972    | 0.060    | 27.22          | 0.966    | 0.083    |
| GSDF [27]    | 26.45         | 0.973    | 0.058    | 27.38          | 0.968    | 0.081    |
| PGSR [28]    | 26.70         | 0.975    | 0.055    | 27.65          | 0.970    | 0.078    |
| **SAR-UW**   | 27.75         | 0.983    | 0.057    | 30.10          | 0.981    | 0.079    |

*PSNR/SSIM: Higher = better (fidelity/structural preservation); LPIPS: Lower = better (perceptual similarity).*

#### Ablation Study (Core Module Impact)
| Model Configuration       | Well-Lit PSNR (dB) | Dimly-Lit PSNR (dB) | Key Improvement               |
|---------------------------|---------------------|----------------------|--------------------------------|
| Baseline (3DGS)           | 25.99               | 26.94                | -                              |
| + GCIO                    | 27.00               | 28.50                | Suppress error propagation     |
| + GCIO + DE (HAAO)        | 27.26               | 28.86                | Improve mask quality           |
| + GCIO + DE + PEUR (Full) | 27.75               | 30.10                | Compensate light scattering    |

*DE = Dual-Modal Evaluator (sub-module of HAAO).*


## Code Status
### Current Progress
- Core algorithm logic (GCIO/HAAO/PEUR) is finalized.  
- Dataset generation scripts (Blender) are under validation.  

### Future Updates (Coming Soon)
1. Full implementation of the SAR-UW framework (PyTorch/CUDA).  
2. Preprocessed dataset access (training/test splits + annotations).  
3. Training/test pipelines with parameter configurations.  
4. Visualization tools (mesh rendering, error heatmaps).  

Check back for updates or subscribe to this repo for notifications.


## Acknowledgements
This work is supported by the **National Natural Science Foundation of China** (Grants No. 62301107, 51979021).


## Contact
- Corresponding Author: Siyuan Liu (dmu.s.y.liu@gmail.com)  
- First Author: Han Chen (chenhan216003@gmail.com)
