# BPX 接入 Robonix：运行链路

## 两个仓库

| 仓库 | 职责 |
| --- | --- |
| primitive-mirrorme-bpx-quadruped-rbnx | 硬件适配：SDK 会话、反馈归一化、ROS 发布、Robonix 能力接口、运动闭环和故障状态机 |
| robot-mirrorme-bpx | 整机装配：部署 manifest、Soma/URDF、Docker 启动、网络转发、人工测试及验收采集 |

## 启动与发现

```mermaid
flowchart TD
  S[Robot 仓库启动脚本] --> D[Docker 中 rbnx boot 加载部署 manifest]
  D --> A[Atlas：注册与能力发现]
  D --> B[Soma：本体模型与能力描述、部署生命周期]
  D --> P[Primitive 适配程序]
  P --> A
  P --> K[按身份创建只读或运动 SDK 会话]
```

`start-sdk-read-only-docker.sh` 默认只读；motion-test.sh start-unified 选择统一正式
运动身份。脚本选择 wheel、网络和 ROS_DOMAIN_ID，生成实际部署清单。
Atlas 供客户端解析能力端点，不是每条速度指令都经过它转发；Soma 不计算运动轨迹。

## 命令链路

```mermaid
flowchart LR
  T[acceptance.sh move / motion-test.sh forward 或 rotate] --> C[move_client]
  C -. 查询 move 能力端点 .-> A[Atlas]
  C -->|gRPC ExecuteMoveCommand| P[Primitive move handler]
  P --> M[MotionRuntime：距离/累计角闭环]
  R[ROS /cmd_vel Twist] --> Q[Primitive twist_in handler]
  Q --> V[限速、加速度、watchdog]
  M --> V
  V --> K[SdkMotionBackend / BPX SDK]
  K --> H[机器人控制服务]
```

- `robonix/primitive/quadruped/move`：有界距离/角度或定时速度请求。
- `robonix/primitive/quadruped/twist_in`：ROS 连续速度入口；人工 ros2 topic pub 可直接进入该入口。
- 距离/角度模式依据反馈计算剩余量，不是仅以距离除以速度估算发送时长。
- 当前旋转 move 不设平移距离门限；反转、反馈异常、时限和停止保护保留。

本地操作另走一条链路：

```text
motion-test.sh arm/stop/status/clear-fault/release/stand/sit
  → docker exec → local_control
  → 容器内 Unix socket /tmp/bpx-motion-control.sock
  → MotionRuntime
```

这些是本适配的本地操作者工具，不是 Robonix 远程标准解锁接口。
没有手动 arm 前置约束和租期。ACTIVE 且反馈健康、已站立时，新请求准备 SDK；
move 结束归零并禁用 SDK 速度，下一条请求无需 arm。故障仍须显式恢复，不重放旧指令。
内部 ARMED/DISARMED 表示 SDK 控制准备状态，不是上层必调接口。stop/disarm 中止当前动作；
持续禁用请调用 DEACTIVATE 或 shutdown。旧 arm 命令只作兼容入口，motion_lease_s 已无约束效果。
release 关闭 SDK 会话，shutdown 停止外层部署。发布身份的 stand/sit 则有独立标准
posture RPC，并非必须借助 motion-test 的本地 stand/sit。

## 反馈、可视化与验收

```mermaid
flowchart LR
  H[机器人状态 UDP] --> W[Windows state-relay：WSL NAT 环境]
  W --> S[WSL 容器内 SDK 状态接收]
  S --> P[Primitive 归一化与健康检查]
  P --> O[ROS odom / joint_states / diagnostics]
  P --> M[运动闭环及 motion_status]
  O --> R[RViz + robot_state_publisher]
  O --> C[motion_capture]
  M --> C
  C --> F[capture.jsonl + report.json]
```

relay 是 Windows/WSL 网络适配工具，不是所有 Linux 部署必需的 Robonix 组件。
`acceptance.sh move` 既调用 move 又采集；`acceptance.sh observe` 只采集，move 无需手动 arm；observe 不发运动请求。
采集工具不创建第二个 SDK owner。`analyze_acceptance.py` 离线分析，不发送控制。

`start-rviz.sh` 在本机打开 RViz 并启动 robot_state_publisher，用真实 JointState
驱动模型；不发速度或姿态。当前 base_link 固定视图用于机体/关节显示。真实 SDK
profile 的 odom TF 默认关闭，可选 IMU 需要显式配置启用。
Soma body exports 描述能做什么，不等同于 ROS topic 自动全部成为 Robonix capability。

## 身份与后续交付

| 身份 | 当前能力 |
| --- | --- |
| 默认 dev.4 发布清单 | odom + stand/sit posture + twist_in + move；固定远端 tag |
| SDK 只读 | odom 与内部 ROS 状态，不开放运动 |
| 本地 motion-test | odom + twist_in + move，无需本地 arm，保留的旧运动测试身份 |
| fake/replay | 无真机 SDK 的离线验证 |

当前版本与验证范围见 [RELEASE_NOTES.md](RELEASE_NOTES.md)，操作步骤见 [SDK_TEST_GUIDE.md](SDK_TEST_GUIDE.md)。
