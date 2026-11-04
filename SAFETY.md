# BPX Robonix 适配安全边界

默认 dev.4 部署提供 odom、精确 stand/sit posture、有界 move 和连续 twist_in。
启动、激活和故障恢复不自动站立、不重放运动。只读、模型与 fake/replay 模式独立保留。

## 模式

| 配置 | 连接真机 | 运动能力 |
|---|---|---|
| 默认 robonix_manifest.yaml | 是 | posture、move、twist_in |
| sdk-read-only | 是 | 无，只构造 RequestRobotState |
| no-motion | 否 | 无，只有 Atlas/Soma 和模型 |
| fake/replay | 否 | 仅模拟或回放，不用于控制真机 |
| posture/yaw 独立探针 | 是 | 人工选择的诊断动作，不由默认部署启动 |

只读表示没有执行器命令入口。RequestRobotState 连接仍配置上传参数并执行
SDK 内置时间同步握手，并非协议层面完全不写入机器人。
SDK wheel 必须通过固定 SHA256 校验。一个机器人同一时刻只运行一个 SDK 控制 owner。

## 运动与恢复

- 运动要求 ACTIVE、允许运动、健康反馈和已站立；无需上层手动 arm。
- 姿态与有界运动互斥；速度/加速度限制、反馈监测、超时与停止保护仍有效。
- 待命反馈暂时中断：保持零输出、拒绝新请求，持续健康反馈满 1 秒后允许新任务。
- 运动或姿态期间反馈故障、非法状态及 SDK 错误锁存 FAULT。先排除原因，再通过
  标准 DEACTIVATE → ACTIVATE 恢复，不重放旧请求。
- stop/disarm 取消当前运动；持续停用使用 DEACTIVATE 或 shutdown。
- release 关闭 SDK 会话，之后必须重启 provider 才能再次使用 SDK。
- shutdown 不自动趴下。由操作者在停止部署前确认适当姿态和现场安全。

现场测试由操作者逐项执行，准备物理停止手段；软件状态或停止命令不能代替硬急停。
具体步骤见 [SDK_TEST_GUIDE.md](SDK_TEST_GUIDE.md)，结果记录在 [HARDWARE_CHECKLIST.md](HARDWARE_CHECKLIST.md)。
不将“动作发生”视作请求成功或精度合格，保留接口返回和实测结果。

## 能力边界

不开放 JointLevelControl、零位重置、跳跃或其他步态，不提供建图或自主导航。
默认 odom TF 和 IMU 发布关闭；坐标约定、传感器外参、协方差等须依据测量或厂商资料。
再分发 SDK 或厂商二进制需保留对应许可证、NOTICE 和第三方声明，见 THIRD_PARTY.md。
