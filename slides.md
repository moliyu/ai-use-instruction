---
layout: center
highlighter: shiki
css: unocss
colorSchema: dark
transition: fade-out
title: AI 使用技巧分享
exportFilename: AI 使用技巧分享
lineNumbers: false
drawings:
  persist: false
mdc: true
clicks: 0
preload: false
glowSeed: 229
routerMode: hash
---

<div translate-x--10>

<div flex items-center gap-4 mb-6>
  <div i-carbon:ai-status-complete text-cyan-300 text-6xl />
  <div text-sm uppercase tracking-widest text-cyan-200>Practical AI Workflow</div>
</div>

<h1>
  AI 使用技巧分享
</h1>

<div mt-5 text-2xl opacity-80>
  从「会问」到「会协作」
</div>

</div>

---
layout: intro
class: px-20
glowSeed: 205
---

# 今天聊什么

<div mt-10 grid grid-cols-4 gap-4>
  <div v-click border="2 solid white/8" bg="white/6" rounded-lg p-5 h-54>
    <div i-carbon:task-tools text-yellow-300 text-5xl mb-6 />
    <div font-bold text-xl>Subagent</div>
    <div mt-3 text-sm opacity-70>把复杂任务拆给多个专业助手</div>
  </div>
  <div v-click border="2 solid white/8" bg="white/6" rounded-lg p-5 h-54>
    <div i-carbon:book text-green-300 text-5xl mb-6 />
    <div font-bold text-xl>Skills</div>
    <div mt-3 text-sm opacity-70>把经验沉淀成可复用能力</div>
  </div>
  <div v-click border="2 solid white/8" bg="white/6" rounded-lg p-5 h-54>
    <div i-carbon:layers text-orange-300 text-5xl mb-6 />
    <div font-bold text-xl>Harness</div>
    <div mt-3 text-sm opacity-70>让长任务跨会话、不断线</div>
  </div>
  <div v-click border="2 solid white/8" bg="white/6" rounded-lg p-5 h-54>
    <div i-carbon:terminal text-blue-300 text-5xl mb-6 />
    <div font-bold text-xl>工具链</div>
    <div mt-3 text-sm opacity-70>cc-switch、CLIProxyAPI 与多模型切换</div>
  </div>
</div>

<!--
开场：这不是一场工具安利，而是分享一套更稳的 AI 使用方式。
-->

---
class: py-10
glowSeed: 100
---

# 第一章：Subagent 使用技巧

<span>把一个大而乱的任务，拆成一组清晰、可验收的小任务</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:flow-connection text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>并行探索</div>
    <div mt-3 text-sm opacity-75>让不同 subagent 分别调研方案、风险、竞品或技术路线</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:user-certification text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>专业分工</div>
    <div mt-3 text-sm opacity-75>让 reviewer、tester、writer、researcher 各做自己擅长的事</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:review text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>互相校验</div>
    <div mt-3 text-sm opacity-75>一个 agent 生成，另一个 agent 挑错、补边界、找证据</div>
  </div>
</div>

<div v-click mt-8 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:idea text-blue-300 text-3xl />
    <div text-xl font-bold>Subagent 的价值不是“更多 AI”，而是“更清楚的任务边界”。</div>
  </div>
</div>

---
layout: center
class: text-center
glowSeed: 175
---

# 什么时候该用 Subagent？

<div mt-8 text-4xl font-bold>
  任务越复杂，越不要让一个对话包办到底
</div>

<div v-click mt-6 text-5xl font-bold text-cyan-300>
  先拆角色，再合结果
</div>

<div v-click mt-10 grid grid-cols-3 gap-4 text-left>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:decision-tree text-yellow-300 text-4xl mb-3 />
    <div font-bold text-lg>有多条路线</div>
    <div text-sm opacity-70 mt-2>例如技术选型、产品方案、增长策略</div>
  </div>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:compare text-green-300 text-4xl mb-3 />
    <div font-bold text-lg>需要不同视角</div>
    <div text-sm opacity-70 mt-2>例如用户视角、工程视角、商业视角</div>
  </div>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:review text-blue-300 text-4xl mb-3 />
    <div font-bold text-lg>质量要求高</div>
    <div text-sm opacity-70 mt-2>例如代码审查、上线方案、对外材料</div>
  </div>
</div>

---
class: py-10
clicks: 4
glowSeed: 123
---

# 给 Subagent 的任务单

<span>派活的质量，决定回来的结果能不能直接用</span>

<div mt-8 grid grid-cols-5 gap-3>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-4 h-62>
    <div i-carbon:flag text-cyan-300 text-4xl mb-5 />
    <div font-bold text-xl>角色</div>
    <div mt-3 text-sm opacity-75>你是谁：研究员、评审、测试、写手</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-4 h-62>
    <div i-carbon:document text-green-300 text-4xl mb-5 />
    <div font-bold text-xl>输入</div>
    <div mt-3 text-sm opacity-75>背景、文件、链接、假设、已有结论</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-4 h-62>
    <div i-carbon:rule text-yellow-300 text-4xl mb-5 />
    <div font-bold text-xl>边界</div>
    <div mt-3 text-sm opacity-75>只做什么，不做什么，不能越界改动</div>
  </div>
  <div v-click border="2 solid violet-800" bg="violet-900/25" rounded-lg p-4 h-62>
    <div i-carbon:template text-violet-300 text-4xl mb-5 />
    <div font-bold text-xl>产出</div>
    <div mt-3 text-sm opacity-75>表格、清单、patch、结论、风险列表</div>
  </div>
  <div v-click border="2 solid rose-800" bg="rose-900/25" rounded-lg p-4 h-62>
    <div i-carbon:data-check text-rose-300 text-4xl mb-5 />
    <div font-bold text-xl>验收</div>
    <div mt-3 text-sm opacity-75>什么算完成，什么必须标注不确定</div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  <div text-cyan-300>你是 [角色]。请基于 [输入材料] 完成 [具体任务]。</div>
  <div mt-2>边界：[不做什么]。输出：[格式]。请标出风险、证据和不确定项。</div>
</div>

---
class: py-10
glowSeed: 180
---

# 示例：把任务拆给 3 个 Subagent

<div mt-8 grid grid-cols-2 gap-6>
  <div v-click border="2 solid red-800" bg="red-900/20" rounded-lg overflow-hidden>
    <div bg="red-800/35" px-4 py-3 flex items-center gap-2>
      <div i-carbon:warning-alt text-red-300 text-xl />
      <span font-bold>一个 agent 包办</span>
    </div>
    <div p-5 font-mono text-sm leading-6>
      <div>帮我评估这个新功能方案，</div>
      <div>顺便写 PRD、列风险、给排期。</div>
    </div>
    <div px-5 pb-5 text-sm opacity-70>
      问题：目标混杂，评估标准不清，结果容易看起来完整但很难落地。
    </div>
  </div>

  <div v-click border="2 solid green-800" bg="green-900/20" rounded-lg overflow-hidden>
    <div bg="green-800/35" px-4 py-3 flex items-center gap-2>
      <div i-carbon:flow-connection text-green-300 text-xl />
      <span font-bold>拆成 subagents</span>
    </div>
    <div p-5 font-mono text-sm leading-6>
      <div>Researcher：调研用户场景和竞品做法</div>
      <div>PM Reviewer：审查需求边界和价值假设</div>
      <div>Engineer：评估实现成本、依赖和风险</div>
      <div>Coordinator：合并结论，给最终建议</div>
    </div>
  </div>
</div>

<div v-click mt-8 flex items-center justify-center>
  <div bg="blue-900/25" border="2 solid blue-800" rounded-lg px-6 py-4 flex items-center gap-3>
    <div i-carbon:lightbulb text-blue-300 text-2xl />
    <div text-lg>先让各角色独立判断，再让 coordinator 汇总冲突和共识。</div>
  </div>
</div>

---
class: py-10
glowSeed: 205
---

# 第二章：Skills 使用技巧

<span>把临时提示词，升级成稳定、可复用的工作方法</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:book text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>经验说明书</div>
    <div mt-3 text-sm opacity-75>把某类任务的步骤、约束、检查点写进 Skill</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:tool-kit text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>工具入口</div>
    <div mt-3 text-sm opacity-75>告诉 AI 该用哪些脚本、模板、资产或外部工具</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:repeat text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>复用机制</div>
    <div mt-3 text-sm opacity-75>让团队不用每次从零解释“我们通常怎么做”</div>
  </div>
</div>

<div v-click mt-8 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:idea text-blue-300 text-3xl />
    <div text-xl font-bold>Prompt 解决一次任务，Skill 解决一类任务。</div>
  </div>
</div>

---
layout: center
class: text-center
glowSeed: 240
---

# 什么时候该用 Skill？

<div mt-8 text-4xl font-bold>
  只要你第三次复制同一段提示词
</div>

<div v-click mt-6 text-5xl font-bold text-cyan-300>
  就该考虑把它做成 Skill
</div>

<div v-click mt-10 grid grid-cols-3 gap-4 text-left>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:task text-yellow-300 text-4xl mb-3 />
    <div font-bold text-lg>流程固定</div>
    <div text-sm opacity-70 mt-2>例如写周报、做 code review、生成发布说明</div>
  </div>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:rule text-green-300 text-4xl mb-3 />
    <div font-bold text-lg>规范很多</div>
    <div text-sm opacity-70 mt-2>例如品牌语气、目录结构、安全边界</div>
  </div>
  <div bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div i-carbon:script text-blue-300 text-4xl mb-3 />
    <div font-bold text-lg>依赖资产</div>
    <div text-sm opacity-70 mt-2>例如模板、脚本、示例、参考文档</div>
  </div>
</div>

---
class: py-10
clicks: 6
glowSeed: 280
---

# 好 Skill 的 5 个要素

<span>不是把提示词写长，而是让能力变得可执行</span>

<div mt-8 grid grid-cols-5 gap-3>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-4 h-62>
    <div i-carbon:flag text-cyan-300 text-4xl mb-5 />
    <div font-bold text-xl>触发</div>
    <div mt-3 text-sm opacity-75>什么请求下应该使用这个 Skill</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-4 h-62>
    <div i-carbon:flow text-green-300 text-4xl mb-5 />
    <div font-bold text-xl>步骤</div>
    <div mt-3 text-sm opacity-75>先做什么、后做什么、遇到分支怎么办</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-4 h-62>
    <div i-carbon:warning-alt text-yellow-300 text-4xl mb-5 />
    <div font-bold text-xl>边界</div>
    <div mt-3 text-sm opacity-75>哪些情况不要用，哪些动作要谨慎</div>
  </div>
  <div v-click border="2 solid violet-800" bg="violet-900/25" rounded-lg p-4 h-62>
    <div i-carbon:folder text-violet-300 text-4xl mb-5 />
    <div font-bold text-xl>资产</div>
    <div mt-3 text-sm opacity-75>模板、脚本、参考资料、示例输入输出</div>
  </div>
  <div v-click border="2 solid rose-800" bg="rose-900/25" rounded-lg p-4 h-62>
    <div i-carbon:data-check text-rose-300 text-4xl mb-5 />
    <div font-bold text-xl>验收</div>
    <div mt-3 text-sm opacity-75>如何判断结果达标，哪些检查必须做</div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  <div text-cyan-300>Skill = 触发条件 + 执行步骤 + 使用边界 + 可复用资产 + 质量检查</div>
  <div mt-2>写 Skill 时，优先写“怎么判断”和“怎么做”，少写抽象口号。</div>
</div>

---
class: py-10
glowSeed: 320
---

# Subagent + Skills：组合用法

<span>Subagent 负责分工，Skills 负责方法</span>

<div mt-8 grid grid-cols-2 gap-6>
  <div v-click border="2 solid blue-800" bg="blue-900/25" rounded-lg overflow-hidden>
    <div bg="blue-800/35" px-4 py-3 flex items-center gap-2>
      <div i-carbon:flow-connection text-blue-300 text-xl />
      <span font-bold>没有 Skills</span>
    </div>
    <div p-5 flex flex-col gap-3 text-sm>
      <div>Reviewer 每次都要重新解释审查标准</div>
      <div>Researcher 每次都要重新定义调研范围</div>
      <div>Writer 每次都要重新对齐写作风格</div>
    </div>
  </div>

  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg overflow-hidden>
    <div bg="green-800/35" px-4 py-3 flex items-center gap-2>
      <div i-carbon:book text-green-300 text-xl />
      <span font-bold>配合 Skills</span>
    </div>
    <div p-5 flex flex-col gap-3 text-sm>
      <div>Reviewer 使用 code-review skill</div>
      <div>Researcher 使用 market-research skill</div>
      <div>Writer 使用 brand-writing skill</div>
    </div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  Coordinator：把任务拆给 3 个 subagents，并为每个 subagent 指定对应 skill、输入材料和验收标准。
</div>

---
class: py-10
clicks: 3
glowSeed: 250
---

# 上下文决定上限

<span>AI 不是读心术，它只能处理你给到的材料</span>

<div mt-6 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:data-view-alt text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>给材料</div>
    <div mt-3 text-sm opacity-75>文档、会议纪要、用户反馈、代码片段、数据样本</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:filter-edit text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>给边界</div>
    <div mt-3 text-sm opacity-75>哪些信息可信，哪些只是猜测，哪些不能使用</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:ibm-watson-discovery text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>给判断标准</div>
    <div mt-3 text-sm opacity-75>什么叫好：准确、简洁、有说服力、可执行</div>
  </div>
</div>

<div v-click mt-7 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:warning-alt text-amber-300 text-2xl />
    <div>
      <div font-bold>少量高质量上下文，通常比大量杂乱上下文更有效。</div>
      <div mt-1 text-sm opacity-70>先筛选，再让 AI 总结；先定义问题，再追加资料。</div>
    </div>
  </div>
</div>

---
class: py-10
glowSeed: 338
---

# 三段式工作流

<span>把一次对话变成可控流程</span>

<div mt-8 flex items-center justify-between>
  <div v-click w-75 border="2 solid blue-800" bg="blue-900/25" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:flow-connection text-blue-300 text-4xl />
      <div font-bold text-2xl>1. 拆解</div>
    </div>
    <div text-sm opacity-75>让 AI 提问、列计划、识别风险</div>
  </div>

  <div v-click i-carbon:arrow-right text-4xl text-zinc-400 />

  <div v-click w-75 border="2 solid green-800" bg="green-900/25" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:edit text-green-300 text-4xl />
      <div font-bold text-2xl>2. 生成</div>
    </div>
    <div text-sm opacity-75>让 AI 做初稿、变体、代码或清单</div>
  </div>

  <div v-click i-carbon:arrow-right text-4xl text-zinc-400 />

  <div v-click w-75 border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:checkmark-outline text-yellow-300 text-4xl />
      <div font-bold text-2xl>3. 审查</div>
    </div>
    <div text-sm opacity-75>让 AI 找漏洞，人做最终判断</div>
  </div>
</div>

<div v-click mt-10 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  先不要直接写最终答案。请先列出你需要确认的关键信息、可能的方案和风险点。
</div>

---
class: py-10
clicks: 3
glowSeed: 375
---

# 常用技巧 1：让 AI 先提问

<span>当需求不清楚时，不要急着让它生成</span>

<div mt-8 grid grid-cols-2 gap-6>
  <div v-click bg="white/6" border="2 solid white/8" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:question-answering text-cyan-300 text-4xl />
      <div font-bold text-xl>适用场景</div>
    </div>
    <div flex flex-col gap-3 text-sm>
      <div flex items-center gap-2><div i-carbon:checkmark text-green-300 />写方案、写 PRD、做汇报</div>
      <div flex items-center gap-2><div i-carbon:checkmark text-green-300 />分析复杂问题</div>
      <div flex items-center gap-2><div i-carbon:checkmark text-green-300 />没有把需求想完整的时候</div>
    </div>
  </div>
  <div v-click bg="black/35" border="2 solid white/8" rounded-lg p-5 font-mono text-sm leading-6>
    <div text-cyan-300>推荐提示词</div>
    <div mt-3>
      在开始生成前，请先向我提出最多 5 个关键问题。
      如果信息不足，请说明你会如何基于假设继续。
      等我回答后，再给出正式方案。
    </div>
  </div>
</div>

<div v-click mt-8 bg="green-900/25" border="2 solid green-800" rounded-lg px-5 py-4>
  <div flex items-center gap-3>
    <div i-carbon:result text-green-300 text-3xl />
    <div>
      <div font-bold>收益</div>
      <div text-sm opacity-75>减少误解，避免一上来就产出一大段方向错误的内容。</div>
    </div>
  </div>
</div>

---
class: py-10
clicks: 3
glowSeed: 411
---

# 常用技巧 2：要求多个版本

<span>不要只拿一个答案，拿一组可比较的选择</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:temperature-hot text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>保守版</div>
    <div mt-3 text-sm opacity-75>稳妥、清晰、风险低，适合正式场合</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:idea text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>创意版</div>
    <div mt-3 text-sm opacity-75>更有表达张力，适合探索和头脑风暴</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:chart-relationship text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>折中版</div>
    <div mt-3 text-sm opacity-75>平衡完整度、成本和落地难度</div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  请给出 3 个版本：稳妥版、创意版、极简版。用表格比较优点、风险和适用场景。
</div>

---
class: py-10
glowSeed: 512
---

# 常用技巧 3：反向审查

<span>让 AI 扮演挑剔的评审，比让它一直夸你好用</span>

<div mt-7 grid grid-cols-2 gap-6>
  <div v-click border="2 solid violet-800" bg="violet-900/25" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:review text-violet-300 text-4xl />
      <div font-bold text-xl>审查维度</div>
    </div>
    <div grid grid-cols-2 gap-3 text-sm>
      <div bg="black/25" rounded p-3>逻辑是否跳跃</div>
      <div bg="black/25" rounded p-3>事实是否可疑</div>
      <div bg="black/25" rounded p-3>有没有遗漏场景</div>
      <div bg="black/25" rounded p-3>表达是否含糊</div>
      <div bg="black/25" rounded p-3>风险是否低估</div>
      <div bg="black/25" rounded p-3>下一步是否可执行</div>
    </div>
  </div>

  <div v-click border="2 solid blue-800" bg="blue-900/25" rounded-lg p-5>
    <div flex items-center gap-3 mb-4>
      <div i-carbon:prompt-session text-blue-300 text-4xl />
      <div font-bold text-xl>推荐提示词</div>
    </div>
    <div bg="black/35" rounded-lg p-4 font-mono text-sm leading-6>
      请站在严苛评审的角度，指出这份内容中最可能被质疑的 5 个点。
      每个点给出原因、影响和修改建议。
    </div>
  </div>
</div>

<div v-click mt-8 flex justify-center>
  <div bg="amber-900/25" border="2 solid amber-800" rounded-lg px-6 py-4 flex items-center gap-3>
    <div i-carbon:warning-alt text-amber-300 text-2xl />
    <div>AI 可以帮你找问题，但不能替你承担判断责任。</div>
  </div>
</div>

---
class: py-10
glowSeed: 450
---

# 第三章：Harness 设计

<span>把任务进度从 AI 的“记忆”搬到文件里，跨会话、跨人、不断线</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:document text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>状态外置</div>
    <div mt-3 text-sm opacity-75>把目标、步骤、进度和中间结果写进 plan 文件，而不是只放在上下文窗口里</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:play-outline text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>过程可续</div>
    <div mt-3 text-sm opacity-75>每跑一步就回填一步；/clear 或重开会话后，读 plan 就能继续执行</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:share-knowledge text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>协作可交接</div>
    <div mt-3 text-sm opacity-75>把 HANDOFF 写成可直接粘贴的 prompt，下一位同事或下一个会话可以无缝接手</div>
  </div>
</div>

<div v-click mt-8 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:idea text-blue-300 text-3xl />
    <div text-xl font-bold>Harness 的价值不是“让 AI 记住更多”，而是让任务状态不再依赖 AI 记忆。</div>
  </div>
</div>

---
class: py-10
clicks: 4
glowSeed: 480
---

# Harness 的四要素

<span>四个动作，三个文件，一套约定</span>

<div mt-8 grid grid-cols-4 gap-3>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-4 h-62>
    <div i-carbon:document-add text-cyan-300 text-4xl mb-5 />
    <div font-bold text-xl>init</div>
    <div mt-3 text-sm opacity-75>拆步骤、画 scenario 表、写 Goal 和验收标准</div>
    <div mt-2 text-xs text-cyan-300 font-mono>→ plans/任务名.md</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-4 h-62>
    <div i-carbon:play-outline text-green-300 text-4xl mb-5 />
    <div font-bold text-xl>exec</div>
    <div mt-3 text-sm opacity-75>按 plan 逐步跑，跑完一步立刻回填数字 + 打勾</div>
    <div mt-2 text-xs text-green-300 font-mono>→ 修改 plan 文件</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-4 h-62>
    <div i-carbon:save text-yellow-300 text-4xl mb-5 />
    <div font-bold text-xl>checkpoint</div>
    <div mt-3 text-sm opacity-75>跑一段后写交接快照——进度 + 关键中间结果</div>
    <div mt-2 text-xs text-yellow-300 font-mono>→ HANDOFF.md</div>
  </div>
  <div v-click border="2 solid violet-800" bg="violet-900/25" rounded-lg p-4 h-62>
    <div i-carbon:copy text-violet-300 text-4xl mb-5 />
    <div font-bold text-xl>handoff</div>
    <div mt-3 text-sm opacity-75>写一段可整段粘贴的 prompt——下一会话零思考续上</div>
    <div mt-2 text-xs text-violet-300 font-mono>→ HANDOFF.md 顶部</div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-4 font-mono text-sm>
  <div text-cyan-300>三件套：plan（过程记录）+ HANDOFF（交接快照）+ report（最终结论）</div>
  <div mt-2>Harness 不是工具，是约定——把"写计划 / 跑一步回填 / 写交接"这套纪律显式化。</div>
</div>

---
class: py-10
clicks: 3
glowSeed: 520
---

# Harness 的三条设计原则

<span>好的 harness 不是写得详细，而是设计得对</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:document text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>文件即状态</div>
    <div mt-3 text-sm opacity-75>Markdown 是人类和 AI 的共同语言——可读、可 Edit、git diff 友好、零工具依赖</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:cube text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>步骤自包含</div>
    <div mt-3 text-sm opacity-75>每个 step 含"命令 + 验收标准 + 回填位置"，任意 AI 会话无需额外解释就能执行</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:checkmark-outline text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>原子回填</div>
    <div mt-3 text-sm opacity-75>"跑一步 → 回填一步"不可拆分——这是 harness 唯一不允许妥协的纪律</div>
  </div>
</div>

<div v-click mt-8 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:idea text-blue-300 text-3xl />
    <div text-xl font-bold>Harness 是底盘，不是轿车。OpenSpec 是特化，Superpowers 是社区打包——你自己也能设计。</div>
  </div>
</div>

---
class: py-10
clicks: 3
glowSeed: 545
---

# 三大反模式

<span>90% 的 harness 失败，都栽在这三个坑里</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid red-800" bg="red-900/20" rounded-lg p-5 h-72>
    <div i-carbon:close-outline text-red-300 text-5xl mb-5 />
    <div font-bold text-xl>Plan 写完不维护</div>
    <div mt-3 text-sm opacity-75>跑完不回填 → plan 成化石 → 下个会话读到假进度，重复劳动</div>
  </div>
  <div v-click border="2 solid red-800" bg="red-900/20" rounded-lg p-5 h-72>
    <div i-carbon:zoom-out text-red-300 text-5xl mb-5 />
    <div font-bold text-xl>Step 太抽象</div>
    <div mt-3 text-sm opacity-75>"把回测跑起来" → AI 还要回头问怎么跑。命令必须可粘贴。</div>
  </div>
  <div v-click border="2 solid red-800" bg="red-900/20" rounded-lg p-5 h-72>
    <div i-carbon:arrow-right text-red-300 text-5xl mb-5 />
    <div font-bold text-xl>HANDOFF 不具体</div>
    <div mt-3 text-sm opacity-75>"Phase 1 完成" → 下一会话还要分析。必须有一段可直接粘贴的 prompt。</div>
  </div>
</div>

<div v-click mt-8 bg="black/35" border="2 solid white/8" rounded-lg p-5 font-mono text-sm>
  <div text-cyan-300>记忆口诀</div>
  <div mt-2>state 不在脑子里，state 在 plan 里 &nbsp;|&nbsp; 跑一步，回一笔 &nbsp;|&nbsp; HANDOFF 写得越具体，下一个会话越省心</div>
</div>

---
class: py-10
glowSeed: 620
---

# 第四章：工具链使用技巧

<span>把模型、账号、代理和 CLI 工具管理起来，减少“今天又配环境”的成本</span>

<div mt-8 grid grid-cols-3 gap-4>
  <div v-click border="2 solid cyan-800" bg="cyan-900/25" rounded-lg p-5 h-72>
    <div i-carbon:switcher text-cyan-300 text-5xl mb-5 />
    <div font-bold text-xl>cc-switch</div>
    <div mt-3 text-sm opacity-75>管理 Claude Code、Codex、Gemini CLI 等工具的配置、Provider 和提示词</div>
  </div>
  <div v-click border="2 solid green-800" bg="green-900/25" rounded-lg p-5 h-72>
    <div i-carbon:api-1 text-green-300 text-5xl mb-5 />
    <div font-bold text-xl>CLIProxyAPI</div>
    <div mt-3 text-sm opacity-75>用统一接口承接 OpenAI、Gemini、Claude、Codex 兼容请求</div>
  </div>
  <div v-click border="2 solid yellow-800" bg="yellow-900/25" rounded-lg p-5 h-72>
    <div i-carbon:chart-line-data text-yellow-300 text-5xl mb-5 />
    <div font-bold text-xl>可观测切换</div>
    <div mt-3 text-sm opacity-75>把速度、稳定性、成本和可用性纳入日常选择</div>
  </div>
</div>

<div v-click mt-8 bg="white/6" border="2 solid white/8" rounded-lg p-5>
  <div flex items-center gap-3>
    <div i-carbon:idea text-blue-300 text-3xl />
    <div text-xl font-bold>工具链的目标不是炫技，而是让 AI CLI 可以稳定、快速、可替换。</div>
  </div>
</div>

---
layout: center
class: text-center
glow: bottom
glowSeed: 990
---

# Thank you

<div mt-8 text-2xl opacity-80>
  让 AI 成为稳定的协作者，而不是偶尔灵光的工具。
</div>
