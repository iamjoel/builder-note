# 精读 · 留存率

**「次月回来」只看那一个月，「次月起回来过」还要看之后的记录。**

[How the Retention Analysis chart calculates retention](https://amplitude.com/docs/analytics/charts/retention-analysis/retention-analysis-calculation) · Amplitude · 英文

对照原文的 **Return On** 和 **Return On or After**。先看同一批用户的两个分子。若某人第 4 天才回来，第 3 天的哪条曲线会计入他？

## 动手检验

假设某人 4 月首次存票，5 月没存，6 月才又存了一张新票。按自然月统计，观察到 6 月底。「仅次月」和「次月起至 6 月底」分别计入这个人吗？

**核对**　仅次月只看 5 月，不计入。第二项看 5 月和 6 月，计入一人。如果把 6 月的那次存票移到 5 月，两项都计入。若两个月各存一次，每项仍只算一人。

## 相关内容

[留存率](../../principles/retention/README.zh-CN.md) · [精读文章导航](README.zh-CN.md#持续受益)
