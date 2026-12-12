# 提问卡与待回复 goal

> 版本 2.0.0 · 2026-12-12

本文记录"会话挂有 goal 时发出提问卡，如何让 goal 停止自动推进、进入待回复状态"的机制调研与实现方案。1.0.0 版只记录了需求；2.0.0 版补上了 0.2.3-alpha.3 源码机制调研、第三方参考实现和落地方案。

## 问题

模型发出 ask_with_ui 提问卡时，如果当前会话挂着进行中的 goal，这一轮正常结束后，goal 驱动会继续排下一轮，用户的提问会被自动推进淹没。用户要求：需要用户确认的内容必须发提问卡；有 goal 时发出提问卡后，goal 要进入待回复状态，等用户提交卡片之后再继续。

## 为什么 goal 会继续推进（机制调研，0.2.3-alpha.3 源码）

1. ask_with_ui 的 execute 编译完卡片后立即返回回执，当前回合正常结束。
2. dsh-goal-round-driver 包监听 agent 状态：agent 回到 idle 时，如果 goal 满足 phase 为 active 且 activation 为 armed（源码里叫 drivable），就预留下一轮，生成带 goal 来源标记和正数轮次编号的续跑提示词，通过 agent.followup 排队。
3. 用户对卡片的回答以后来的普通用户消息到达，但 goal 已经在排下一轮了。
4. 对照：原生 ask_user_question 默认阻塞当前回合（工具调用在用户回答或超时前不返回），agent 一直保持 running，驱动的 readyToDrive 检查不通过，不会排下一轮，所以原生提问没有这个问题。dsh-better-goal 的对比表也印证了这一点："向用户提问后没人回答：默认提问会阻塞当前执行；需另行启用定时提问模式才有超时"。

## 第三方参考实现：dsh-better-goal

- 仓库 github.com/Menghuan1918/dsh-better-goal，介绍页 dshhub.org/zh-CN/plugins/Menghuan1918/dsh-better-goal/。
- 定位：替换原生 goal，保留持久目标与自动续跑，补上即时失败停止、可控的提问等待和更简单的目标操作。
- 可控的提问等待：目标执行中且自动续跑开启时，接管已有的 ask_user_question。默认等待 120 秒（questionTimeoutSeconds），设为 -1 表示一直等待；超时不代表同意，超时后问题仍可回答，agent 可以先做不依赖答案的工作。
- 即时失败停止：模型判断需要人介入时可以立即暂停 goal。原生 update_goal 的受阻报告有最小轮数门槛，这个插件没有。
- 计划模式或待提交选择期间，自动轮次先让路。

## 原生 goal 侧可用接口（插件接入用）

- GoalService 提供 get / disarm / create / edit / pause / resume / complete / block / clear。pause 把 active 转成 paused 并停用自动续行；block 把 active 转成 blocked 并记录 code 与 message；resume 接受 active、paused、blocked 三种状态，要求轮数预算还有余量。
- 服务层的 pause 与 block 没有最小轮数门槛。那个门槛在模型侧 update_goal 工具上：blocked 在达到配置的最小轮数前会被拒绝，edit、pause、resume 需要直接的顶层人类请求。插件直接调用服务时不受这条限制。
- goal 子系统设计文档写明："提供方限制、预算耗尽、执行错误与请求人工输入共用一种持久 phase"。也就是说，"等待人工输入"官方就是走 blocked 状态，block 的 code 用稳定的小写连字符分类。
- goal-round-driver 对 goal/changed 的处理：宿主发起 pause 且 agent 正在运行、当前发起者不是 agent 自己时，会取消当前回合。插件在工具执行里调用 pause 或 block 时，发起者就是 agent 自己，不会触发取消；回合正常结束后，驱动看到 goal 不再可驱动，就停止排轮。

## 推荐实现方案

主方案（在本插件内实现）：

1. index.js 不在 inject 声明 goals，改用 `ctx.get('goals')` 惰性读取可选服务。这样没有挂载 dsh-goal 的 profile 也能正常激活插件；读不到或抛错时跳过阻断，卡片照常渲染。
2. ask_with_ui 的 execute 用 exec.agent 读取 goals.get(agent)；goal 的 phase 为 active 时，调用 goals.block(agent, { id, revision }, { code: 'awaiting-user-answer', message: '提问卡等待用户回答' })。服务层允许阻断 active 的 goal；不额外检查 activation armed，因为本地续跑资格不持久化，也不影响阻断结果。用 block 符合官方"请求人工输入走 blocked 状态"的设计；如果希望界面显示"已暂停"，可以改用 pause。
3. 回执与提示词说明里补一句：有 goal 时发出提问卡后，goal 进入待回复状态。
4. 恢复路径按自动化程度从高到低有三个选择：插件监听用户回答消息后自动调用 resume（需要订阅会话事件，复杂度最高）；模型在处理回答的那一轮调用 update_goal resume（回答是直接人类消息，满足直接人类请求的要求，可行）；用户手动用 /goal resume 或 GoalBar 按钮恢复。

备选方案：

- 直接换用 dsh-better-goal：获得提问等待与即时失败停止，但它是另一套插件体系，替换范围和长期维护成本都更大。
- 把 ask_with_ui 改成阻塞等待（和原生 ask_user_question 一样）：改变现有"发出卡片立即返回"的设计，不推荐。

## 落点（feat/ask-card-pending-goal 分支）

- lib/prompt.js：给两个工具说明补"需要确认时发提问卡；有 goal 时发出卡片后 goal 进入待回复状态"。
- index.js：用 ctx.get('goals') 惰性读取；ask_with_ui 的 execute 检查 goal 并调用 block；回执里带上等待状态。
- test/host.test.mjs：补测试覆盖 block 调用与回执里的待回复标记。

## 参考资料

- @deepseek-ai/dsh-goal 的 README.zh.md 与 src/index.ts（0.2.3-alpha.3 asar 内，GoalService 服务层实现）
- @deepseek-ai/dsh-goal-round-driver 的 src/index.ts（drive、drivable、readyToDrive 判定）
- @deepseek-ai/dsh-tool-goal 的 src/authority.ts（直接人类请求的权限检查）
- dsh 子系统文档 docs/subsystems/goal.zh.md
- dsh-better-goal 介绍页与 GitHub 仓库