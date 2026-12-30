# 交互设计

**好的交互让人知道下一步能做什么、操作有没有生效，改主意时也能轻松改回来。**

![从打开票夹到选两张票、改选和取票，最后试着只退一张。](./assets/topic-map.svg)

[票夹](#打开票夹) · [购票](#选两张票) · [改选](#核对和改选) · [取票](#收票和取票) · [退票](#如果行程有变)

试着买两张「落日爵士夜」的票。先顺着流程走一遍，再故意点错、离开页面、改一次订单，看看哪里需要猜。

## 打开票夹

把[第一次打开的空票夹](../empty-states/README.zh-CN.md#第一次打开票夹)和[筛选后空白的票夹](../empty-states/README.zh-CN.md#筛选后找不到票)放在一起。能分清哪个里面已经有票吗？下一步分别点哪里？

## 选两张票

- 搜索时选了两个人，到了购票页，[数量还是 2 吗](../defaults/README.zh-CN.md)？
- 周六场只剩 3 张票，连续点加号，能不能[选到超出余票的数量](../input-constraints/README.zh-CN.md)？
- 已经选了 A1。点列表里的「A2」这几个字，[点得中吗](../target-size/README.zh-CN.md)？再看[勾号和总价](../immediate-feedback/README.zh-CN.md)什么时候变。

## 核对和改选

切到订单摘要，A1 和 A2 旁边的[符号还是刚才的意思吗](../consistency/README.zh-CN.md#已选标记)？问完朋友再回来，还能看出[座位会保留多久](../system-status/README.zh-CN.md)吗？

试着[取消 A2](../reversible-actions/README.zh-CN.md)，看看 A1 还在不在。换成列表再试一次，刚才在座位图上学会的[操作](../consistency/README.zh-CN.md#操作结果)还能用吗？

## 收票和取票

故意把收票邮箱写成 `cat@`。[错误提示](../error-messages/README.zh-CN.md)能帮你直接补上缺的部分吗？如果要一次保存好几张票，看看[进度提示](../progress-indicators/README.zh-CN.md)能不能告诉你还差几张。

到了检票口，先给朋友看第一张票。别告诉他怎么翻页，看看他能不能[找到第二张票](../affordances/README.zh-CN.md)。

## 如果行程有变

假如朋友去不了，你只想退掉 A2。试着误选整笔订单，停在最后一次确认前。能[发现自己连 A1 也选上了](../error-prevention/README.zh-CN.md)吗？
