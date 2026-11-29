<div align="center">

<h1>D²SLAM 2.0</h1>

<h3>Decentralized and Distributed Collaborative Visual-Inertial-GNSS SLAM on ROS 2</h3>

<p><strong>面向多机器人集群的去中心化分布式视觉-惯性-GNSS 协同 SLAM（ROS 2）</strong></p>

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
  <img src="https://img.shields.io/badge/Front--End-Native_TensorRT_%7C_CUDA-76B900?style=flat-square" alt="TensorRT CUDA">
  <a href="https://ieeexplore.ieee.org/document/10582478"><img src="https://img.shields.io/badge/IEEE_T--RO-2024-1F8EA3?style=flat-square" alt="IEEE T-RO 2024"></a>
  <a href="https://www.soar-lab.org/"><img src="https://img.shields.io/badge/Lab-SOARLAB@NJU-0F2F48?style=flat-square" alt="SOARLAB"></a>
</p>

<p>
  <a href="#english">English</a> &nbsp;·&nbsp;
  <a href="#中文">中文简介</a> &nbsp;·&nbsp;
  <a href="#soarlab-space-open-source-stack">SOARLAB Space Open-Source Stack</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

</div>

<p align="center">
  <img src="assets/d2slam2-overview.png" alt="D2SLAM 2.0 System Architecture Overview" width="920">
</p>

> **Coming Soon (Late 2026):** This repository is the official public release home for **D²SLAM 2.0**. Source code cleanup, documentation, Docker images, and benchmark scripts are currently being finalized for open-source release at the end of 2026. Star or watch this repository to be notified upon release.

---

<a id="english"></a>

## Overview

**D²SLAM 2.0** is the next-generation, ROS 2 release of **D²SLAM** (*Decentralized and Distributed Collaborative Visual-Inertial SLAM System for Aerial Swarm*, IEEE Transactions on Robotics, 2024), developed and maintained by **SOARLAB (Flying General Intelligence Lab), School of Intelligence Science and Technology, Nanjing University**.

Built for both single-robot autonomy and multi-robot aerial swarms, D²SLAM 2.0 provides high-accuracy near-field relative state estimation (`D²VINS`) alongside globally consistent far-field distributed pose graph optimization (`D²PGO`).

### Key Upgrades in 2.0

- **Native ROS 2 Jazzy (Ubuntu 24.04):** Full migration off ROS 1 and LCM. Inter-robot `/swarm` topics are engineered for lossy wireless broadcast—each message fits in a single network packet, receivers tolerate packet loss, and DDS multicast (CycloneDDS / FastDDS) avoids redundant transmissions.
- **Tightly-Coupled GNSS-Visual-Inertial Fusion:** Fuses raw GNSS pseudorange and Doppler measurements with receiver clock states, GNSS-VIO initialization, and PPS camera-receiver time synchronization in the sliding window (single-robot mode; verified on the GVINS benchmark against RTK without alignment).
- **Native TensorRT GPU Front-End:** SuperPoint or XFeat, NetVLAD, and optional LighterGlue run directly on native TensorRT (removing ONNX Runtime and libtorch dependencies). A single GPU image upload per frame is shared across CLAHE, neural networks, LK optical-flow tracking, and FAST; dense outputs are decoded on the GPU into sparse features (~5 MB → 155 KB per frame) on a dedicated CUDA stream.
- **Faster & Deterministic Back-End:** Hot-path profiling and deterministic feature selection reduce EuRoC estimator runtime (37 ms → 25 ms/frame) and CPU utilization (51% → 40%) at matched accuracy.
- **Cross-Platform Docker & Evaluation Tooling:** Ready-to-build Docker images for x86_64 NVIDIA GPUs (CUDA 12.8), Jetson Orin/Thor (JetPack 7.2+), and CPU-only VIO boards, plus ROS 1 dataset conversion and single-/five-robot regression suites.

---

<a id="中文"></a>

## 中文简介

**D²SLAM 2.0** 是南京大学智能科学与技术学院 **SOARLAB（飞行通用智能课题组）** 面向多机协同与自主感知打造的新一代去中心化分布式协同 SLAM 系统，承接并全面重构发表于 IEEE Transactions on Robotics (2024) 的 **$D^2$SLAM** 架构。系统同时覆盖近场高精度相对位姿估计（`D²VINS`）与远场全局一致分布式位姿图优化（`D²PGO`），支持单机与集群无缝运行。

### 2.0 核心升级

- **全面迁移至 ROS 2 Jazzy（Ubuntu 24.04）**：移除全部 ROS 1 与 LCM 依赖；机间 `/swarm` 通信针对有损无线广播设计，单消息控制在单网络包内并原生容忍丢包，配合 CycloneDDS / FastDDS 组播降低带宽开销。
- **GNSS-视觉-惯性紧耦合**：在滑动窗口内直接融合原始 GNSS 伪距与多普勒观测，包含接收机钟差状态、GNSS-VIO 锚点/偏航初始化及基于 PPS 的相机-接收机时间同步（单机模式，已在 GVINS 公开数据集上与 RTK 真值对比验证）。
- **原生 TensorRT GPU 前端与性能优化**：SuperPoint / XFeat、NetVLAD 及可选 LighterGlue 全面迁移至原生 TensorRT（移除 ONNX Runtime 与 libtorch）；每帧图像仅上传 GPU 一次，由直方图均衡、神经网络、光流跟踪与 FAST 共享，密集输出在 GPU 端直接稀疏解码（约 5 MB → 155 KB/帧）并在独立 CUDA 流上异步执行。
- **更低开销与确定性特征选择**：完成跟踪器与估计器热路径重构，在 EuRoC 数据集同等精度下，估计耗时由 37 ms 降至 25 ms/帧，CPU 占用由 51% 降至 40%，重复运行结果具备确定性。
- **多平台容器与评测工具链**：提供 x86_64 NVIDIA GPU、Jetson Orin/Thor 与无 GPU 轻量 VIO 三类 Docker 构建环境，以及 ROS 1 数据集一键转换与单机/五机集群测试脚本。

> **开源计划**：代码整理、文档与容器镜像打包正在进行中，**预计于 2026 年底在本仓库正式开源**。欢迎 Star / Watch 关注发布动态。

---

<a id="soarlab-space-open-source-stack"></a>

## SOARLAB Space Open-Source Stack (Late 2026)

> Full stack overview page / 开源全景页: [**www.soar-lab.org/space-stack/**](https://www.soar-lab.org/space-stack/) · [**中文版**](https://www.soar-lab.org/zh/space-stack/)

| Pillar | Repository | Focus |
| --- | --- | --- |
| **Perception / 感知** | [**NJU-SOARLAB/D2SLAM2.0**](https://github.com/NJU-SOARLAB/D2SLAM2.0) | Decentralized collaborative visual-inertial-GNSS SLAM on ROS 2 *(this repo)* |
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
