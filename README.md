# MirrorMe BPX Robonix Robot Deployment

BPX 整机部署仓库，包含 Robonix 部署清单、Soma 本体描述、URDF 模型及操作脚本。
硬件适配代码位于相邻的 `primitive-mirrorme-bpx-quadruped-rbnx` 仓库。

当前版本 **0.1.0-dev.4**，默认 SDK **1.0.9**，保留固定 1.0.8 wheel 回退。
默认 `robonix_manifest.yaml` 固定引用 Primitive `v0.1.0-dev.4`。
一个 SDK 会话提供 `odom`、`posture`（stand/sit）、`move` 和 `twist_in`。
启动保持静止，运动无需手动 arm；反馈健康且站立后才接受移动请求。
本部署不提供跳跃、其他步态、建图或自主导航。

## 使用入口

两个仓库放在同级目录，并使用配套版本。SDK wheel 外置，不包含在仓库或运行镜像中。

- [SDK 构建、启动与真机测试](SDK_TEST_GUIDE.md)：当前版本的简洁操作步骤。
- [统一接口与生命周期](UNIFIED_TEST_GUIDE.md)：标准 RPC、Twist 和故障恢复。
- [无真机开发](OFFLINE_DEVELOPMENT.md)：环境准备、fake/replay 和离线回归。
- [只读接入指南](HARDWARE_TEST_GUIDE.md)：状态采集和分阶段里程计检查。
- [脚本参数](SCRIPT_CLI.md)：镜像、网络、容器名、缓存和端口配置。
- [链路说明](INTEGRATION_CHAIN.md)：两个仓库、SDK、Atlas/Soma 和 ROS 的关系。
- [安全边界](SAFETY.md)、[验收记录模板](HARDWARE_CHECKLIST.md)。
- [发布说明](RELEASE_NOTES.md)：各版本能力范围和验证限制。

`motion-test.sh start-unified` 加载相邻 Primitive 的本地源码；默认远端部署使用
固定 tag。`start-sdk-read-only-docker.sh` 不带运动选项时只读。
旧姿态专用、yaw-circle 和 motion-test profile 保留为独立诊断工具，不是默认入口。

## 模型与可视化

- 厂商模型：`description/bpx/urdf/bpx.urdf`。
- 部署模型：`urdf/mirrorme_bpx.urdf`，添加 `base_link` 并转换 mesh 路径。
- 模型来源：`mirrormerobotics/BPX@ea4f0013518dc7fe488a32706652a1d66a4d8bdd`。
- 来源、许可证和文件校验见 [SOURCE.md](description/bpx/SOURCE.md)、
  [SHA256SUMS](description/bpx/SHA256SUMS) 和 [THIRD_PARTY.md](THIRD_PARTY.md)。

```bash
python3 scripts/generate_deployment_urdf.py --check
bash scripts/verify-model.sh
bash scripts/verify-tf-smoke.sh
```

TF smoke 使用合成关节数据，不连接机器人。实时查看时先启动只读状态服务，
再在 WSLg 中执行 `bash scripts/start-rviz.sh`；ROS domain 必须与服务一致。
RViz 根据 URDF 和 `/joint_states` 显示模型，默认固定坐标为 base_link。
`odom → base_link` TF 默认关闭，传感器外参不能用猜测值代替实测。

## 部署模式

| 配置 | 用途 |
|---|---|
| `robonix_manifest.yaml` | 默认统一四能力部署，远端固定 tag |
| `robonix_manifest.no-motion.yaml` | 只启动 Atlas/Soma 和模型，不连接 SDK |
| `robonix_manifest.sdk-read-only.yaml` | SDK 状态读取，不开放运动 |
| `robonix_manifest.fake-state.yaml` | 假数据验证 |
| `robonix_manifest.replay-state.yaml` | 状态回放验证 |

## License

License: BSD-3-Clause. See [LICENSE](LICENSE).
厂商模型保留 `description/bpx/` 下的许可证和来源记录；外置 BPX SDK 使用 Apache-2.0。
