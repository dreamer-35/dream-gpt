# GPT Skydive 技术拆解

[在线阅读](https://dreamer-35.github.io/dream-gpt/) · 41 章 · 39 张图表 · 4 份附录

在 Mac 上，Skydive 可以通过辅助功能树（AX）定位按钮，也可以按屏幕坐标点击。两次点击之间，窗口可能已经移位，用户也可能接管鼠标。

报告结合 macOS 客户端的协议字段和运行日志，追踪画面采集、指令下发和执行回执。第 29–34 章沿着这条线索，讨论持续视觉感知、机器人控制和真机实验。第 35–41 章以导出报表为例，比较 macOS、Windows 和 Linux 的屏幕采集、控件定位与操作权限。

涉及模型内部结构和训练流程的推测在文中单独标注。

## 报告目录

<details>
<summary><strong>概览</strong>　00</summary>

- [00　产品坐标与技术栈](https://dreamer-35.github.io/dream-gpt/#overview)

</details>

<details>
<summary><strong>深度专题 · 重点</strong>　16–22</summary>

- [16　Skydive 的操作速度](https://dreamer-35.github.io/dream-gpt/#fast)
- [17　Skydive 与全双工模型](https://dreamer-35.github.io/dream-gpt/#duplex)
- [18　模型栈与任务分工](https://dreamer-35.github.io/dream-gpt/#models)
- [19　推理过程与思维链（CoT）](https://dreamer-35.github.io/dream-gpt/#reasoning)
- [20　系统 API、隐私与安全](https://dreamer-35.github.io/dream-gpt/#privacy)
- [21　对 AI 与产业的影响](https://dreamer-35.github.io/dream-gpt/#impact)
- [22　运行时协议画像](https://dreamer-35.github.io/dream-gpt/#dynamic)

</details>

<details>
<summary><strong>模型与推理 · 深度</strong>　23–28</summary>

- [23　多模态 Token 化流水线](https://dreamer-35.github.io/dream-gpt/#tokenize)
- [24　Transformer 结构与 Terra 分支推测](https://dreamer-35.github.io/dream-gpt/#transformer)
- [25　KV Cache 管理与推理优化](https://dreamer-35.github.io/dream-gpt/#kvcache)
- [26　全双工协议与打断处理](https://dreamer-35.github.io/dream-gpt/#duplex-proto)
- [27　模型训练管道推断](https://dreamer-35.github.io/dream-gpt/#training)
- [28　训练数据采集、清洗与存储](https://dreamer-35.github.io/dream-gpt/#data-pipe)

</details>

<details>
<summary><strong>VLM、VLA 与具身智能</strong>　29–34</summary>

- [29　Streaming VLM 与持续视觉感知](https://dreamer-35.github.io/dream-gpt/#stream-vlm)
- [30　从桌面操作到机器人控制](https://dreamer-35.github.io/dream-gpt/#gui-robot)
- [31　VLA、动作分块与实时控制](https://dreamer-35.github.io/dream-gpt/#vla-rtc)
- [32　世界模型与物理时序推理](https://dreamer-35.github.io/dream-gpt/#world-dynamics)
- [33　多模态交互轨迹与数据基础设施](https://dreamer-35.github.io/dream-gpt/#trajectory-data)
- [34　机器人实验、失败案例与技术争议](https://dreamer-35.github.io/dream-gpt/#robot-trials)

</details>

<details>
<summary><strong>跨平台 CUA 与操作系统</strong>　35–41</summary>

- [35　为什么 Skydive 优先支持 macOS](https://dreamer-35.github.io/dream-gpt/#mac-first)
- [36　屏幕采集、图形系统与硬件编码](https://dreamer-35.github.io/dream-gpt/#capture-os)
- [37　Accessibility、UI Automation 与 GUI Grounding](https://dreamer-35.github.io/dream-gpt/#ui-grounding)
- [38　输入注入、焦点管理与权限隔离](https://dreamer-35.github.io/dream-gpt/#input-safety)
- [39　多显示器、DPI 与坐标映射](https://dreamer-35.github.io/dream-gpt/#dpi-map)
- [40　跨平台 CUA Runtime 架构设计](https://dreamer-35.github.io/dream-gpt/#cua-runtime)
- [41　Windows 企业软件、RPA 与 Agent](https://dreamer-35.github.io/dream-gpt/#enterprise-cua)

</details>

<details>
<summary><strong>架构层</strong>　01–03</summary>

- [01　三进程架构](https://dreamer-35.github.io/dream-gpt/#arch)
- [02　WebRTC 实时链路](https://dreamer-35.github.io/dream-gpt/#rtc)
- [03　AVASTiming 十二段流水线](https://dreamer-35.github.io/dream-gpt/#timing)

</details>

<details>
<summary><strong>协议层</strong>　04–07</summary>

- [04　Action DSL 协议](https://dreamer-35.github.io/dream-gpt/#dsl)
- [05　辅助功能树（AX）与坐标回退](https://dreamer-35.github.io/dream-gpt/#ax)
- [06　多显示器与帧围栏](https://dreamer-35.github.io/dream-gpt/#display)
- [07　合成焦点与低侵入输入](https://dreamer-35.github.io/dream-gpt/#focus)

</details>

<details>
<summary><strong>安全与记忆</strong>　08–10</summary>

- [08　Guardian 四级安全架构](https://dreamer-35.github.io/dream-gpt/#guardian)
- [09　Skysight 滚动记忆](https://dreamer-35.github.io/dream-gpt/#memory)
- [10　应用特化 DSL 库](https://dreamer-35.github.io/dream-gpt/#app-dsl)

</details>

<details>
<summary><strong>数据与加固</strong>　11–12</summary>

- [11　持久化与虚拟文件系统（VFS）](https://dreamer-35.github.io/dream-gpt/#storage)
- [12　加固与混淆](https://dreamer-35.github.io/dream-gpt/#hardening)

</details>

<details>
<summary><strong>业务与演进</strong>　13–15</summary>

- [13　性能与评测](https://dreamer-35.github.io/dream-gpt/#bench)
- [14　版本演进时间轴](https://dreamer-35.github.io/dream-gpt/#timeline)
- [15　借鉴清单](https://dreamer-35.github.io/dream-gpt/#takeaway)

</details>

<details>
<summary><strong>附录</strong>　G、E、F、H</summary>

- [G　术语词典](https://dreamer-35.github.io/dream-gpt/#glossary)
- [E　Mac 客户端二进制证据索引](https://dreamer-35.github.io/dream-gpt/#evidence)
- [F　VLM、VLA 与具身智能资料及数据文件](https://dreamer-35.github.io/dream-gpt/#robotics-files)
- [H　跨平台接口、技术选型、权限与兼容性测试](https://dreamer-35.github.io/dream-gpt/#os-files)

</details>

## 第 23.1 节 · 四路输入的时空对齐

[![屏幕、音频、AX 控件变化和历史动作按时间戳拼接为混合 Token 序列的示意图](./token-flow.png)](https://dreamer-35.github.io/dream-gpt/#tokenize)
