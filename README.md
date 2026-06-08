# OpenArm Isaac Lab

[![IsaacSim](https://img.shields.io/badge/IsaacSim-5.1.0-silver.svg)](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/index.html)
[![Isaac Lab](https://img.shields.io/badge/IsaacLab-2.3.0-silver)](https://isaac-sim.github.io/IsaacLab)
[![Python](https://img.shields.io/badge/python-3.11-blue.svg)](https://docs.python.org/3/whatsnew/3.11.html)
[![Linux platform](https://img.shields.io/badge/platform-linux--64-orange.svg)](https://releases.ubuntu.com/22.04/)
[![License](https://img.shields.io/badge/license-Apache2.0-yellow.svg)](https://opensource.org/license/apache-2-0)

## Overview / 概述

This repository provides simulation and learning environments for the **OpenArm robotic platform**, built on **NVIDIA Isaac Sim** and **Isaac Lab**.
It enables research and development in **reinforcement learning (RL)**, **imitation learning (IL)**, **teleoperation**, and **sim-to-real transfer** for both **unimanual (single-arm)** and **bimanual (dual-arm)** robotic systems.

本仓库基于 **NVIDIA Isaac Sim** 和 **Isaac Lab**，为 **OpenArm 机器人平台** 提供仿真与学习环境。
支持**单臂**和**双臂**机器人在**强化学习 (RL)**、**模仿学习 (IL)**、**遥操作**和**仿真到真机迁移**方面的研究与开发。

### What this repo offers / 本仓库提供
- **Isaac Sim models** for OpenArm robots.
- **Isaac Lab training environments** for RL tasks (reach, lift a cube, open a drawer).
- **Imitation learning**, **teleoperation interfaces**, and **sim-to-sim / sim-to-real transfer pipelines** are currently under development and will be available soon.

- OpenArm 机器人的 **Isaac Sim 模型**
- 用于 RL 任务的 **Isaac Lab 训练环境**（到达目标、举起方块、打开抽屉）
- **模仿学习**、**遥操作接口**及**Sim2Sim / Sim2Real 迁移流程**正在开发中，即将发布

This repository has been tested with:
本仓库已在以下环境测试通过：
- **Ubuntu 22.04**
- **Isaac Sim v5.1.0**
- **Isaac Lab v2.3.0**
- **Python 3.11**

---

## Index / 目录
- [OpenArm Isaac Lab](#openarm-isaac-lab)
  - [Overview / 概述](#overview)
    - [What this repo offers / 本仓库提供](#what-this-repo-offers)
  - [Index / 目录](#index)
  - [Installation Guide / 安装指南](#installation-guide)
    - [(Option 1) Docker installation (linux only) / Docker 安装（仅 Linux）](#option-1-docker-installation-linux-only)
    - [(Option 2) Local installation / 本地安装](#option-2-local-installation)
  - [Reinforcement Learning (RL) / 强化学习](#reinforcement-learning-rl)
    - [Training Model / 训练模型](#training-model)
    - [Replay Trained Model / 回放训练模型](#replay-trained-model)
    - [Analyze logs / 分析日志](#analyze-logs)
  - [Sim2sim / 仿真到仿真](#sim2sim)
  - [Sim2Real Deployment using OpenArm / 基于 OpenArm 的仿真到真机部署](#sim2real-deployment-using-openarm)
  - [Related links / 相关链接](#related-links)
  - [License / 许可证](#license)
  - [Code of Conduct / 行为准则](#code-of-conduct)

## Installation Guide / 安装指南

### (Option 1) Docker installation (linux only) / Docker 安装（仅 Linux）

1. Pull the minimal Isaac Lab container / 拉取最小化 Isaac Lab 容器
```bash
docker pull nvcr.io/nvidia/isaac-lab:2.3.0
```

2. Create container / 创建容器
```bash
xhost +
docker run --name isaac-lab --entrypoint bash -it --gpus all --rm -e "ACCEPT_EULA=Y" --network=host \
   -e "PRIVACY_CONSENT=Y" \
   -e DISPLAY \
   -v $HOME/.Xauthority:/root/.Xauthority \
   -v ~/docker/isaac-sim/cache/kit:/isaac-sim/kit/cache:rw \
   -v ~/docker/isaac-sim/cache/ov:/root/.cache/ov:rw \
   -v ~/docker/isaac-sim/cache/pip:/root/.cache/pip:rw \
   -v ~/docker/isaac-sim/cache/glcache:/root/.cache/nvidia/GLCache:rw \
   -v ~/docker/isaac-sim/cache/computecache:/root/.nv/ComputeCache:rw \
   -v ~/docker/isaac-sim/logs:/root/.nvidia-omniverse/logs:rw \
   -v ~/docker/isaac-sim/data:/root/.local/share/ov/data:rw \
   -v ~/docker/isaac-sim/documents:/root/Documents:rw \
   nvcr.io/nvidia/isaac-lab:2.3.0
```

如果存在 ，就进入
docker exec -it isaac-lab bash
3. Clone git at your HOME directory / 在 HOME 目录下克隆仓库
```bash
cd /workspace
git clone git@github.com:enactic/openarm_isaac_lab.git
```

4. Install python package with / 安装 Python 包
```bash
cd openarm_isaac_lab
python -m pip install -e source/openarm
```

5. With this command, you can verify that OpenArm package has been properly installed and check all the environments where it can be executed. / 通过此命令验证 OpenArm 包是否安装成功，并查看所有可运行的环境。
```bash
python ./scripts/tools/list_envs.py
```

### (Option 2) Local installation / 本地安装

It is assumed that you have created a virtual environment named env_isaaclab using miniconda or anaconda and will be working within that environment.
假设您已使用 miniconda 或 anaconda 创建了名为 env_isaaclab 的虚拟环境，并将在此环境中工作。

1. Clone git at your HOME directory / 在 HOME 目录下克隆仓库
```bash
cd ~
git clone git@github.com:enactic/openarm_isaac_lab.git
```

2. Activate your virtual env which contains Isaac Lab package / 激活包含 Isaac Lab 包的虚拟环境
```bash
conda activate env_isaaclab
```

3. Install python package with / 安装 Python 包
```bash
cd openarm_isaac_lab
python -m pip install -e source/openarm
```

4. With this command, you can verify that OpenArm package has been properly installed and check all the environments where it can be executed. / 通过此命令验证 OpenArm 包是否安装成功，并查看所有可运行的环境。
```bash
python ./scripts/tools/list_envs.py
```

## Reinforcement Learning (RL) / 强化学习
You can run different tasks and policies. / 您可以运行不同的任务和策略。

Replace `<TASK_NAME>` and `<POLICY_NAME>` with one of the following available tasks: / 将 `<TASK_NAME>` 和 `<POLICY_NAME>` 替换为以下可用任务之一：

| Task Description / 任务描述        | Task Name / 任务名                      | Policy Name / 策略名                         | Demo / 演示                                |
| ----------------------- | ------------------------------ | ----------------------------------- | ------------------------------------ |
| Reach target position / 到达目标位置   | `Isaac-Reach-OpenArm-v0`       | `rsl_rl`, `rl_games`, `skrl`        | <img src="video/openarm-reach-demo.gif" width="400"/>          |
| Lift a cube / 举起方块             | `Isaac-Lift-Cube-OpenArm-v0`   | `rsl_rl`, `rl_games`, `skrl` | <img src="video/openarm-lift-demo.gif" width="400"/>           |
| Open a cabinet's drawer / 打开柜抽屉 | `Isaac-Open-Drawer-OpenArm-v0` | `rsl_rl`, `rl_games`, `skrl`        | <img src="video/openarm-drawer-demo.gif" width="400"/>         |
| Reach target position (Bimanual) / 到达目标位置（双臂）  | `Isaac-Reach-OpenArm-Bi-v0`    | `rsl_rl`, `rl_games`, `skrl`        | <img src="video/openarm-bi-reach-demo.gif" width="400"/>          |

### Training Model / 训练模型

```bash
python ./scripts/reinforcement_learning/<POLICY_NAME>/train.py --task <TASK_NAME> --headless
python ./scripts/reinforcement_learning/skrl/train.py --task Isaac-Open-Drawer-OpenArm-v0  --num_envs 10000 --headless
conda run -n openarm  python ./scripts/reinforcement_learning/skrl/train.py --task Isaac-Open-Drawer-OpenArm-v0  --headless
```

### Replay Trained Model / 回放训练模型

```bash
python ./scripts/reinforcement_learning/<POLICY_NAME>/play.py --task <TASK_NAME> --num_envs 64
python ./scripts/reinforcement_learning/rsl_rl/play.py --task Isaac-Open-Drawer-OpenArm-v0  --num_envs 64

```

### Analyze logs / 分析日志

```bash
python -m tensorboard.main --logdir=logs
```

And open the google and go to `http://localhost:6006/` / 打开浏览器访问 `http://localhost:6006/`

## Related links / 相关链接

* Read the [documentation](https://docs.openarm.dev/) / 阅读[文档](https://docs.openarm.dev/)
* Join the community on [Discord](https://discord.gg/FsZaZ4z3We) / 加入 [Discord 社区](https://discord.gg/FsZaZ4z3We)
* Contact us through <openarm@enactic.ai> / 联系我们：<openarm@enactic.ai>

## License / 许可证

[Apache License 2.0](LICENSE.txt)

Copyright 2025 Enactic, Inc.

## Code of Conduct / 行为准则

All participation in the OpenArm project is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
参与 OpenArm 项目需遵守我们的[行为准则](CODE_OF_CONDUCT.md)。
