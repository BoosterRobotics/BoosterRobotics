<img src="https://raw.githubusercontent.com/BoosterRobotics/BoosterRobotics/main/cover.jpg" width="100%" alt="Booster Robotics · From simulation to real robots.">

[Developer docs](https://docs.booster.tech/developer-guide/)　·　[Booster Studio](https://studio.booster.tech/)　·　[Datasets](https://huggingface.co/BoosterRobotics)　·　[**简体中文**](https://github.com/BoosterRobotics/BoosterRobotics/blob/main/README.zh-CN.md)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/soccer.md"><img width="100%" src="https://raw.githubusercontent.com/BoosterRobotics/BoosterRobotics/main/support.gif" alt="Tactics diagram showing a support target move from 3 m to 4 m behind the ball"></a>
<br><br>
<strong><a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/soccer.md">Change a 3v3 formation →</a></strong><br>
Move a support player’s target back one metre in Booster Studio. No robot needed.
</td>
<td width="50%" valign="top">
<a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/t2.md"><img width="100%" src="https://raw.githubusercontent.com/BoosterRobotics/Isaac-GR00T-booster/5faf24966f27d549334275f43ad451f81163a72b/media/booster-t2-pick-up-green-toy.gif" alt="Booster T2 picks up a green toy and puts it in a basket"></a>
<br><br>
<strong><a href="https://github.com/BoosterRobotics/BoosterRobotics/blob/main/t2.md">Teach T2 to put a toy away →</a></strong><br>
Watch the robot at 1× speed, then trace the task back to the training data and GR00T code.
</td>
</tr>
</table>

## What do you want to build?

| Task | Start here |
| --- | --- |
| Build a robot app | [Create an Agent in Studio](https://docs.booster.tech/docs/developer-guide/agent-development/quick-start/) · [Read sensor data with Python](https://docs.booster.tech/docs/developer-guide/booster-os-python-sdk/quick-start/) |
| Connect to a robot | [C++ SDK and Python bindings](https://github.com/BoosterRobotics/booster_robotics_sdk) · [ROS 2 messages and services](https://github.com/BoosterRobotics/booster_robotics_sdk_ros2) |
| Train a motion policy | [K1, T1 and T2 models](https://github.com/BoosterRobotics/booster_assets) → [Train in Isaac Lab](https://github.com/BoosterRobotics/booster_train) → [Test in MuJoCo](https://github.com/BoosterRobotics/booster_deploy#run-sim2sim-mujoco) |
| Teach T2 a task | [Record demonstrations](https://github.com/BoosterRobotics/booster_teleop#teleoperation-data-collection) → [Fine-tune GR00T N1.7](https://github.com/BoosterRobotics/Isaac-GR00T-booster/blob/main/examples/T2MotionToken/README.md#fine-tuning) |
| Play robot soccer | [Champion 3v3 simulation](https://github.com/BoosterRobotics/sim-3v3-simple-framework) · [RoboCup for K1 and T1](https://github.com/BoosterRobotics/robocup_demo) |

Already using Isaac Gym on T1? [Continue with Booster Gym](https://github.com/BoosterRobotics/booster_gym).

<details>
<summary><strong>Explore the T2 model with just Python</strong></summary>

With Git and Python 3, run the following in a terminal. It reads the model file locally without starting a simulator or connecting to a robot.

```bash
git clone --depth 1 https://github.com/BoosterRobotics/booster_assets.git
cd booster_assets
python3 -c "import xml.etree.ElementTree as ET; m=ET.parse('robots/T2/T2_31dof/T2_31dof.xml'); print(len(m.findall('actuator/motor')), 'motors')"
```

Expected output is `31 motors`. [See the model definitions](https://github.com/BoosterRobotics/booster_assets#t2-robot-models).

</details>

---

[Booster Robotics](https://www.booster.tech/)　·　[T2 teleoperation dataset](https://huggingface.co/datasets/BoosterRobotics/Booster-T2-WBT)　·　[All repositories](https://github.com/BoosterRobotics?tab=repositories)

Found a bug? Open an issue in the relevant repository with your robot model, software version, simulation or hardware setup, and steps to reproduce.
