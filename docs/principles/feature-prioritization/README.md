# Feature Prioritization

**Keep the features people need to finish a task or recover from a mistake before investing in conveniences.**

## How to apply it

### 1. Remove one candidate feature at a time

Write down who should be able to do what in this release. Omit one feature, try the usual path, then make a plausible mistake. Record the remaining options and their costs.

Suppose you and Mia plan to enter separately. You hold A1 and A2. The theater doesn’t offer separate pickup with ID. Both of you have a connection before leaving home. The first prototype covers one ticket for one friend.

| Feature removed | What’s left | Decision for this version |
| --- | --- | --- |
| Single-ticket transfer | Forwarding the whole order would cost you A1 | Keep single-ticket transfer |
| Withdrawal before acceptance | If you choose the wrong person, wait for them to decline or contact support | Keep withdrawal and check the recipient before sending |
| Frequent contacts | Enter Mia’s number and check the last four digits, 1023 | Start with manual entry and watch for mistakes |
| Batch transfer | Only A2 needs to move | Defer |

Even with withdrawal, the wrong person might accept first. If people still send to the wrong recipient in testing, check how they identify the person before deciding what to change.

## How to check

Now imagine a group leader sending tickets to 20 people. Can they type and check every number before the group meets?

If individual transfers take too long, reconsider batch transfer. Test whether the leader can spot one mismatched seat in the list. Revise the approach if it saves time but prevents a reliable check.

## Related content

- Use [Alternatives](../alternatives/README.md) to check what people can still do without each feature.
- Set the scope in [Product Design](../../practice/product-design/README.md#what-should-the-prototype-support), then use [Recognition over Recall](../recognition-over-recall/README.md) to check how people recognize recipients.

[Reading Guide · Feature Prioritization](../../resources/reading/feature-prioritization.md) If an invitation fails, can you defer automatic retries?
