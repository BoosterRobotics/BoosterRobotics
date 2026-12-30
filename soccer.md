[← Booster Robotics](README.md)　·　[简体中文](soccer.zh-CN.md)

# Move the support target back one metre

Try a tactical change in Booster Champion 3v3 with [Booster Studio](https://studio.booster.tech/) and the [sample project](https://github.com/BoosterRobotics/sim-3v3-simple-framework). No physical robot is required. The diagram shows the two target positions.

![Tactics diagram of the support target moving along the line between the ball and the home goal](support.gif)

## 1. Watch the original formation

Download and extract the project, or use Git to check out the version used in this guide.

```bash
git clone https://github.com/BoosterRobotics/sim-3v3-simple-framework.git
git -C sim-3v3-simple-framework checkout --detach 7ee1bf09a179976f1e40d8df616b85e6188693f2
```

Open the project root in Studio. Once the environment is ready, select **Virtual Robot** and click **Activate, build, deploy and run agent**. Wait for `phase=normal` with all three teammates available. Find the player labelled `<id>:support` and note the distance in metres next to that player.

## 2. Change one number and run again

Edit [src/param.py](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/param.py#L57) as shown below. Save, rebuild, deploy and run the agent again.

```diff
-SUPPORT_DIST_M = 3.0
+SUPPORT_DIST_M = 4.0
```

Compare moments when the ball is moving slowly near midfield. Watch the support player’s distance to the ball.

## 3. Check the result

The [support function](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/player.py#L654-L682) sets a target along the line from the ball to your goal. With the ball at `(0, 0)` and your goal at `(-6, 0)`, the target moves from `(-3, 0)` to `(-4, 0)` in metres.

- **No support player?** The [role selector](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/main.py#L242-L269) assigns an attacker and a guard first. Wait until all three players are available during normal play.
- **Less than a metre of difference?** The [overlay](https://github.com/BoosterRobotics/sim-3v3-simple-framework/blob/7ee1bf09a179976f1e40d8df616b85e6188693f2/src/main.py#L477-L508) reports actual distance. Motion, obstacles and the goal-line limit can reduce the difference.
- **Reset the experiment** by restoring `3.0` and running the build again.

Next, [build your own Agent](https://docs.booster.tech/docs/developer-guide/agent-development/quick-start/) with a custom interface. For RoboCup, use the separate [K1 and T1 example](https://github.com/BoosterRobotics/robocup_demo).
