![小猫画草图，小兔挑色卡，小熊在一旁用电脑。](assets/banner.svg)

# Builder Note

我在这里记录怎样发现需求、策划和创作内容、把它送到读者面前，再用数据判断**它有没有帮上忙**。

[English](README.md) · 简体中文

[原则](#01-原则) · [实践](#02-实践) · [审美](#03-审美) · [案例](#04-案例) · [资源与工具](#05-资源与工具)

## 01 原则

[认知与表达](#认知与表达) · [研究与判断](#研究与判断) · [价值与增长](#价值与增长)

### 认知与表达

**让用户以最小的心智成本完成任务。**

<!-- 首行用相同的宽度提示，让按内容定宽的渲染器展开表格。其余各行保持两栏各占 50%。 -->
<table width="100%">
  <tr>
    <td width="600" align="left" valign="top">
      <a name="吸引注意"></a>
      <img src="docs/principles/relevance/assets/cover.svg" width="104" alt=""><br>
      <strong>吸引注意</strong>
      <p>让人一眼看出这件事和自己有什么关系。</p>
      <strong>通用</strong> <a href="docs/principles/relevance/README.zh-CN.md">相关性</a> · <a href="docs/principles/curiosity/README.zh-CN.md">好奇心</a><br>
      <strong>视觉</strong> <a href="docs/principles/scale/README.zh-CN.md">尺度</a> · <a href="docs/principles/visual-hierarchy/README.zh-CN.md">视觉层级</a><br>
      <strong>交互</strong> <a href="docs/principles/prompt-timing/README.zh-CN.md">提示时机</a><br>
      <strong>文字</strong> <a href="docs/principles/headlines/README.zh-CN.md">标题</a> · <a href="docs/principles/benefits/README.zh-CN.md">利益点</a>
    </td>
    <td width="600" align="left" valign="top">
      <a name="容易找到"></a>
      <a name="易于查找"></a>
      <img src="docs/principles/contrast/assets/cover.svg" width="104" alt=""><br>
      <strong>易于查找</strong>
      <p>快速找到眼下需要的信息。</p>
      <strong>通用</strong> <a href="docs/principles/information-architecture/README.zh-CN.md">信息架构</a> · <a href="docs/principles/information-grouping/README.zh-CN.md">信息分组</a> · <a href="docs/principles/contrast/README.zh-CN.md">对比</a><br>
      <strong>视觉</strong> <a href="docs/principles/similarity/README.zh-CN.md">相似律</a> · <a href="docs/principles/alignment/README.zh-CN.md">对齐</a> · <a href="docs/principles/balance/README.zh-CN.md">平衡</a> · <a href="docs/principles/whitespace/README.zh-CN.md">留白</a> · <a href="docs/principles/size-scales/README.zh-CN.md">间距与字号体系</a><br>
      <strong>交互</strong> <a href="docs/principles/filtering/README.zh-CN.md">筛选</a><br>
      <strong>文字</strong> <a href="docs/principles/lead-with-the-point/README.zh-CN.md">结论先行</a> · <a href="docs/principles/subheadings/README.zh-CN.md">小标题</a> · <a href="docs/principles/keywords/README.zh-CN.md">关键词突出</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="容易理解"></a>
      <a name="易于理解"></a>
      <a name="容易记住"></a>
      <img src="docs/principles/proximity/assets/cover.svg" width="104" alt=""><br>
      <strong>易于理解</strong>
      <p>看懂信息之间的关系，记住关键内容。</p>
      <strong>通用</strong> <a href="docs/principles/concision/README.zh-CN.md">简洁</a> · <a href="docs/principles/specificity/README.zh-CN.md">具体化</a> · <a href="docs/principles/consistency/README.zh-CN.md">一致性</a> · <a href="docs/principles/repetition/README.zh-CN.md">重复</a><br>
      <strong>视觉</strong> <a href="docs/principles/proximity/README.zh-CN.md">接近律</a> · <a href="docs/principles/depth/README.zh-CN.md">空间层次</a> · <a href="docs/principles/typography/README.zh-CN.md">字体排印</a> · <a href="docs/principles/text-contrast/README.zh-CN.md">文字对比度</a> · <a href="docs/principles/non-color-cues/README.zh-CN.md">颜色以外的提示</a> · <a href="docs/principles/ui-palette/README.zh-CN.md">界面色阶</a> · <a href="docs/principles/association/README.zh-CN.md">联想</a><br>
      <strong>交互</strong> <a href="docs/principles/spatial-continuity/README.zh-CN.md">空间连续性</a> · <a href="docs/principles/easing/README.zh-CN.md">缓动</a> · <a href="docs/principles/retrieval-practice/README.zh-CN.md">回忆练习</a><br>
      <strong>文字</strong> <a href="docs/principles/conversational-writing/README.zh-CN.md">口语化</a> · <a href="docs/principles/short-sentences/README.zh-CN.md">短句</a> · <a href="docs/principles/analogy/README.zh-CN.md">类比</a> · <a href="docs/principles/plain-language/README.zh-CN.md">避免术语</a> · <a href="docs/principles/storytelling/README.zh-CN.md">故事</a> · <a href="docs/principles/rhythm/README.zh-CN.md">节奏</a>
    </td>
    <td width="50%" align="left" valign="top">
      <a name="容易决策"></a>
      <a name="易于决策"></a>
      <a name="容易操作"></a>
      <a name="容易行动"></a>
      <img src="docs/principles/information-grouping/assets/cover.svg" width="104" alt=""><br>
      <strong>易于决策</strong>
      <p>看清选项的差别，做出选择并付诸行动。</p>
      <strong>通用</strong> <a href="docs/principles/progressive-disclosure/README.zh-CN.md">渐进披露</a> · <a href="docs/principles/recognition-over-recall/README.zh-CN.md">识别优于回忆</a> · <a href="docs/principles/fewer-options/README.zh-CN.md">减少选项</a> · <a href="docs/principles/next-step/README.zh-CN.md">明确下一步</a> · <a href="docs/principles/fewer-steps/README.zh-CN.md">减少步骤</a><br>
      <strong>视觉</strong> <a href="docs/principles/side-by-side-comparison/README.zh-CN.md">并排比较</a> · <a href="docs/principles/composition/README.zh-CN.md">构图</a><br>
      <strong>交互</strong> <a href="docs/principles/defaults/README.zh-CN.md">合理默认值</a> · <a href="docs/principles/affordances/README.zh-CN.md">可供性</a> · <a href="docs/principles/target-size/README.zh-CN.md">操作目标</a> · <a href="docs/principles/direct-manipulation/README.zh-CN.md">直接操作</a> · <a href="docs/principles/immediate-feedback/README.zh-CN.md">即时反馈</a><br>
      <strong>文字</strong> <a href="docs/principles/quantification/README.zh-CN.md">量化表达</a> · <a href="docs/principles/addressing-concerns/README.zh-CN.md">消除顾虑</a> · <a href="docs/principles/call-to-action/README.zh-CN.md">行动号召</a> · <a href="docs/principles/verb-first/README.zh-CN.md">动词优先</a> · <a href="docs/principles/instructions/README.zh-CN.md">明确指令</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a name="结果明确"></a>
      <a name="建立信任"></a>
      <img src="docs/principles/evidence/assets/cover.svg" width="104" alt=""><br>
      <strong>建立信任</strong>
      <p>能核实说法，也能确认事情的进展。</p>
      <strong>通用</strong> <a href="docs/principles/evidence/README.zh-CN.md">事实与证据</a> · <a href="docs/principles/transparency/README.zh-CN.md">透明度</a><br>
      <strong>视觉</strong> <a href="docs/principles/bar-baselines/README.zh-CN.md">柱状图的零基线</a><br>
      <strong>交互</strong> <a href="docs/principles/system-status/README.zh-CN.md">状态可见性</a> · <a href="docs/principles/empty-states/README.zh-CN.md">空状态</a> · <a href="docs/principles/progress-indicators/README.zh-CN.md">进度提示</a><br>
      <strong>文字</strong> <a href="docs/principles/data-context/README.zh-CN.md">数据的上下文</a>
    </td>
    <td width="50%" align="left" valign="top">
      <a name="容易纠正"></a>
      <a name="易于纠错"></a>
      <img src="docs/principles/reversible-actions/assets/cover.svg" width="104" alt=""><br>
      <strong>易于纠错</strong>
      <p>提前发现疏忽，出错后也能继续。</p>
      <strong>通用</strong> <a href="docs/principles/error-prevention/README.zh-CN.md">错误预防</a><br>
      <strong>视觉</strong> <a href="docs/principles/error-location/README.zh-CN.md">错误定位</a><br>
      <strong>交互</strong> <a href="docs/principles/reversible-actions/README.zh-CN.md">可逆操作</a> · <a href="docs/principles/input-constraints/README.zh-CN.md">输入约束</a><br>
      <strong>文字</strong> <a href="docs/principles/error-messages/README.zh-CN.md">错误提示</a>
    </td>
  </tr>
</table>

### 研究与判断

哪些人遇到了同一个问题？用[用户分群](docs/principles/audience-segmentation/README.zh-CN.md)判断谁需要帮助，谁已经完成了任务。

### 价值与增长

更多人点开提醒，就说明提醒有用吗？用[有效行动](docs/principles/meaningful-outcomes/README.zh-CN.md)区分看过说明、存好票和顺利入场。

<a name="02-设计与写作实践"></a>

## 02 实践

地下剧场信号弱，观众到了门口才发现打不开条码。以虚构演出「落日爵士夜」为例，从调研到复盘，试着做一条存票提醒。

| 阶段 | 要解决的问题 | 产出 |
| --- | --- | --- |
| [市场调研](docs/practice/research/README.zh-CN.md) | 观众以为已经存好票，还是应用出了问题？ | 需求判断 |
| [内容策划](docs/practice/planning/README.zh-CN.md) | 提醒要写给谁，怎样才算有用？ | 选题简报 |
| [内容创作](docs/practice/creation/README.zh-CN.md) | 票旁写哪一句，哪些说明可以展开？ | 提醒文案 |
| [分发与运营](docs/practice/operations/README.zh-CN.md) | 什么时候显示，什么时候撤下？ | 投放规则 |
| [数据分析与迭代](docs/practice/analytics/README.zh-CN.md) | 有多少人存好了票，下一次改哪里？ | 验证结果与下一步 |

先写下你预计会发生的变化，再看[存票提醒复盘](docs/cases/ticket-saving/README.zh-CN.md)里的模拟数据。

### 设计与写作

#### 从零开始

1. [如何从零设计一个界面](docs/practice/first-interface/README.zh-CN.md) · 用几张草图，请朋友试着选两张连座票。
2. [如何建立一套界面样式](docs/practice/interface-styles/README.zh-CN.md) · 沿用场次列表和订单摘要的样式，做一张电子票。

<a name="主题"></a>

#### 按主题学习

<table align="left">
  <tr>
    <td align="center" valign="top">
      <a href="docs/principles/visual-design/README.zh-CN.md" title="视觉设计">
        <img src="docs/principles/visual-design/assets/cover.svg" width="148" alt=""><br>
        视觉设计
      </a>
    </td>
    <td align="center" valign="top">
      <a href="docs/principles/layout-and-typography/README.zh-CN.md" title="布局与排版">
        <img src="docs/principles/layout-and-typography/assets/cover.svg" width="148" alt=""><br>
        布局与排版
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/principles/color-principles/README.zh-CN.md" title="如何配色">
        <img src="docs/principles/color-principles/assets/cover.svg" width="148" alt=""><br>
        配色
      </a>
    </td>
    <td align="center" valign="top">
      <a href="docs/principles/data-visualization/README.zh-CN.md" title="数据可视化">
        <img src="docs/principles/data-visualization/assets/cover.svg" width="148" alt=""><br>
        数据可视化
      </a>
    </td>
  </tr>
</table>
<table align="left">
  <tr>
    <td align="center" valign="top">
      <a href="docs/principles/interaction-design/README.zh-CN.md" title="交互设计">
        <img src="docs/principles/interaction-design/assets/cover.svg" width="148" alt=""><br>
        交互设计
      </a>
    </td>
    <td align="center" valign="top">
      <a href="docs/principles/motion/README.zh-CN.md" title="动效">
        <img src="docs/principles/motion/assets/cover.svg" width="148" alt=""><br>
        动效设计
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/practice/images-and-icons/README.zh-CN.md" title="图片与图标">
        <img src="docs/practice/images-and-icons/assets/cover.svg" width="148" alt=""><br>
        图片与图标
      </a>
    </td>
    <td align="center" valign="top">
      <a href="docs/principles/copywriting/README.zh-CN.md" title="文案写作">
        <img src="docs/principles/copywriting/assets/cover.svg" width="148" alt=""><br>
        文案写作
      </a>
    </td>
  </tr>
</table>
<br clear="all">

<a name="经典框架"></a>

#### 设计检查

- **走完一个流程** · 用 [UI 设计的十个维度](docs/principles/ui-design-dimensions/README.zh-CN.md)检查从选座到入场的每一步。
- **检查一屏界面** · 用[视觉设计五原则](docs/principles/visual-design-principles/README.zh-CN.md)看读者能否从场次列表找到选座入口。
- **检查一页图文** · 用[设计四原则](docs/principles/design-principles/README.zh-CN.md)看标题、插图和正文怎样配合。

## 03 审美

审美是**看出作品好在哪里**的能力。

<img align="right" src="docs/principles/color-and-mood/assets/cover.svg" width="94" alt="">

### 色彩与风格

从一张海报到一张票，哪些颜色和图案能让人认出同一场演出？

[颜色的三属性](docs/principles/color-properties/README.zh-CN.md) · [色彩搭配](docs/principles/color-schemes/README.zh-CN.md) · [从图片中取色](docs/principles/palette-extraction/README.zh-CN.md) · [颜色给人什么感觉？](docs/principles/color-and-mood/README.zh-CN.md) · [艺术指导](docs/principles/art-direction/README.zh-CN.md)

### 作品赏析

<table align="left">
  <tr>
    <td align="center" valign="top">
      <a href="docs/aesthetics/color-examples/README.zh-CN.md" title="优秀配色赏析">
        <img src="docs/aesthetics/color-examples/assets/cover.svg" width="148" alt=""><br>
        优秀配色赏析
      </a>
    </td>
    <td align="center" valign="top">
      <a href="docs/aesthetics/motion-examples/README.zh-CN.md" title="优秀动效赏析">
        <img src="docs/aesthetics/motion-examples/assets/cover.svg" width="148" alt=""><br>
        优秀动效赏析
      </a>
    </td>
  </tr>
</table>
<br clear="all">

### 设计拆解与练习

- 把[海边灯塔](docs/aesthetics/color-examples/README.zh-CN.md#2-突出重点)的橙红色塔顶和条纹换成蓝色，视线还会先落在灯塔上吗？
- 看看[发送按钮](docs/aesthetics/motion-examples/README.zh-CN.md#1-操作反馈)按下时的变化。要让人知道消息已经送达，还缺什么反馈？

## 04 案例

<img align="right" src="docs/aesthetics/assets/37signals-writing.svg" width="94" alt="">

- **优秀案例** · 读[37signals 的写作风格](docs/aesthetics/37signals-writing.zh-CN.md)，看作者如何用一个取舍讲清一个观点。
- **改造案例** · [一步步改造购票确认页](docs/aesthetics/checkout-redesign/README.zh-CN.md)，换一个预算，试着画出选中纸质票的页面。
- **实践复盘** · [存票提醒复盘](docs/cases/ticket-saving/README.zh-CN.md)中，更多人开始保存，为什么还要再查一步？

<br clear="all">

<a name="04-资源与工具"></a>

## 05 资源与工具

[插图素材库](assets/illustrations/README.md) · [创作工具](docs/resources/tools.zh-CN.md)

## 全部内容

- **01 原则**
  - [认知与表达](#认知与表达) · [研究与判断](#研究与判断) · [价值与增长](#价值与增长)
  - [吸引注意](#吸引注意) · [易于查找](#易于查找)
  - [易于理解](#易于理解) · [易于决策](#易于决策)
  - [建立信任](#建立信任) · [易于纠错](#易于纠错)
- **02 实践**
  - [市场调研](docs/practice/research/README.zh-CN.md) · [内容策划](docs/practice/planning/README.zh-CN.md) · [内容创作](docs/practice/creation/README.zh-CN.md) · [分发与运营](docs/practice/operations/README.zh-CN.md) · [数据分析与迭代](docs/practice/analytics/README.zh-CN.md)
  - [从零开始](#从零开始) · [按主题学习](#按主题学习) · [设计检查](#设计检查)
- **03 审美**
  - [色彩与风格](#色彩与风格) · [作品赏析](#作品赏析) · [设计拆解与练习](#设计拆解与练习)
- **04 案例**
  - [37signals 的写作风格](docs/aesthetics/37signals-writing.zh-CN.md) · [一步步改造购票确认页](docs/aesthetics/checkout-redesign/README.zh-CN.md) · [存票提醒复盘](docs/cases/ticket-saving/README.zh-CN.md)
- **05 资源与工具**
  - [插图素材库](assets/illustrations/README.md) · [创作工具](docs/resources/tools.zh-CN.md)
