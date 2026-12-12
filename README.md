# Robot-Control

<div align="center"><img alt="MATLAB RVC" src="https://img.shields.io/badge/MATLAB-RVC-286396"> <img alt="License Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-357851"></div>

[运行前准备](#运行前准备) / [分段练习](#分段练习) / [机械臂模型](#机械臂模型) / [许可](#许可)

> 用 MATLAB 观察坐标系怎样旋转、平移，再把这些变换用于平面三关节机械臂。练习集中在 [hejiale2554072.m](hejiale2554072.m)。

## 运行前准备

安装 Peter Corke 的 Robotics Toolbox for MATLAB，确保 MATLAB 能找到 `startup_rvc`。符号推导部分还需要 Symbolic Math Toolbox。把当前文件夹切到仓库根目录，在命令窗口打开脚本。

```matlab
edit hejiale2554072.m
```

先运行第一个代码节，查看版本和工具箱演示。之后可以选中一段代码按 F9 执行，逐步检查工作区里的变量。

## 分段练习

| 操作 | 观察结果 |
| --- | --- |
| 运行 `rotx(pi/2)` 和 `tranimate(Rx)` | 观察坐标系绕 x 轴旋转 90°。下一行 `trotx` 会把 `Rx` 从 3×3 旋转矩阵改写成 4×4 齐次矩阵。 |
| 运行 `tr2jac(T)` 与 `vB` 的赋值语句 | 查看同一速度在新坐标系中的分量。 |
| 建立符号矩阵 `T01`、`T12`、`T23` | 在命令窗口输入 `simplify(T01*T12*T23)`，得到末端相对基座的位姿。 |

## 机械臂模型

> [!IMPORTANT]
> 脚本没有创建 `ccf`。最后一段需要先在工作区准备好支持 `ikine` 和 `plot` 的三关节平面机械臂模型。只做前面的坐标变换练习时，可以停在 `QF = ccf.ikine(...)` 之前。

逆解只约束 x、y 和绕 z 轴的转角。若模型能到达 `TL` 指定的目标，`jtraj` 会从初始关节角 `Q0` 到目标关节角 `QF` 取 21 个采样点，再由 `ccf.plot(TRAJ)` 播放运动过程。

修改模型时，请在提交中注明连杆长度、关节定义和目标位姿，便于复现轨迹。

## 许可

本项目采用 [Apache License 2.0](LICENSE)。
