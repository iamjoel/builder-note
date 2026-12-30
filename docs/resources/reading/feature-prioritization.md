# Reading Guide · Feature Prioritization

**A feature can wait when the people it would help still have a reliable way to finish the task.**

[Decide When to Stop](https://basecamp.com/shapeup/3.5-chapter-14) · Ryan Singer · Basecamp · English

Read the questions under “Scope hammering” in Chapter 14 of Shape Up. Which questions help you separate a problem the release introduces from one people already face? Which ask how much harm it could cause?

## Try it

Suppose the ticket app can tell that an invitation for A2 never went out. The team wants to defer automatic retries. Test a manual retry first with the sender still online, then with the sender about to lose reception.

If the sender can spot the failure and resend in time, the first release can rely on manual retries in that setting. If the sender leaves before the failure appears, check when the app detects it and whether another attempt could still reach Mia.

## Related content

[Feature Prioritization](../../principles/feature-prioritization/README.md) · [Reading Guide Index](README.md#product-design)
