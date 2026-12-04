# 风格 2：WD 杂志动画风

风格 2：`A` 活力波点、`B` 圆形杂志（默认）、`C_plus` 杂志实战 Plus、`AB` 混搭。支持已有组件的状态切换；连续动画能力以实际输出为准。

## 安装与入口

本 Skill 依赖 [wd-jianji](https://github.com/david-dy2026/wd-jianji) 中的共享 `engine/`，请将两个 Skill 安装在同一级目录，或设置 `WANDOU_VIDEO_ENGINE` 指向已配置的共享引擎。按该仓库说明配置 FFmpeg、字体及个人语音识别凭证。

已验证环境为 macOS；需要 Python 3、Pillow、FFmpeg/ffprobe 和中文字体。其他系统需另行验证。

安装到助手支持的技能目录，调用名称为 `wd-zazhi`。本机历史目录名 `wandou-zazhi` 可以保留；多个助手应链接同一源目录，不各自维护副本。

## 使用

告诉 AI：“按风格 2 的 B／A／C Plus／AB 版剪这个文件夹；我已粗剪，不再删句或额外加速。”

执行入口见 [SKILL.md](SKILL.md)，参数见 [配置示例](references/plan.md)。

## 验证边界

已有两种渲染器的 4.5 秒合成素材冒烟测试；该次预处理使用 `--no-asr`。这不等于真实长视频端到端验收，不代表固定秒数、Token 降幅、完整动画效果或不再超时。当前程序未实现独立超时通知和完整阶段计时。更换视频重新准备素材；同条改稿复用未变化的结果。
