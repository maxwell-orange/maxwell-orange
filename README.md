![Yicheng Sun · 橙皮绕成两个对话气泡](assets/yicheng-sun-cover.jpg)

# 你好，我是孙逸诚。

我做 AI 产品，也为它们设计评测。给小爱设计自动打分规则、给 Cursor 做插件适配、给编程初学者做导师时，我关心的是同一个问题：怎么判断 AI 真的帮上了忙？

<details>
<summary>English introduction</summary>

I'm Yicheng Sun. I build and evaluate AI products. During my product management internship on Xiaomi’s XiaoAI team, I designed scoring rules for voice assistants and tested how they handled multi-turn conversations.

I built **Echo Tavern**, where past and present versions of a Zhihu creator discuss a visitor’s dilemma. It won silver at the Zhihu × Second Me hackathon. I also contributed the Cursor integration to **context-mode** and started **AstraMentor**, a programming tutor that adapts its lessons to what a learner has mastered.

</details>

## 代表作

### 回音酒馆 · Echo Tavern

**如果把同一个人生难题交给几年前的你和今天的你，两人会怎么聊？** 我在知乎 × Second Me 全球 A2A 黑客松独立开发了回音酒馆。它把一位知乎创作者不同时期的文章变成两个 AI 角色。你带着困惑入座，听他们讨论，也可以随时插话。

作品在 Second Me 达到 **838 位活跃用户**，获得**最佳 A2A 应用奖银奖（总排名第二）**和**知乎用户选择奖**。 [查看回音酒馆仓库 ↗](https://github.com/maxwell-orange/huiyin_bar)

### context-mode · AI 编程工具

一份很长的命令输出就能占掉编程助手的大半个上下文。context-mode 先在隔离环境里处理输出，再让助手检索需要的片段。作为核心贡献者，我负责 Cursor 插件适配，接通工具调用拦截与输出处理，也参与了 MCP 兼容性和插件钩子注册问题的修复。 [项目仓库 ↗](https://github.com/mksglu/context-mode) · [我的 Cursor 适配讨论 ↗](https://github.com/mksglu/context-mode/issues/485)

### AstraMentor · 个性化 AI 编程导师

我发起并开发了 AstraMentor，让学习者从「我想学什么」走到「下一步该学什么」。它把学习目标拆成有先后依赖的知识图谱，支持在每个知识点追问和测验。导师会结合本次作答和过往表现调整讲解，学习者下次回来可以接着上次的进度学。 [查看 AstraMentor 仓库 ↗](https://github.com/maxwell-orange/AstraMentor-v1)

### LogicVibe · 草图编程原型

我用这个原型探索一种可视化编程方式。你可以画出流程，在箭头旁写上「只有管理员能进」。模型同时读取草图和图形之间的连接关系，判断这条规则约束的是哪一步，再据此生成代码。 [查看 LogicVibe 仓库 ↗](https://github.com/maxwell-orange/LogicVibe)

## 在小米做 AI 评测

**小爱 Plus · 评测与数据组**　/　产品经理实习　/　2026.06 – 2026.10

有屏音箱可以把结果显示出来，无屏音箱需要用声音交代清楚。同一个请求，怎样才算完成？我负责 IoT 自动打分规则的设计与优化，把设备差异和用户的间接表达纳入判分条件。我也用模拟用户做多轮对话实验，检查助手能否记住前文、持续完成任务。

## 技术栈

| 方向 | 语言与工具 |
| --- | --- |
| 编程语言 | `Python` · `TypeScript` · `Go` |
| 前端开发 | `React` · `Tailwind CSS` |
| 后端与 AI | `FastAPI` · `TensorFlow` · OpenAI 与 Google 的模型接入 |
| 开发工具 | `Git` · `Docker` |

我对自适应学习和多智能体协作尤其感兴趣，也在学习图神经网络。欢迎交流 Python、React、FastAPI，以及把大语言模型接入实际产品的经验。

<details>
<summary>查看 GitHub 贡献轨迹</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maxwell-orange/maxwell-orange/output/github-snake-dark.svg">
  <img alt="贪吃蛇动画逐格展示我的 GitHub 贡献记录" src="https://raw.githubusercontent.com/maxwell-orange/maxwell-orange/output/github-snake.svg" width="100%">
</picture>

</details>
