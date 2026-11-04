# 统一入口与标准接口测试

一个 provider `mirrorme_bpx`、一个 SDK MotionLevelControl 会话，提供
`odom + posture + twist_in + move`。posture 只接受 stand/sit；无需 arm。
启动不站立、不运动。只读配置仍不开放运动。新的正式启动脚本为
Primitive `scripts/start-sdk-unified.sh`；现场本地部署使用下述 start-unified。

## 真机切换到统一入口

以下由操作员执行；本轮开发没有执行真机命令或重启真机服务。
每个 WSL 终端先进入仓库：

```bash
cd /mnt/c/Users/Administrator/Desktop/robonix/robot-mirrorme-bpx
```

1. 在旧动作已停止后，结束旧部署，避免两个 SDK owner：

```bash
bash scripts/motion-test.sh shutdown
docker ps --format '{{.Names}}'
```

确认旧 `rbnx_mirrorme_bpx_sdk` 和 `rbnx_mirrorme_bpx_quadruped` 已退出。
没有部署时跳过 shutdown。已有状态 relay 可继续使用；若未运行，在另一个终端运行：

```bash
bash scripts/motion-test.sh relay 10.21.40.1 <Windows当前连接机器人网络的IPv4>
```

不要直接照抄历史 ListenIp，必须是 Windows 当前拥有的地址。若 WSLInterop 不可用，
按脚本输出在 Windows PowerShell 运行 state-relay.ps1。

2. 按 SDK_TEST_GUIDE.md 构建配套 dev.4 镜像后，预览并启动统一服务：

```bash
bash scripts/motion-test.sh preview-unified --robot-ip 10.21.40.1
bash scripts/motion-test.sh start-unified --confirm-physical-motion-test --robot-ip 10.21.40.1
```

保持启动终端打开。确认 provider `mirrorme_bpx` ACTIVE，Soma 导出四项能力。
预览应包含 package_manifest.x86-docker.yaml、enable_posture_service=true、
enable_motion_service=true、soma.yaml。启动许可只确认本地测试部署，不是 Robonix
上层每次任务需要的额外接口；正式 package 启动不要求本地 arm/确认 RPC。

## 用标准接口逐项测试

在操作终端设置 provider（旧测试身份是 mirrorme_bpx_motion，不要混用）：

```bash
export BPX_PROVIDER_ID=mirrorme_bpx
bash scripts/motion-test.sh status
```

启动后应 `lifecycle=active`、`fault=""`、`arm_required=false`、输出为零。
站立/移动要求健康反馈。状态中的 armed/disarmed 是内部 SDK 准备状态，不表示需手动 arm。

确保有现场监护和运动空间，下面命令逐条执行并观察，勿整段自动连续运行：

```bash
bash scripts/motion-test.sh posture stand
bash scripts/motion-test.sh forward --forward-m 0.1 --duration-sec 10
bash scripts/motion-test.sh rotate --rotate-deg 15 --duration-sec 10
bash scripts/motion-test.sh posture sit
bash scripts/motion-test.sh status
```

这两次 posture 都通过 **Atlas → 标准 posture gRPC**，不是本地 stand/sit socket。
forward/rotate 通过同一个 provider 的标准 move gRPC。每次应 `success=true`，
结束后输出零，最后 motion_state=0；不以“实际动了”替代本次接口返回成功的检查。
本次重点验收新入口和串接，不要求重复之前全部距离/整圈精度测试。
测试中若需要中断当前动作，在另一操作终端执行 `bash scripts/motion-test.sh stop`。
该命令为本地调试取消；上层可取消 move RPC，或以 DEACTIVATE 禁用整个 provider。

持续速度接口可选验证：先通过 posture stand 站立，再发送短时 Twist（ROS domain 225）：

```bash
docker exec -e ROS_DOMAIN_ID=225 rbnx_mirrorme_bpx_quadruped bash -c \
  'source /opt/ros/humble/setup.bash; timeout 1 ros2 topic pub --rate 20 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1}, angular: {z: 0.0}}"'
bash scripts/motion-test.sh status
```

timeout 返回 124 表示停止发布；超过 command_timeout_s（默认 0.25 秒）后输出应为零。
0.1 m/s 可能处于厂商 Walk 死区，本项检查接口/停发处理，不保证产生可见位移。

## 标准生命周期恢复

无需人为拔网制造故障。离线测试已覆盖 FAULT；现场可以在机器人静止时验证生命周期循环。
如实际出现 FAULT，先排除原因、确认反馈恢复，再执行：

```bash
export BPX_PROVIDER_ID=mirrorme_bpx
bash scripts/motion-test.sh deactivate
bash scripts/motion-test.sh activate
bash scripts/motion-test.sh status
```

前两条调用标准 `robonix/lifecycle/driver`。应恢复 ACTIVE、fault 为空、输出零，
不自动站立、不恢复旧动作。需要运动时重新 posture stand（已站立则确认当前状态），
再发新任务；无需 arm、无需 clear-fault。重复 ACTIVATE 不能清除 ACTIVE 中的故障。
如果 INIT/ACTIVATE 失败或已 release/shutdown，则应排查后重新启动 provider。

完成现场测试后，先确认无运动，再执行 posture sit，最后 shutdown；shutdown 本身不自动趴下。

## 反馈恢复规则

待命时断连或反馈过期，进入 waiting_feedback，保持零输出、拒绝新请求。
持续健康反馈满 1 秒后允许新的任务，不重放旧命令；状态过期阈值为 0.5 秒。
运动/姿态期间反馈异常及非法数据、SDK 错误仍锁存 FAULT，排除原因后用标准
DEACTIVATE → ACTIVATE 恢复。历史 last_fault 不代表当前故障，以 fault/safety/health 判断。

当前 SDK 版本、构建和人工复测步骤见 [SDK_TEST_GUIDE.md](SDK_TEST_GUIDE.md)。
