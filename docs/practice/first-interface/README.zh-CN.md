# 如何从零设计一个界面

**先让人用最简单的草图完成一件事，才能看出第一版界面需要哪些内容。**

你要为「落日爵士夜」做选座功能。朋友想用 400 元买两张周六的连座票。把草图交给他，看他能不能选好座位，说出要付多少钱。先做到核对订单这一步。

## 第一张纸上画什么？

先写下朋友要做的三个决定。每个决定画一张纸，填上具体数据。

| 朋友的问题 | 画什么 | 试一试 |
| --- | --- | --- |
| 周六还有两张票吗？ | 周五售完，周六余 3 张 | [要点开几场才能知道？](../../principles/information-architecture/README.zh-CN.md) |
| 哪两个座位挨着？ | 一排座位中只有 A1、A2、A5 可选 | [能分清空座和已售座位吗？](../../principles/non-color-cues/README.zh-CN.md#2-用符号标出座位状态) |
| 两张票会超预算吗？ | 已选 A1、A2，每张 180 元，合计 360 元 | [先看到单价还是总价？](../../principles/visual-hierarchy/README.zh-CN.md#2-突出总价保留计算过程) |

让朋友在纸上点选，你来换纸。选了 A1，就在座位上打勾，把总价写成 180 元。再点 A2 时，他会去哪里看[新的总价](../../principles/immediate-feedback/README.zh-CN.md#2-座位和总价一起变)？

## 哪些内容要放在一起？

如果朋友来回翻第二、三张纸才能确认座号和总价，试试把[订单摘要和座位图放在同一屏](../../principles/composition/README.zh-CN.md)。用黑白草图再走一遍。现在他能在改选时看到金额变化吗？

做一个能点的原型，先让朋友能选座、取消和核对订单。把窗口收窄到手机宽度，看看[两栏什么时候需要上下排列](../../principles/composition/README.zh-CN.md#2-窄屏上把两栏改成上下排列)。

## 如果买不到呢？

保留「余 3 张」，把空座换成 A1、A3、A5。朋友能看出没有连座吗？他想换场时，能[保留原来选的购票人数](../../principles/defaults/README.zh-CN.md)吗？

再让朋友选好座位，等[锁座倒计时](../../principles/system-status/README.zh-CN.md)结束。请他说出现在还能不能付款，以及下一步会点哪里。

## 什么时候开始定样式？

朋友能独立选座和改选后，再把两页反复用到的[间距、字号和颜色](../interface-styles/README.zh-CN.md)定下来。换一个没见过草图的人，用 [UI 设计的十个维度](../../principles/ui-design-dimensions/README.zh-CN.md)检查成品。记下他第一次停顿的位置，改一处再试。

这套练习借鉴了 Adam Wathan 和 Steve Schoger 在《Refactoring UI》第一章中从一个功能开始设计的方法。

[精读 · 如何从零设计一个界面](../../resources/reading/first-interface.zh-CN.md) 只用纸上草图，朋友能选到预算内的连座吗？
