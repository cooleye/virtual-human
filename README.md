# Virtual Human - 虚拟数字人直播

基于 [DH_live](https://github.com/kleinlee/DH_live) 的实时 2D 数字人直播方案，使用真人视频素材生成虚拟形象，替代摄像头出镜。

## 功能

- 实时渲染的 2D 数字人形象
- 自然微动作（眨眼、呼吸、轻微转头）
- OBS 集成，支持推流到抖音/小红书等平台
- 低配置要求（RTX 4060 流畅运行）

## 快速开始

详见 [实施方案](docs/implementation-plan.md)。

## 硬件要求

| 机器 | 是否支持 | 说明 |
|------|---------|------|
| Windows (RTX 4060) | ✅ | 主力运行机器 |
| MacBook (Apple Silicon) | ⚠️ | 仅用于推流辅助 |

## 技术栈

- **框架**: DH_live（PyTorch）
- **渲染**: WebGL (浏览器端推理)
- **推流**: OBS Studio
- **平台**: Windows / macOS

## 许可

本项目仅用于学习和研究目的。
