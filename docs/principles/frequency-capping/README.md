# Frequency Capping

**Set a limit and a stopping rule for each task so separate channels don’t overwhelm the same reader.**

## How to apply it

### 1. Count reminders across channels

Put every reminder for one person and one task on a timeline. Distinguish an available control from an interruption. List the events that cancel the next send.

Suppose a different show offers optional ticket reminders. For this example, allow one outbound reminder per person per show. Stop after a successful save or an explicit dismissal.

| Time | Event | Response |
| --- | --- | --- |
| 9 am | A push alert goes out | Record one reminder for this show. |
| 10 am | An email is due | Check the same person’s history and skip the email. |
| 11 am | The buyer opens the wallet | Keep the save control available. Remove the reminder once saved. |

## How to check

Replay the timeline. After the push alert, the email should be skipped and manual saving should still work. Save early on another test account. Both channels should stay silent.

## Related content

Does switching off push alerts also turn off email? Spell out the scope in settings. Use the stopping rules in [Distribution and Operations](../../practice/operations/README.md) to check refunds, transfers, and sign-ins on other devices.

[Reading Guide · Frequency Capping](../../resources/reading/frequency-capping.md) Should the email still follow the push notification?
