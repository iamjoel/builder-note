# 精读 · 存票提醒复盘

**只有先核对两组是否同样容易漏记，才能判断成功记录的差距有多可信。**

[Data Quality: Fundamental Building Blocks for Trustworthy A/B testing Analysis](https://www.microsoft.com/en-us/research/articles/data-quality-fundamental-building-blocks-for-trustworthy-a-b-testing-analysis/) · Microsoft Research · 英文

两组记录丢失的程度不同，可能改变实验结论。重点看作者怎样排查分组记录和数据缺失。

## 动手检验

从复盘的模拟数据中找出两组点过保存却没有成功记录的人。列出要补查的设备和服务器记录，再判断能否把差额归因于下载失败。

## 相关内容

[存票提醒复盘](../../cases/ticket-saving/README.zh-CN.md) · [精读文章导航](README.zh-CN.md#案例)
