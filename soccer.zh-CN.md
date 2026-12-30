[← 返回加速进化首页](README.zh-CN.md)　·　[English](soccer.md)

# 改一行代码，让支援队员后撤 1 米

这是 Booster Champion 的 3v3 仿真实验。你只需要一台安装了 [Booster Studio](https://studio.booster.tech/) 的电脑和[示例项目](https://github.com/BoosterRobotics/sim-3v3-simple-framework)。下面的动画标出两个目标位置，方便你和比赛画面对照。

![战术示意，支援队员在球和己方球门的连线上移动](support.gif)

## 1. 先看原来的站位

下载并解压示例项目，或用 Git 获取代码。下面两行命令会检出本教程对应的版本。

```bash
git clone https://github.com/BoosterRobotics/sim-3v3-simple-framework.git
git -C sim-3v3-simple-framework checkout --detach 7ee1bf09a179976f1e40d8df616b85e6188693f2
```

用 Studio 打开项目根目录。等环境就绪，选择 **Virtual Robot**，点击 **Activate, build, deploy and run agent**。等到场边显示 `phase=normal`，我方三名队员都能行动时，找到标有 `编号:support` 的队员。记下旁边显示的距球米数。

## 2. 改一个数字，再跑一次

在 [src/param.py](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/param.py#L57) 找到下面这行，把 3.0 改为 4.0。保存并重新构建、部署和运行。

```diff
-SUPPORT_DIST_M = 3.0
+SUPPORT_DIST_M = 4.0
```

尽量比较球在中场、移动较慢时的画面。观察支援队员离球有多远，比分不影响这个实验。

## 3. 判断修改有没有生效

[支援函数](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/player.py#L654-L682) 从球出发，沿着指向己方球门的直线选一个目标位置。假设球在中心点 `(0, 0)`，己方球门中心在 `(-6, 0)`，目标就会从 `(-3, 0)` 移到 `(-4, 0)`，单位为米。

- **没看到支援队员？** [角色分配逻辑](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/main.py#L242-L269) 会先选进攻和防守队员。等三人都能行动、比赛进入常规阶段再看。
- **没差满 1 米？** [画面上的数字](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/main.py#L477-L508) 显示实际距离。队员还在走、避障或球靠近己方门线时，两次结果可能很接近。
- **恢复原版**。将参数改回 `3.0`，重新构建并运行。

想自己设计一个带交互界面的应用，可以接着看[用 Studio 创建 Agent](https://docs.booster.tech/zh-CN/docs/developer-guide/agent-development/quick-start/)。准备 RoboCup 比赛，请另看 [K1 和 T1 示例](https://github.com/BoosterRobotics/robocup_demo)。
