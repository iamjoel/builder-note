# 精读 · 功能取舍

**判断一项功能能否推迟，要看受影响的人还有没有可靠的办法把事办完。**

[Decide When to Stop](https://basecamp.com/shapeup/3.5-chapter-14) · Ryan Singer · Basecamp · 英文

读《Shape Up》第 14 章「Scope hammering」列出的问题。哪些问题能帮你分清这是新版本引入的麻烦，还是用户原本就有的困难？哪些问题在追问后果？

## 动手检验

假设票务应用能确认 A2 的邀请没有发出去。团队想把自动重试留到下一版。先试手动重发，分别让发送人留在有网的地方和马上走进没有信号的入口。

如果发送人能及时发现失败并重发，这种场景下首版可以先用手动重试。如果人走了才显示失败，先查应用何时能发现问题，再看重发是否还来得及让 Mia 收到邀请。

## 相关内容

[功能取舍](../../principles/feature-prioritization/README.zh-CN.md) · [精读文章导航](README.zh-CN.md#产品设计)
