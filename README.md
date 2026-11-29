<div align="center">

<h1>D²SLAM 2.0</h1>

<h3>Aerial Swarm &amp; Planetary Visual-Inertial-GNSS SLAM on ROS 2</h3>

<p><strong>面向多机协同与行星/月面着陆的去中心化视觉-惯性-GNSS SLAM 与 VIO（ROS 2）</strong></p>

<p>
  <a href="https://www.soar-lab.org/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/institutions-dark.png">
      <img src="assets/institutions.png" alt="Nanjing University · SOARLAB" width="560">
    </picture>
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Open_Source_Late_2026-E8562A?style=flat-square" alt="Open Source Late 2026">
  <img src="https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=flat-square" alt="ROS 2 Jazzy">
  <img src="https://img.shields.io/badge/Planetary-Lunar_Powered_Descent_VIO-1F8EA3?style=flat-square" alt="Planetary & Lunar Landing VIO">
  <img src="https://img.shields.io/badge/Front--End-Native_TensorRT_%7C_CUDA-76B900?style=flat-square" alt="TensorRT CUDA">
  <a href="https://ieeexplore.ieee.org/document/10582478"><img src="https://img.shields.io/badge/IEEE_T--RO-2024-0F2F48?style=flat-square" alt="IEEE T-RO 2024"></a>
</p>

<p>
  <a href="#english">English</a> &nbsp;·&nbsp;
  <a href="#中文">中文简介</a> &nbsp;·&nbsp;
  <a href="#soarlab-space-open-source-stack">SOARLAB Space Open-Source Stack</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

</div>

<p align="center">
  <img src="assets/d2slam2-overview.png" alt="D2SLAM 2.0 System Architecture Overview for Aerial Swarms and Planetary Landing" width="920">
</p>

> **Coming Soon (Late 2026):** This repository is the official public release home for **D²SLAM 2.0**. Source code cleanup, documentation, Docker images, and benchmark scripts are currently being finalized for open-source release at the end of 2026. Star or watch this repository to be notified upon release.

---

<a id="english"></a>

## Overview

**D²SLAM 2.0** is the next-generation, ROS 2 release of **D²SLAM** (*Decentralized and Distributed Collaborative Visual-Inertial SLAM System for Aerial Swarm*, IEEE Transactions on Robotics, 2024), developed and maintained by **SOARLAB (Flying General Intelligence Lab), School of Intelligence Science and Technology, Nanjing University**.

Expanding beyond decentralized aerial swarms, D²SLAM 2.0 includes dedicated planetary-navigation optimizations for **high-altitude, map-free monocular powered-descent VIO** (such as lunar landing from 10 km altitude to touchdown), alongside native ROS 2 Jazzy swarm communication, tightly-coupled GNSS-VIO, high-altitude downward EIS, and a native TensorRT GPU front-end.

### Key Upgrades in 2.0

- **Planetary & Lunar Powered-Descent Navigation:** Purpose-built for kilometer-scale descent over curved planetary bodies without ground tracking, pre-built maps, or loop closure:
  - **Central-Body Gravity & Rotation:** Replaces flat-ground constant gravity with central-body spherical gravity and planetary rotation (Coriolis / lunar spin) over >100 km descent tracks.
  - **Star-Tracker Attitude & Optional Radar Velocity Fusion:** Tightly couples star-tracker attitude (`StarTrackerFactor`) with a 3-DoF alignment state absorbing star-tracker-to-IMU mounting residuals, initial onboard navigation velocity priors, and optional Doppler radar/LiDAR velocity factors.
  - **High-Altitude Initialization & Numerical Conditioning:** Combines gyro/star-tracker-assisted initialization, nadir-angle feature gating, velocity-mode coordinate marginalization (preventing double-precision cancellation on industrial and navigation-grade IMUs), and online camera-IMU extrinsic estimation with calibration priors (`ExtrinsicPriorFactor`).
  - **Lunar Landing Simulation Results (SOARSpaceLab, 8 trajectories, 10 km → touchdown, ~113 km track, realistic industrial MEMS IMU + star tracker + downward monocular camera):** Achieves **56 ± 16 m** touchdown position drift (<0.05% of ground track) and **0.02 m/s** touchdown velocity error, compared with **309 ± 39 m / 0.87 m/s** for star-tracker + pure INS under the same sensor error model (without external absolute fixes, initial orbit-determination offset is preserved and visual advantage concentrates at lower altitudes).
- **High-Altitude Downward Fisheye & GPU EIS:** Supports downward-looking monocular fisheye cameras with GPU-accelerated electronic image stabilization (EIS) virtual views, landmark-based ground-height estimation, altitude-adaptive keyframe selection, and height-aware loop filtering.
- **Native ROS 2 Jazzy (Ubuntu 24.04):** Full migration off ROS 1 and LCM. Inter-robot `/swarm` topics are engineered for lossy wireless broadcast—each message fits in a single network packet, receivers tolerate packet loss, and DDS multicast (CycloneDDS / FastDDS) avoids redundant transmissions.
- **Tightly-Coupled GNSS-Visual-Inertial Fusion:** Fuses raw GNSS pseudorange and Doppler measurements with receiver clock states, GNSS-VIO initialization, and PPS camera-receiver time synchronization in the sliding window (single-robot mode; verified on the GVINS benchmark against RTK without alignment).
- **Native TensorRT GPU Front-End & Faster Back-End:** SuperPoint / XFeat, NetVLAD, and optional LighterGlue run directly on native TensorRT (no ONNX Runtime / libtorch). A single per-frame GPU image upload feeds CLAHE, neural networks, LK optical flow, and FAST; dense outputs decode sparsely on-GPU (~5 MB → 155 KB/frame) on a dedicated CUDA stream. Deterministic feature selection and hot-path refactoring cut EuRoC estimator runtime from 37 ms to 25 ms/frame (CPU 51% → 40%) at matched accuracy.
- **Cross-Platform Docker & Evaluation Tooling:** Pre-configured Docker environments for x86_64 NVIDIA GPUs (CUDA 12.8), Jetson Orin/Thor (JetPack 7.2+), and CPU-only VIO boards, plus ROS 1 dataset conversion and single-/five-robot test suites.

---

<a id="中文"></a>

## 中文简介

**D²SLAM 2.0** 是南京大学智能科学与技术学院 **SOARLAB（飞行通用智能课题组）** 研发的新一代去中心化视觉-惯性-GNSS 协同 SLAM 与行星着陆 VIO 系统，承接并全面重构发表于 IEEE Transactions on Robotics (2024) 的 **$D^2$SLAM** 架构。

除面向无人机集群的近场相对估计（`D²VINS`）与远场分布式位姿图优化（`D²PGO`）外，D²SLAM 2.0 还针对**行星/月面动力下降着陆**等深空与高空场景进行了专项算法优化，在无地面测控、无先验地图、无回环的条件下支持公里级高度至触地的全程单目视觉-惯性自主导航。

### 2.0 核心升级

- **行星与月面动力下降专项优化**：面向弯曲天体表面、大跨度百公里级动力下降航迹进行底层重构：
  - **中心引力与天体自转建模**：将传统平地常重力假设升级为天体中心引力与自转科氏项建模，消除百公里航程中重力方向偏转带来的系统误差。
  - **星敏感器紧耦合与可选测速因子**：在滑动窗口内引入星敏感器姿态因子（`StarTrackerFactor`）及三自由度星敏-IMU 对准状态，并支持星上自主定轨速度先验与可选多普勒雷达/激光雷达测速因子。
  - **高空初始化、速度模态边缘化与在线安装角估计**：通过陀螺/星敏辅助初始化、天底角特征门限、速度模态坐标边缘化（解决高精度/工业级 IMU 下的双精度数值相消问题）以及带标定先验的相机-IMU 安装角在线估计（`ExtrinsicPriorFactor`），抑制高空弱视觉约束下的尺度漂移与安装角放大效应。
  - **月面着陆仿真验证（SOARSpaceLab，静海 8 条下降轨迹，10 km 高度至触地、航程约 113 km，真实器件级工业 MEMS IMU + 星敏 + 单目前下视相机，无地图无回环）**：在线安装角 VIO 触地位置漂移 **56 ± 16 m**（不足航程的 0.05%）、速度误差 **0.02 m/s**；同误差模型下星敏 + 纯惯导平均偏出 **309 ± 39 m / 0.87 m/s**（局限明确：无外部绝对位置量测时起点定轨偏差全程保留，1 km 以上高空视觉不优于纯惯导，优势集中在低空位置与速度收敛）。
- **高空下视鱼眼与 GPU 电子稳像（EIS）**：支持固定翼与高空平台下视单目鱼眼相机，基于 IMU 姿态在 GPU 端直接生成稳像虚拟视角，结合路标对地高度估计实现高度自适应关键帧选择与高度感知回环过滤。
- **全面迁移至 ROS 2 Jazzy（Ubuntu 24.04）**：移除全部 ROS 1 与 LCM 依赖；机间 `/swarm` 通信针对有损无线广播设计，单消息控制在单网络包内并原生容忍丢包，配合 CycloneDDS / FastDDS 组播降低带宽开销。
- **GNSS-视觉-惯性紧耦合**：在滑动窗口内直接融合原始 GNSS 伪距与多普勒观测，包含接收机钟差状态、GNSS-VIO 锚点/偏航初始化及基于 PPS 的相机-接收机时间同步（单机模式，已在 GVINS 数据集与 RTK 真值对比验证）。
- **原生 TensorRT GPU 前端与热路径提速**：SuperPoint / XFeat、NetVLAD 与可选 LighterGlue 全面迁移至原生 TensorRT（移除 ONNX Runtime 与 libtorch）；每帧图像单次上传 GPU 共享给直方图均衡、网络推理、LK 光流与 FAST，GPU 端稀疏解码（约 5 MB → 155 KB/帧）并在独立 CUDA 流异步执行；EuRoC 估计耗时由 37 ms 降至 25 ms/帧（CPU 占用 51% → 40%），特征选择具备确定性。
- **多平台容器与评测工具链**：提供 x86_64 NVIDIA GPU、Jetson Orin/Thor 与无 GPU 轻量 VIO 三类 Docker 构建环境，以及 ROS 1 数据集一键转换与单机/五机集群测试脚本。

> **开源计划**：代码整理、文档与容器镜像打包正在进行中，**预计于 2026 年底在本仓库正式开源**。欢迎 Star / Watch 关注发布动态。

### 全栈闭环架构（SOARLAB Space Open-Source Stack）

<p align="center">
  <img src="assets/space-stack-architecture-zh.png" alt="AI Agent 驱动的空间机器人全栈闭环架构图" width="920">
</p>

---

<a id="soarlab-space-open-source-stack"></a>

## SOARLAB Space Open-Source Stack (Late 2026)

<p align="center">
  <img src="assets/space-stack-architecture-en.png" alt="AI-Agent-Driven Space-Robot Stack Architecture (English)" width="920">
</p>

> Full stack overview page / 开源全景页: [**www.soar-lab.org/space-stack/**](https://www.soar-lab.org/space-stack/) · [**中文版**](https://www.soar-lab.org/zh/space-stack/)

| Pillar | Repository | Focus |
| --- | --- | --- |
| **Perception / 感知** | [**NJU-SOARLAB/D2SLAM2.0**](https://github.com/NJU-SOARLAB/D2SLAM2.0) | Aerial swarm collaborative SLAM & planetary/lunar powered-descent VIO on ROS 2 *(this repo)* |
| **Simulation / 仿真** | [**NJU-SOARLAB/SOARSpaceLab**](https://github.com/NJU-SOARLAB/SOARSpaceLab) | Space-robot orbital physics, dual-arm manipulation & VR teleoperation platform |
| **Mechanical Design / 机械设计构建** | [**NJU-SOARLAB/SOARWorkBench**](https://github.com/NJU-SOARLAB/SOARWorkBench) | Agent-oriented parametric CAD & mechanical design workbench for complex robots |

---

<a id="citation"></a>

## Citation

If D²SLAM helps your research, please cite the original IEEE T-RO paper:

```bibtex
@ARTICLE{10582478,
  author  = {Xu, Hao and Liu, Peize and Chen, Xinyi and Shen, Shaojie},
  journal = {IEEE Transactions on Robotics},
  title   = {{$D^{2}$SLAM}: Decentralized and Distributed Collaborative Visual-Inertial SLAM System for Aerial Swarm},
  year    = {2024},
  volume  = {40},
  pages   = {3445--3464},
  doi     = {10.1109/TRO.2024.3422003}
}
```

## Contact

- Lab Website: [https://www.soar-lab.org/](https://www.soar-lab.org/)
- Organization: SOARLAB, School of Intelligence Science and Technology, Nanjing University
