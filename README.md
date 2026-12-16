# GPT Skydive 技术拆解

[在线阅读](https://dreamer-35.github.io/dream-gpt/) · 28 章，22 张动态图

在 Mac 上，Skydive 可以通过辅助功能树（AX）定位按钮，也可以按屏幕坐标点击。两次点击之间，窗口可能已经移位，用户也可能接管鼠标。

这份笔记从一次点击说起，结合 macOS 客户端里的协议字段和运行日志，追踪画面采集、指令下发和执行回执。模型结构和训练流程的部分是根据客户端线索做的推测。

[![第 23.1 节：屏幕、音频、AX 控件变化和历史动作如何按时间戳排列。图为示意。](./token-flow.png)](https://dreamer-35.github.io/dream-gpt/)
