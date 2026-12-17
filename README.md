# GPT Skydive 技术拆解

[在线阅读](https://dreamer-35.github.io/dream-gpt/) · 41 章 · 39 张图表 · 4 份附录

Skydive 能根据语音或文字指令操作电脑。假设你让它把最新的截图发给同事，刚看到鼠标移向“发送”，又说了句“等等，换一张”。

这时，助手得先弄清楚一件事。鼠标只是移到了按钮上，还是消息已经发出，画面还没来得及刷新？[第 26 章](https://dreamer-35.github.io/dream-gpt/#duplex-proto)从这两种情况讲起，解释哪些操作还来得及取消。

这份独立研究结合 Mac 客户端的运行日志、指令字段和公开资料，追踪一次操作从看见画面到确认结果的全过程。第 29–41 章还讨论了机器人怎样应对画面延迟，以及同一条指令在不同操作系统上为什么会有不同结果。文中分别标注了直接观察、官方说明、社区演示和对模型内部实现的推测。

## 报告目录

<details>
<summary><strong>概览</strong>　00</summary>

- [00　Skydive 能做什么，一次操作要经过哪些步骤](https://dreamer-35.github.io/dream-gpt/#overview)

</details>

<details>
<summary><strong>速度、推理与隐私</strong>　16–22</summary>

- [16　从看见按钮到点击，时间花在哪里](https://dreamer-35.github.io/dream-gpt/#fast)
- [17　全双工语音让助手边说边听，操作电脑还要解决什么](https://dreamer-35.github.io/dream-gpt/#duplex)
- [18　一次发送截图的任务可能由哪些模型分担](https://dreamer-35.github.io/dream-gpt/#models)
- [19　从操作指令里能看出多少推理过程](https://dreamer-35.github.io/dream-gpt/#reasoning)
- [20　助手能看到什么，哪些信息会上传或保存](https://dreamer-35.github.io/dream-gpt/#privacy)
- [21　哪些工作可以交给助手，哪些判断仍要人来做](https://dreamer-35.github.io/dream-gpt/#impact)
- [22　跟踪一次画图并保存的会话，看看电脑传了哪些消息](https://dreamer-35.github.io/dream-gpt/#dynamic)

</details>

<details>
<summary><strong>模型怎样理解和执行指令</strong>　23–28</summary>

- [23　画面、声音和操作记录怎样变成模型能处理的单位（Token）](https://dreamer-35.github.io/dream-gpt/#tokenize)
- [24　从响应时间推测 Terra 的 Transformer 结构](https://dreamer-35.github.io/dream-gpt/#transformer)
- [25　长会话怎样复用之前的计算结果（KV Cache）](https://dreamer-35.github.io/dream-gpt/#kvcache)
- [26　用户中途改口，哪些操作还来得及取消](https://dreamer-35.github.io/dream-gpt/#duplex-proto)
- [27　模型可能怎样学会操作电脑和拒绝危险请求](https://dreamer-35.github.io/dream-gpt/#training)
- [28　一条操作记录怎样成为训练样本](https://dreamer-35.github.io/dream-gpt/#data-pipe)

</details>

<details>
<summary><strong>从屏幕到机器人（VLM 与 VLA）</strong>　29–34</summary>

- [29　视觉语言模型（VLM）怎样跟上不断变化的画面](https://dreamer-35.github.io/dream-gpt/#stream-vlm)
- [30　通过控制面板操作机械臂，模型负责哪一步](https://dreamer-35.github.io/dream-gpt/#gui-robot)
- [31　视觉语言动作模型（VLA）怎样让机械臂在运动中改道](https://dreamer-35.github.io/dream-gpt/#vla-rtc)
- [32　世界模型怎样预测下一步动作的后果](https://dreamer-35.github.io/dream-gpt/#world-dynamics)
- [33　把相机画面、动作和结果放在同一条时间线上](https://dreamer-35.github.io/dream-gpt/#trajectory-data)
- [34　怎样判断一次机器人演示是否完成了任务](https://dreamer-35.github.io/dream-gpt/#robot-trials)

</details>

<details>
<summary><strong>跨平台电脑操作（CUA）与操作系统</strong>　35–41</summary>

- [35　Skydive 为什么先在 Mac 上推出，公开资料能说明什么](https://dreamer-35.github.io/dream-gpt/#mac-first)
- [36　从采集屏幕到编码视频，一帧画面要等多久](https://dreamer-35.github.io/dream-gpt/#capture-os)
- [37　同名按钮有两个，怎样找对要点的那个](https://dreamer-35.github.io/dream-gpt/#ui-grounding)
- [38　按钮看得见却点不动，怎样区分焦点和权限问题](https://dreamer-35.github.io/dream-gpt/#input-safety)
- [39　窗口换到另一块屏幕后，点击位置为什么会偏](https://dreamer-35.github.io/dream-gpt/#dpi-map)
- [40　让同一条指令在不同系统上执行](https://dreamer-35.github.io/dream-gpt/#cua-runtime)
- [41　核对并导出月报，哪些步骤适合交给自动化脚本](https://dreamer-35.github.io/dream-gpt/#enterprise-cua)

</details>

<details>
<summary><strong>客户端架构与实时通信</strong>　01–03</summary>

- [01　界面卡住后，哪个进程还能叫停操作](https://dreamer-35.github.io/dream-gpt/#arch)
- [02　WebRTC 怎样传送实时画面和声音](https://dreamer-35.github.io/dream-gpt/#rtc)
- [03　用 AVASTiming 把响应时间分成十二段](https://dreamer-35.github.io/dream-gpt/#timing)

</details>

<details>
<summary><strong>从识别控件到执行操作</strong>　04–07</summary>

- [04　桌面操作怎样写成程序能执行的指令（Action DSL）](https://dreamer-35.github.io/dream-gpt/#dsl)
- [05　用辅助功能树（AX）找控件，找不到时再看画面](https://dreamer-35.github.io/dream-gpt/#ax)
- [06　窗口移动后，怎样避免点击旧坐标](https://dreamer-35.github.io/dream-gpt/#display)
- [07　助手在另一款应用里填表时，怎样避免打断你打字](https://dreamer-35.github.io/dream-gpt/#focus)

</details>

<details>
<summary><strong>安全与记忆</strong>　08–10</summary>

- [08　Guardian 怎样检查风险，什么时候需要用户确认](https://dreamer-35.github.io/dream-gpt/#guardian)
- [09　Skysight 怎样用摘要记住之前的工作](https://dreamer-35.github.io/dream-gpt/#memory)
- [10　在 Slack 里填入文字和发送消息有什么区别](https://dreamer-35.github.io/dream-gpt/#app-dsl)

</details>

<details>
<summary><strong>本地数据与应用安全</strong>　11–12</summary>

- [11　关闭窗口后，哪些记录还能在本地找到](https://dreamer-35.github.io/dream-gpt/#storage)
- [12　程序怎样限制代码运行、隐藏日志里的敏感信息](https://dreamer-35.github.io/dream-gpt/#hardening)

</details>

<details>
<summary><strong>性能、版本与设计经验</strong>　13–15</summary>

- [13　单次点击速度、任务用时和每周额度怎样比较](https://dreamer-35.github.io/dream-gpt/#bench)
- [14　从版本记录看客户端和通信协议的变化](https://dreamer-35.github.io/dream-gpt/#timeline)
- [15　设计桌面助手时，怎样测试接管、重试和错误恢复](https://dreamer-35.github.io/dream-gpt/#takeaway)

</details>

<details>
<summary><strong>附录</strong>　G、E、F、H</summary>

- [G　术语词典](https://dreamer-35.github.io/dream-gpt/#glossary)
- [E　Mac 客户端二进制证据索引](https://dreamer-35.github.io/dream-gpt/#evidence)
- [F　从屏幕到机器人（VLM 与 VLA）资料及数据文件](https://dreamer-35.github.io/dream-gpt/#robotics-files)
- [H　跨平台接口、技术选型、权限与兼容性测试](https://dreamer-35.github.io/dream-gpt/#os-files)

</details>

## 第 23.1 节 · 你说“选这个”时，鼠标指在哪里？

一句话还没说完，鼠标可能已经移到了别处。图中把声音、屏幕画面、控件变化和之前的操作按时间排在一起，方便对照说话那一刻的画面。

[![四路输入按时间排列的示意图，点击打开第 23 章](./token-flow.png)](https://dreamer-35.github.io/dream-gpt/#tokenize)
