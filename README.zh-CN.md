<img src="https://raw.githubusercontent.com/BoosterRobotics/BoosterRobotics/main/cover-zh.jpg" width="100%" alt="加速进化 · 从仿真出发，让真机动起来。">

[开发文档](https://docs.booster.tech/zh-CN/developer-guide/)　·　[Booster Studio](https://studio.booster.tech/)　·　[数据集](https://huggingface.co/BoosterRobotics)　·　[**English**](https://github.com/BoosterRobotics/BoosterRobotics/blob/main/README.md)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/soccer.zh-CN.md"><img width="100%" src="https://raw.githubusercontent.com/BoosterRobotics/BoosterRobotics/main/support.gif" alt="战术示意，支援目标从距球 3 米改为 4 米"></a>
<br><br>
<strong><a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/soccer.zh-CN.md">改一行代码，让队友后撤 →</a></strong><br>
在 Booster Studio 跑一场 3v3 仿真赛，把支援目标后移 1 米。
</td>
<td width="50%" valign="top">
<a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/t2.zh-CN.md"><img width="100%" src="https://raw.githubusercontent.com/BoosterRobotics/Isaac-GR00T-booster/5faf24966f27d549334275f43ad451f81163a72b/media/booster-t2-pick-up-green-toy.gif" alt="T2 从床上拿起绿色玩具，走到篮子前放下"></a>
<br><br>
<strong><a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/t2.zh-CN.md">看 T2 把玩具收进篮子 →</a></strong><br>
从原速真机演示入手，了解如何采集示教数据、微调 GR00T 并部署。
</td>
</tr>
</table>

## 你想做什么？

| 目标 | 从这里开始 |
| --- | --- |
| 写一个机器人应用 | [用 Studio 创建 Agent](https://docs.booster.tech/zh-CN/docs/developer-guide/agent-development/quick-start/) · [用 Python 读取传感器数据](https://docs.booster.tech/zh-CN/docs/developer-guide/booster-os-python-sdk/quick-start/) |
| 接入机器人 | [C++ SDK 和 Python 接口](https://github.com/BoosterRobotics/booster_robotics_sdk) · [ROS 2 消息与服务](https://github.com/BoosterRobotics/booster_robotics_sdk_ros2) |
| 训练动作策略 | [K1、T1、T2 模型](https://github.com/BoosterRobotics/booster_assets) → [在 Isaac Lab 训练](https://github.com/BoosterRobotics/booster_train) → [用 MuJoCo 验证](https://github.com/BoosterRobotics/booster_deploy#run-sim2sim-mujoco) |
| 教 T2 做一件事 | [录制遥操示范](https://github.com/BoosterRobotics/booster_teleop/blob/main/README.zh-CN.md#遥操数采) → [微调 GR00T N1.7](https://github.com/BoosterRobotics/Isaac-GR00T-booster/blob/main/examples/T2MotionToken/README.zh-CN.md#微调) |
| 开发足球策略 | [Champion 3v3 仿真赛](https://github.com/BoosterRobotics/sim-3v3-simple-framework) · [K1 和 T1 的 RoboCup 示例](https://github.com/BoosterRobotics/robocup_demo) |

已经在用 Isaac Gym 训练 T1？[继续使用 Booster Gym](https://github.com/BoosterRobotics/booster_gym)。

<details>
<summary><strong>只用 Python 看看 T2 有多少个驱动电机</strong></summary>

准备好 Git 和 Python 3，在终端运行以下命令。只读取模型文件，无需启动仿真器或连接机器人。

```bash
git clone --depth 1 https://github.com/BoosterRobotics/booster_assets.git
cd booster_assets
python3 -c "import xml.etree.ElementTree as ET; m=ET.parse('robots/T2/T2_31dof/T2_31dof.xml'); print(len(m.findall('actuator/motor')), 'motors')"
```

预期输出为 `31 motors`。[查看模型定义](https://github.com/BoosterRobotics/booster_assets#t2-robot-models)。

</details>

---

[加速进化官网](https://www.booster.tech/)　·　[T2 全身遥操数据集](https://huggingface.co/datasets/BoosterRobotics/Booster-T2-WBT)　·　[全部仓库](https://github.com/BoosterRobotics?tab=repositories)

遇到问题时，请在对应仓库提 Issue，附上机型、软件版本、仿真或真机环境和复现步骤。
