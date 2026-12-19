# D4 · 双臂折巾

**共同开发**　[CZH17-gif](https://github.com/CZH17-gif) 与 [Doribelove](https://github.com/Doribelove)

在 BRIGHT 的方巾对折任务中，EX001 Client 把指令交给 WALL-X。观察器同步读取机头、左腕和右腕的画面，标记抓取、翻边、松爪与重抓的时刻。它只观察和记录，不向机械臂发送动作。

| 阶段 | 回放时检查什么 | 源码 |
| --- | --- | --- |
| 抓取 | 两个夹爪是否夹住同一条边的两个角 | [腕部判读](wrist.py) |
| 翻边 | 两个夹点是否带着布边向对侧移动 | [布面运动](cloth_motion.py) |
| 松爪 | 双腕是否松开，方巾是否形成稳定折层 | [阶段判断](case_coach.py) |

[现场录制](field/README.md) · [离线回放](replay.py) · [两轮实机验证记录](validation/README.md)
