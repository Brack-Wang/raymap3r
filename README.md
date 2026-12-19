<div align="center">

# RayMap3R: Inference-Time RayMap for Dynamic 3D Reconstruction

Feiran Wang · Zezhou Shang · Gaowen Liu · Yan Yan

**[ECCV 2026](https://doi.org/10.1007/978-3-032-37135-5_12) · [arXiv:2603.20588](https://arxiv.org/abs/2603.20588)**

[![Project Page](https://img.shields.io/badge/Project-Page-green)](https://raymap3r.github.io/)
[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b)](https://arxiv.org/pdf/2603.20588)

</div>

**RayMap3R** is the official implementation of our method for **online 3D reconstruction of dynamic scenes from monocular video**. It estimates camera poses, depth and a fused point cloud from RGB frames. When people walk through the scene, it reduces their influence on camera tracking using a frozen CUT3R checkpoint, without retraining or an external segmentation network.

[Run on a video](#run-inference) · [Compare camera trajectories](#camera-trajectory-error) · [Cite the paper](#citation)

<div align="center">
<img src="asset/teaser.png" alt="Camera trajectories and point clouds on a dynamic sequence" width="90%">
</div>

## When to use RayMap3R

**Does a moving foreground make your camera trajectory drift?** Compare RayMap3R with CUT3R and TTT3R when the goal is to recover camera motion and scene geometry. The model compares depth predicted with RGB and camera rays to depth predicted from rays alone. Where the two disagree, the model can reduce how much the current observation changes its memory. The output contains camera poses and scene points. Tracking the trajectory of each moving person is a separate task.

**Does scale jump after a memory reset?** The method in the paper reconstructs a shared frame on both sides of each reset. A [Sim(3) alignment](https://arxiv.org/html/2603.20588v1#S3.SS4) transfers scale, rotation and translation to the new segment. This keeps segments in a common coordinate system. State-aware smoothing further stabilizes camera motion.

**中文简介**　用单目视频做流式三维重建时，行人经过可能引起相机轨迹漂移。RayMap3R 利用同一模型两次深度预测的差异，降低动态区域对记忆更新的影响，无需重新训练或外部分割模型。长视频中，系统用重置前后重复的一帧对齐两段点云的尺度和位姿。

---

## Static-Scene Bias

<div align="center">
<img src="asset/raymap_compare.png" width="85%">
</div>

<p align="center">The RayMap branch reconstructs primarily static structure, while the main branch captures the full scene including dynamic objects. Their per-pixel depth discrepancy aligns well with the ground-truth dynamic mask.</p>

<div align="center">
<img src="asset/illustrate.png" width="85%">
</div>

<p align="center"><b>Left:</b> Dual-branch contrast reveals dynamic regions. <b>Right:</b> Dynamic mask IoU vs. ground-truth dynamic ratio across 108 sequences (Spearman ρ = 0.77).</p>

---

## Method

<div align="center">
<img src="asset/pipeline.png" width="90%">
</div>

<p align="center"><b>Pipeline Overview.</b> At each timestep, the main branch predicts depth and pose from image + RayMap features, while the RayMap branch queries the same frozen state using only camera-ray tokens. The depth discrepancy is projected onto state tokens via cross-attention to form staticness weights, which gate memory updates.</p>

---

## Results

### Camera trajectory error

Absolute trajectory error (ATE, lower is better) for three online methods. The values come from [Table 2 of the paper](https://arxiv.org/html/2603.20588v1#S4.T2). The final row measures the complete system.

| Method | Sintel | TUM-dyn | ScanNet |
|:---|---:|---:|---:|
| CUT3R | 0.208 | 0.031 | 0.098 |
| TTT3R | 0.210 | 0.019 | 0.065 |
| **RayMap3R** | **0.166** | **0.018** | **0.064** |

[Download these results as CSV](results/camera-ate.csv)

### Qualitative Comparison

<div align="center">
<img src="asset/qualitative.png" width="90%">
</div>

<p align="center">Comparison with CUT3R and TTT3R on dynamic DAVIS sequences. RayMap3R produces more coherent point clouds with fewer ghosting artifacts and reduced camera drift.</p>


---

## Getting Started

### Installation

```bash
git clone https://github.com/Brack-Wang/raymap3r.git
cd raymap3r

# create an environment (Python 3.10, CUDA 12.1 tested)
conda create -n raymap3r python=3.10 -y
conda activate raymap3r

# install PyTorch matching your CUDA, then the rest
pip install torch==2.1.1 torchvision==0.16.1 --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt

# build the CroCo v2 RoPE CUDA extension (one time)
cd src/croco/models/curope && python setup.py build_ext --inplace && cd -
```

### Weights

RayMap3R is **training-free** and reuses the public CUT3R checkpoint. Download
`cut3r_512_dpt_4_64.pth` from [CUT3R](https://github.com/CUT3R/CUT3R) and place it
under `weights/`.

### Run inference

For a quick check, run the first 30 frames from a directory.

```bash
python infer.py \
    --frames_dir /path/to/frames \
    --weights weights/cut3r_512_dpt_4_64.pth \
    --output_dir ./output \
    --size 512
```

For a video file, set `--num_frames 0` to lift the default 30-frame limit in the [inference script](infer.py). For a quick test, start with a short clip.

```bash
python infer.py --video input.mp4 --weights weights/cut3r_512_dpt_4_64.pth \
    --num_frames 0 --output_dir ./output-video
```

Inspect `poses_c2w.npy` for camera-to-world matrices, `trajectory.txt` for frame indices and translations, and `pointcloud.ply` for the fused geometry.

**Long-video runs.** In the [June 29 release](https://github.com/Brack-Wang/raymap3r/tree/3be79cd660ddf548cb2b6fcda85ddf197baba707), `--reset_interval` controls the input reset flags (default 50 frames). The [model](https://github.com/Brack-Wang/raymap3r/blob/3be79cd660ddf548cb2b6fcda85ddf197baba707/src/dust3r/model.py#L1980-L2017) also triggers alignment at positive frame indices divisible by 100, counting from zero. Check stderr for `reset-ICP` warnings before evaluating a long trajectory. A `reset-ICP apply` warning means the pose correction failed for that frame.

Pass a directory of RGB frames (sorted lexicographically) to `--frames_dir`, or a
video file to `--video`. Outputs (per-frame depth / confidence / color, camera
intrinsics & poses, the camera trajectory, and a fused world point cloud `.ply`)
are written to `--output_dir`. The run is headless (no viewer required).

During a short warm-up, RayMap3R measures camera rotation per
sequence and selects the per-frame update rule and state-aware smoothing accordingly,
then applies the dual-branch staticness gate (Sec. 3). No flags are needed.

---

## Citation

If you use RayMap3R in your research, please cite the [ECCV 2026 paper](https://doi.org/10.1007/978-3-032-37135-5_12).

```bibtex
@inproceedings{wang2026raymap3r,
  title={{RayMap3R}: Inference-Time {RayMap} for Dynamic {3D} Reconstruction},
  author={Wang, Feiran and Shang, Zezhou and Liu, Gaowen and Yan, Yan},
  booktitle={Computer Vision -- ECCV 2026},
  series={Lecture Notes in Computer Science},
  volume={17072},
  pages={210--227},
  publisher={Springer Nature Switzerland},
  year={2026},
  doi={10.1007/978-3-032-37135-5_12},
  eprint={2603.20588},
  archivePrefix={arXiv},
  url={https://doi.org/10.1007/978-3-032-37135-5_12}
}
```

---

If this repository helps your research, a GitHub star is always appreciated.

## Acknowledgements

We thank the authors of [CUT3R](https://github.com/CUT3R/CUT3R), [TTT3R](https://github.com/rover-xingyu/TTT3R) and [DUST3R](https://github.com/naver/dust3r) for their excellent work.

## License

This project is released under the [MIT License](LICENSE).
