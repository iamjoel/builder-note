![小猫画草图，小兔挑色卡，小熊在一旁用电脑。](assets/banner.svg)

# Builder Note

我在这里记录怎样发现需求、策划和创作内容、把它送到读者面前，再用数据判断**它有没有帮上忙**。

[English](README.md) · 简体中文

[原则](#01-原则) · [实践](#02-实践) · [审美](#03-审美) · [案例](#04-案例) · [资源与工具](#05-资源与工具)

## 01 原则

[认知与表达](#认知与表达) · [研究与判断](#研究与判断) · [价值与增长](#价值与增长)

### 认知与表达

让用户以**最小的心智成本**完成任务。

<!-- 首行用相同的宽度提示，让按内容定宽的渲染器展开表格。其余各行保持两栏各占 50%。 -->
<!-- 标签浮在左侧，列表缩进让链接换行后保持对齐，避免额外的单元格边框。 -->
<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="吸引注意"></a>
      <img src="docs/principles/relevance/assets/cover.svg" width="104" alt=""><br>
      <strong>吸引注意</strong>
      <p>让人一眼看出这件事和自己有什么关系。</p>
      <img align="left" src="assets/index/general.zh-CN.svg" alt="通用" width="32" height="24">
      <ul><ul><a href="docs/principles/relevance/README.zh-CN.md">相关性</a>&nbsp;· <a href="docs/principles/curiosity/README.zh-CN.md">好奇心</a></ul></ul>
      <img align="left" src="assets/index/visual.zh-CN.svg" alt="视觉" width="32" height="24">
      <ul><ul><a href="docs/principles/scale/README.zh-CN.md">尺度</a>&nbsp;· <a href="docs/principles/visual-hierarchy/README.zh-CN.md">视觉层级</a></ul></ul>
      <img align="left" src="assets/index/interaction.zh-CN.svg" alt="交互" width="32" height="24">
      <ul><ul><a href="docs/principles/prompt-timing/README.zh-CN.md">提示时机</a></ul></ul>
      <img align="left" src="assets/index/writing.zh-CN.svg" alt="文字" width="32" height="24">
      <ul><ul><a href="docs/principles/headlines/README.zh-CN.md">标题</a>&nbsp;· <a href="docs/principles/benefits/README.zh-CN.md">利益点</a></ul></ul>
    </td>
    <td width="600" align="left" valign="top">
      <a name="容易找到"></a>
      <a name="易于查找"></a>
      <img src="docs/principles/contrast/assets/cover.svg" width="104" alt=""><br>
      <strong>易于查找</strong>
      <p>快速找到眼下需要的信息。</p>
      <img align="left" src="assets/index/general.zh-CN.svg" alt="通用" width="32" height="24">
      <ul><ul><a href="docs/principles/information-architecture/README.zh-CN.md">信息架构</a>&nbsp;· <a href="docs/principles/information-grouping/README.zh-CN.md">信息分组</a>&nbsp;· <a href="docs/principles/contrast/README.zh-CN.md">对比</a></ul></ul>
      <img align="left" src="assets/index/visual.zh-CN.svg" alt="视觉" width="32" height="24">
      <ul><ul><a href="docs/principles/similarity/README.zh-CN.md">相似律</a>&nbsp;· <a href="docs/principles/alignment/README.zh-CN.md">对齐</a>&nbsp;· <a href="docs/principles/balance/README.zh-CN.md">平衡</a>&nbsp;· <a href="docs/principles/whitespace/README.zh-CN.md">留白</a>&nbsp;· <a href="docs/principles/size-scales/README.zh-CN.md">间距与字号体系</a>&nbsp;· <a href="docs/principles/error-location/README.zh-CN.md">错误定位</a></ul></ul>
      <img align="left" src="assets/index/interaction.zh-CN.svg" alt="交互" width="32" height="24">
      <ul><ul><a href="docs/principles/filtering/README.zh-CN.md">筛选</a>&nbsp;· <a href="docs/principles/empty-states/README.zh-CN.md">空状态</a></ul></ul>
      <img align="left" src="assets/index/writing.zh-CN.svg" alt="文字" width="32" height="24">
      <ul><ul><a href="docs/principles/lead-with-the-point/README.zh-CN.md">结论先行</a>&nbsp;· <a href="docs/principles/subheadings/README.zh-CN.md">小标题</a>&nbsp;· <a href="docs/principles/keywords/README.zh-CN.md">关键词突出</a></ul></ul>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="容易理解"></a>
      <a name="易于理解"></a>
      <a name="容易记住"></a>
      <a name="结果明确"></a>
      <a name="建立信任"></a>
      <img src="docs/principles/proximity/assets/cover.svg" width="104" alt=""><br>
      <strong>易于理解</strong>
      <p>看懂信息之间的关系，记住关键内容。</p>
      <img align="left" src="assets/index/general.zh-CN.svg" alt="通用" width="32" height="24">
      <ul><ul><a href="docs/principles/concision/README.zh-CN.md">简洁</a>&nbsp;· <a href="docs/principles/specificity/README.zh-CN.md">具体化</a>&nbsp;· <a href="docs/principles/consistency/README.zh-CN.md">一致性</a>&nbsp;· <a href="docs/principles/repetition/README.zh-CN.md">重复</a>&nbsp;· <a href="docs/principles/evidence/README.zh-CN.md">事实与证据</a>&nbsp;· <a href="docs/principles/transparency/README.zh-CN.md">透明度</a></ul></ul>
      <img align="left" src="assets/index/visual.zh-CN.svg" alt="视觉" width="32" height="24">
      <ul><ul><a href="docs/principles/proximity/README.zh-CN.md">接近律</a>&nbsp;· <a href="docs/principles/depth/README.zh-CN.md">空间层次</a>&nbsp;· <a href="docs/principles/typography/README.zh-CN.md">字体排印</a>&nbsp;· <a href="docs/principles/text-contrast/README.zh-CN.md">文字对比度</a>&nbsp;· <a href="docs/principles/non-color-cues/README.zh-CN.md">颜色以外的提示</a>&nbsp;· <a href="docs/principles/ui-palette/README.zh-CN.md">界面色阶</a>&nbsp;· <a href="docs/principles/association/README.zh-CN.md">联想</a>&nbsp;· <a href="docs/principles/bar-baselines/README.zh-CN.md">柱状图的零基线</a></ul></ul>
      <img align="left" src="assets/index/interaction.zh-CN.svg" alt="交互" width="32" height="24">
      <ul><ul><a href="docs/principles/spatial-continuity/README.zh-CN.md">空间连续性</a>&nbsp;· <a href="docs/principles/easing/README.zh-CN.md">缓动</a>&nbsp;· <a href="docs/principles/retrieval-practice/README.zh-CN.md">回忆练习</a>&nbsp;· <a href="docs/principles/system-status/README.zh-CN.md">状态可见性</a>&nbsp;· <a href="docs/principles/progress-indicators/README.zh-CN.md">进度提示</a></ul></ul>
      <img align="left" src="assets/index/writing.zh-CN.svg" alt="文字" width="32" height="24">
      <ul><ul><a href="docs/principles/conversational-writing/README.zh-CN.md">口语化</a>&nbsp;· <a href="docs/principles/short-sentences/README.zh-CN.md">短句</a>&nbsp;· <a href="docs/principles/analogy/README.zh-CN.md">类比</a>&nbsp;· <a href="docs/principles/plain-language/README.zh-CN.md">避免术语</a>&nbsp;· <a href="docs/principles/storytelling/README.zh-CN.md">故事</a>&nbsp;· <a href="docs/principles/rhythm/README.zh-CN.md">节奏</a>&nbsp;· <a href="docs/principles/data-context/README.zh-CN.md">数据的上下文</a></ul></ul>
    </td>
    <td width="50%" align="left" valign="top">
      <a name="容易决策"></a>
      <a name="易于决策"></a>
      <a name="容易操作"></a>
      <a name="容易行动"></a>
      <a name="易于行动"></a>
      <a name="容易纠正"></a>
      <a name="易于纠错"></a>
      <img src="docs/principles/consistency/assets/cover.svg" width="104" alt=""><br>
      <strong>易于行动</strong>
      <p>看清选项的差别，做出选择，轻松完成下一步。</p>
      <img align="left" src="assets/index/general.zh-CN.svg" alt="通用" width="32" height="24">
      <ul><ul><a href="docs/principles/progressive-disclosure/README.zh-CN.md">渐进披露</a>&nbsp;· <a href="docs/principles/recognition-over-recall/README.zh-CN.md">识别优于回忆</a>&nbsp;· <a href="docs/principles/fewer-options/README.zh-CN.md">减少选项</a>&nbsp;· <a href="docs/principles/next-step/README.zh-CN.md">明确下一步</a>&nbsp;· <a href="docs/principles/fewer-steps/README.zh-CN.md">减少步骤</a>&nbsp;· <a href="docs/principles/error-prevention/README.zh-CN.md">错误预防</a></ul></ul>
      <img align="left" src="assets/index/visual.zh-CN.svg" alt="视觉" width="32" height="24">
      <ul><ul><a href="docs/principles/side-by-side-comparison/README.zh-CN.md">并排比较</a>&nbsp;· <a href="docs/principles/composition/README.zh-CN.md">构图</a></ul></ul>
      <img align="left" src="assets/index/interaction.zh-CN.svg" alt="交互" width="32" height="24">
      <ul><ul><a href="docs/principles/defaults/README.zh-CN.md">合理默认值</a>&nbsp;· <a href="docs/principles/affordances/README.zh-CN.md">可供性</a>&nbsp;· <a href="docs/principles/target-size/README.zh-CN.md">操作目标</a>&nbsp;· <a href="docs/principles/direct-manipulation/README.zh-CN.md">直接操作</a>&nbsp;· <a href="docs/principles/immediate-feedback/README.zh-CN.md">即时反馈</a>&nbsp;· <a href="docs/principles/reversible-actions/README.zh-CN.md">可逆操作</a>&nbsp;· <a href="docs/principles/input-constraints/README.zh-CN.md">输入约束</a></ul></ul>
      <img align="left" src="assets/index/writing.zh-CN.svg" alt="文字" width="32" height="24">
      <ul><ul><a href="docs/principles/quantification/README.zh-CN.md">量化表达</a>&nbsp;· <a href="docs/principles/addressing-concerns/README.zh-CN.md">消除顾虑</a>&nbsp;· <a href="docs/principles/call-to-action/README.zh-CN.md">行动号召</a>&nbsp;· <a href="docs/principles/verb-first/README.zh-CN.md">动词优先</a>&nbsp;· <a href="docs/principles/instructions/README.zh-CN.md">明确指令</a>&nbsp;· <a href="docs/principles/error-messages/README.zh-CN.md">错误提示</a></ul></ul>
    </td>
  </tr>
</table>

### 研究与判断

**先弄清谁遇到了什么问题，再用证据检验自己的判断。**

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="界定问题"></a>
      <img src="docs/principles/user-tasks/assets/cover.svg" width="104" alt=""><br>
      <strong>界定问题</strong>
      <p>谁想做成什么事，现在靠什么办法？</p>
      <a href="docs/principles/user-tasks/README.zh-CN.md">用户任务</a> · <a href="docs/principles/audience-segmentation/README.zh-CN.md">用户分群</a> · <a href="docs/principles/alternatives/README.zh-CN.md">替代方案</a>
    </td>
    <td width="600" align="left" valign="top">
      <a name="收集证据"></a>
      <img src="docs/principles/behavioral-interviews/assets/cover.svg" width="104" alt=""><br>
      <strong>收集证据</strong>
      <p>听人讲上次的经历，再看他实际怎么做。</p>
      <a href="docs/principles/behavioral-interviews/README.zh-CN.md">行为访谈</a> · <a href="docs/principles/task-observation/README.zh-CN.md">任务观察</a> · <a href="docs/principles/sampling-bias/README.zh-CN.md">抽样偏差</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="核实证据"></a>
      <img src="docs/principles/cross-checking/assets/cover.svg" width="104" alt=""><br>
      <strong>核实证据</strong>
      <p>不同来源说法一致吗？还有什么解释？</p>
      <a href="docs/principles/cross-checking/README.zh-CN.md">交叉验证</a> · <a href="docs/principles/counterexamples/README.zh-CN.md">反例</a> · <a href="docs/principles/alternative-explanations/README.zh-CN.md">其他解释</a>
    </td>
    <td width="50%" align="left" valign="top">
      <a name="验证判断"></a>
      <img src="docs/principles/testable-hypotheses/assets/cover.svg" width="104" alt=""><br>
      <strong>验证判断</strong>
      <p>什么结果会让你改变原来的决定？</p>
      <a href="docs/principles/testable-hypotheses/README.zh-CN.md">可检验的假设</a> · <a href="docs/principles/control-groups/README.zh-CN.md">对照组</a> · <a href="docs/principles/decision-thresholds/README.zh-CN.md">决策门槛</a>
    </td>
  </tr>
</table>

### 价值与增长

**看有多少人真正受益，以及下次遇到同样的问题时，他们还愿不愿意用。**

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="明确价值"></a>
      <img src="docs/principles/meaningful-outcomes/assets/cover.svg" width="104" alt=""><br>
      <strong>明确价值</strong>
      <p>换一种做法，读者能多解决什么问题？</p>
      <a href="docs/principles/value-proposition/README.zh-CN.md">价值主张</a> · <a href="docs/principles/user-costs/README.zh-CN.md">使用成本</a> · <a href="docs/principles/meaningful-outcomes/README.zh-CN.md">有效行动</a>
    </td>
    <td width="600" align="left" valign="top">
      <a name="触达用户"></a>
      <img src="docs/principles/channel-fit/assets/cover.svg" width="104" alt=""><br>
      <strong>触达用户</strong>
      <p>在哪里提醒才来得及，又不会反复打扰？</p>
      <a href="docs/principles/channel-fit/README.zh-CN.md">渠道选择</a> · <a href="docs/principles/reach/README.zh-CN.md">触达率</a> · <a href="docs/principles/frequency-capping/README.zh-CN.md">频次控制</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="改善转化"></a>
      <img src="docs/principles/funnel-analysis/assets/cover.svg" width="104" alt=""><br>
      <strong>改善转化</strong>
      <p>人们在哪一步停下？改动有没有副作用？</p>
      <a href="docs/principles/conversion-rates/README.zh-CN.md">转化率</a> · <a href="docs/principles/funnel-analysis/README.zh-CN.md">漏斗分析</a> · <a href="docs/principles/guardrail-metrics/README.zh-CN.md">护栏指标</a>
    </td>
    <td width="50%" align="left" valign="top">
      <a name="持续受益"></a>
      <img src="docs/principles/retention/assets/cover.svg" width="104" alt=""><br>
      <strong>持续受益</strong>
      <p>下次有同样的需求，哪些人还会回来？</p>
      <a href="docs/principles/repeat-use/README.zh-CN.md">复用场景</a> · <a href="docs/principles/retention/README.zh-CN.md">留存率</a> · <a href="docs/principles/cohort-analysis/README.zh-CN.md">同期群分析</a>
    </td>
  </tr>
</table>

<a name="02-设计与写作实践"></a>

## 02 实践

**跟着一条存票提醒，从发现问题走到验证效果。**

在虚构演出「落日爵士夜」的地下剧场，观众到了门口才发现没信号，打不开条码。怎样帮他们提前做好准备？

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <img src="docs/practice/research/assets/cover.svg" width="104" alt=""><br>
      <strong>发现需求</strong>
      <p>观众以为票已经存好，还是应用出了问题？</p>
      <strong>方法</strong> <a href="docs/practice/research/README.zh-CN.md">市场调研</a><br>
      <strong>产出</strong> <a href="docs/practice/research/README.zh-CN.md#给策划留下什么">需求判断</a>
    </td>
    <td width="600" align="left" valign="top">
      <img src="docs/practice/planning/assets/cover.svg" width="104" alt=""><br>
      <strong>写出提醒</strong>
      <p>票旁写哪一句，哪些说明可以展开？</p>
      <strong>方法</strong> <a href="docs/practice/planning/README.zh-CN.md">内容策划</a> · <a href="docs/practice/creation/README.zh-CN.md">内容创作</a><br>
      <strong>产出</strong> <a href="docs/practice/planning/README.zh-CN.md#选题简报">选题简报</a> · <a href="docs/practice/creation/README.zh-CN.md#票旁边留哪一句">提醒文案</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <img src="docs/practice/operations/assets/cover.svg" width="104" alt=""><br>
      <strong>安排分发</strong>
      <p>提醒给谁看，什么时候撤下？</p>
      <strong>方法</strong> <a href="docs/practice/operations/README.zh-CN.md">分发与运营</a><br>
      <strong>产出</strong> <a href="docs/practice/operations/README.zh-CN.md#谁会看到提醒">展示条件</a> · <a href="docs/practice/operations/README.zh-CN.md#什么时候停止">停止规则</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/practice/analytics/assets/cover.svg" width="104" alt=""><br>
      <strong>评估效果</strong>
      <p>有多少人存好了票，下一次改哪里？</p>
      <strong>方法</strong> <a href="docs/practice/analytics/README.zh-CN.md">数据分析与迭代</a><br>
      <strong>产出</strong> <a href="docs/practice/analytics/README.zh-CN.md#24-小时存票成功率怎么算">存票成功率</a> · <a href="docs/practice/analytics/README.zh-CN.md#看到差异下一次改什么">下一步试验</a>
    </td>
  </tr>
</table>

先写下你预计会发生的变化，再对照[存票提醒复盘](docs/cases/ticket-saving/README.zh-CN.md)中的模拟结果。

### 设计与写作

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="从零开始"></a>
      <img src="docs/practice/first-interface/assets/cover.svg" width="104" alt=""><br>
      <strong>从零开始</strong>
      <p>先画出选座流程，再把样式用到电子票上。</p>
      <strong>原型</strong> <a href="docs/practice/first-interface/README.zh-CN.md">如何从零设计一个界面</a><br>
      <strong>样式</strong> <a href="docs/practice/interface-styles/README.zh-CN.md">如何建立一套界面样式</a>
    </td>
    <td width="600" align="left" valign="top">
      <a name="经典框架"></a>
      <a name="设计检查"></a>
      <img src="docs/practice/interface-styles/assets/cover.svg" width="104" alt=""><br>
      <strong>设计检查</strong>
      <p>从一页图文到整个购票流程，逐项检查。</p>
      <strong>页面</strong> <a href="docs/principles/design-principles/README.zh-CN.md">设计四原则</a> · <a href="docs/principles/visual-design-principles/README.zh-CN.md">视觉设计五原则</a><br>
      <strong>流程</strong> <a href="docs/principles/ui-design-dimensions/README.zh-CN.md">UI 设计的十个维度</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="主题"></a>
      <a name="按主题学习"></a>
      <img src="docs/principles/visual-design/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/visual-design/README.zh-CN.md">视觉设计</a></strong>
      <p>从海报到订单，读者每一步先看哪里？</p>
      <a href="docs/principles/visual-design/README.zh-CN.md#1-保留海报上容易辨认的图案">选演出</a> · <a href="docs/principles/visual-design/README.zh-CN.md#3-挑座位核对总价">核对总价</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/layout-and-typography/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/layout-and-typography/README.zh-CN.md">布局与排版</a></strong>
      <p>同一份场次列表，在手机上还能读清吗？</p>
      <a href="docs/principles/layout-and-typography/README.zh-CN.md#2-按行配对按列对齐">行内对齐</a> · <a href="docs/principles/layout-and-typography/README.zh-CN.md#怎么检验">手机排版</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/color-principles/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/color-principles/README.zh-CN.md">如何配色</a></strong>
      <p>怎样让人认出周六场，分清哪些座位能选？</p>
      <a href="docs/principles/color-principles/README.zh-CN.md#2-在票面突出场次日期">区分场次</a> · <a href="docs/principles/color-principles/README.zh-CN.md#3-让图例和座区一一对应">识别空座</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/data-visualization/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/data-visualization/README.zh-CN.md">数据可视化</a></strong>
      <p>周六多卖了票，能说周六更受欢迎吗？</p>
      <a href="docs/principles/data-visualization/README.zh-CN.md#1-把销量差写进图表标题">写图表标题</a> · <a href="docs/principles/data-visualization/README.zh-CN.md#2-用相同的刻度画两根横柱">核对比例</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/interaction-design/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/interaction-design/README.zh-CN.md">交互设计</a></strong>
      <p>试着选两张票，再单独退掉其中一张。</p>
      <a href="docs/principles/interaction-design/README.zh-CN.md#3-核对和改选">核对和改选</a> · <a href="docs/principles/interaction-design/README.zh-CN.md#5-退票前列出受影响的座位">退票</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/motion/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/motion/README.zh-CN.md">动效</a></strong>
      <p>从点中座位到切换门票，怎样让人跟得上？</p>
      <a href="docs/principles/motion/README.zh-CN.md#1-让反馈跟上点击">反馈时机</a> · <a href="docs/principles/motion/README.zh-CN.md#2-围绕要核对的座位放大">缩放中心</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <img src="docs/practice/images-and-icons/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/practice/images-and-icons/README.zh-CN.md">图片与图标</a></strong>
      <p>把海报缩成图标，还能认出是哪场演出吗？</p>
      <a href="docs/practice/images-and-icons/README.zh-CN.md#在列表里认得出演出吗">列表缩略图</a> · <a href="docs/practice/images-and-icons/README.zh-CN.md#到了检票口能找到票吗">票夹图标</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/principles/copywriting/assets/cover.svg" width="104" alt=""><br>
      <strong><a href="docs/principles/copywriting/README.zh-CN.md">文案写作</a></strong>
      <p>演出临时改期，能来和不能来的人分别要做什么？</p>
      <a href="docs/principles/copywriting/README.zh-CN.md#1-在标题里交代变化">邮件标题</a> · <a href="docs/principles/copywriting/README.zh-CN.md#2-按读者的选择分开写正文">分情况说明</a>
    </td>
  </tr>
</table>

## 03 审美

**看清作品好在哪里，试着改变一个细节，判断效果为什么不同。**

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="色彩与风格"></a>
      <img src="docs/principles/color-and-mood/assets/cover.svg" width="104" alt=""><br>
      <strong>色彩与风格</strong>
      <p>同一张海报换一组颜色，气氛会怎样变？</p>
      <strong>基础</strong> <a href="docs/principles/color-properties/README.zh-CN.md">颜色的三属性</a> · <a href="docs/principles/color-schemes/README.zh-CN.md">色彩搭配</a><br>
      <strong>感受</strong> <a href="docs/principles/color-and-mood/README.zh-CN.md">颜色给人什么感觉？</a>
    </td>
    <td width="600" align="left" valign="top">
      <img src="docs/principles/art-direction/assets/cover.svg" width="104" alt=""><br>
      <strong>保持辨识度</strong>
      <p>从海报到票面，哪些颜色和图案值得保留？</p>
      <strong>颜色</strong> <a href="docs/principles/palette-extraction/README.zh-CN.md">从图片中取色</a><br>
      <strong>图案</strong> <a href="docs/principles/art-direction/README.zh-CN.md">艺术指导</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="作品赏析"></a>
      <a name="设计拆解与练习"></a>
      <img src="docs/aesthetics/color-examples/assets/cover.svg" width="104" alt=""><br>
      <strong>配色赏析</strong>
      <p>把灯塔的橙红色换成蓝色，视线还会先落在那里吗？</p>
      <strong>作品</strong> <a href="docs/aesthetics/color-examples/README.zh-CN.md">优秀配色赏析</a><br>
      <strong>练习</strong> <a href="docs/aesthetics/color-examples/README.zh-CN.md#2-突出重点">海边灯塔</a> · <a href="docs/aesthetics/color-examples/README.zh-CN.md#3-区分信息">地铁换乘图</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/aesthetics/motion-examples/assets/cover.svg" width="104" alt=""><br>
      <strong>动效赏析</strong>
      <p>按钮按下了，怎样才能知道消息已经送达？</p>
      <strong>作品</strong> <a href="docs/aesthetics/motion-examples/README.zh-CN.md">优秀动效赏析</a><br>
      <strong>练习</strong> <a href="docs/aesthetics/motion-examples/README.zh-CN.md#1-操作反馈">发送按钮</a> · <a href="docs/aesthetics/motion-examples/README.zh-CN.md#2-状态变化">上传完成</a>
    </td>
  </tr>
</table>

## 04 案例

**跟着具体的取舍，看看作者为什么这样改，又怎样检验结果。**

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <img src="docs/aesthetics/assets/37signals-writing.svg" width="104" alt=""><br>
      <strong>作品拆解</strong>
      <p>作者怎样突出一个观点？设计师怎样让人看清总价？</p>
      <strong>写作</strong> <a href="docs/aesthetics/37signals-writing.zh-CN.md">37signals 的写作风格</a><br>
      <strong>改造</strong> <a href="docs/aesthetics/checkout-redesign/README.zh-CN.md">一步步改造购票确认页</a><br>
      <strong>练习</strong> <a href="docs/aesthetics/checkout-redesign/README.zh-CN.md#换个预算自己画一遍">换个预算，自己画一遍</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/cases/ticket-saving/assets/cover.svg" width="104" alt=""><br>
      <strong>实践复盘</strong>
      <p>更多人开始存票。查不到成功记录，就能说下载失败了吗？</p>
      <strong>案例</strong> <a href="docs/cases/ticket-saving/README.zh-CN.md">存票提醒复盘</a><br>
      <strong>分析</strong> <a href="docs/cases/ticket-saving/README.zh-CN.md#哪个结果出乎意料">核对人数</a> · <a href="docs/cases/ticket-saving/README.zh-CN.md#是提醒让下载更容易失败吗">排查原因</a><br>
      <strong>决策</strong> <a href="docs/cases/ticket-saving/README.zh-CN.md#下一场怎么决定">下一场怎么做</a>
    </td>
  </tr>
</table>

<a name="04-资源与工具"></a>

## 05 资源与工具

**复用已有素材和方法，把时间留给需要判断的地方。**

<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <img src="assets/illustrations/cover.svg" width="104" alt=""><br>
      <strong>插图素材</strong>
      <p>选一个角色，搭配现成的元素和对比模板。</p>
      <strong>素材库</strong> <a href="assets/illustrations/README.md">插图素材库</a><br>
      <strong>分类</strong> <a href="assets/illustrations/README.md#characters">角色</a> · <a href="assets/illustrations/README.md#elements">元素</a> · <a href="assets/illustrations/README.md#templates">模板</a>
    </td>
    <td width="50%" align="left" valign="top">
      <img src="docs/resources/assets/tools.svg" width="104" alt=""><br>
      <strong>界面评审</strong>
      <p>挑出最影响用户任务的一处，试着用工具改进。</p>
      <strong>工具</strong> <a href="docs/resources/tools.zh-CN.md">创作工具</a><br>
      <strong>用法</strong> <a href="docs/resources/impeccable.zh-CN.md">用 Impeccable 评审和改进界面</a>
    </td>
  </tr>
</table>

## 全部内容

- **01 原则**
  - **[认知与表达](#认知与表达)** [吸引注意](#吸引注意) · [易于查找](#易于查找) · [易于理解](#易于理解) · [易于行动](#易于行动)
  - **[研究与判断](#研究与判断)** [界定问题](#界定问题) · [收集证据](#收集证据) · [核实证据](#核实证据) · [验证判断](#验证判断)
  - **[价值与增长](#价值与增长)** [明确价值](#明确价值) · [触达用户](#触达用户) · [改善转化](#改善转化) · [持续受益](#持续受益)
- **02 实践**
  - [市场调研](docs/practice/research/README.zh-CN.md) · [内容策划](docs/practice/planning/README.zh-CN.md) · [内容创作](docs/practice/creation/README.zh-CN.md) · [分发与运营](docs/practice/operations/README.zh-CN.md) · [数据分析与迭代](docs/practice/analytics/README.zh-CN.md)
  - [从零开始](#从零开始) · [按主题学习](#按主题学习) · [设计检查](#设计检查)
- **03 审美**
  - [色彩与风格](#色彩与风格) · [作品赏析](#作品赏析) · [设计拆解与练习](#设计拆解与练习)
- **04 案例**
  - [37signals 的写作风格](docs/aesthetics/37signals-writing.zh-CN.md) · [一步步改造购票确认页](docs/aesthetics/checkout-redesign/README.zh-CN.md) · [存票提醒复盘](docs/cases/ticket-saving/README.zh-CN.md)
- **05 资源与工具**
  - [插图素材库](assets/illustrations/README.md) · [创作工具](docs/resources/tools.zh-CN.md) · [用 Impeccable 评审和改进界面](docs/resources/impeccable.zh-CN.md)
