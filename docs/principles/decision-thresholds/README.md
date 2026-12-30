# Decision Thresholds

**Agree on the smallest worthwhile improvement before seeing the results so that a small gain alone won’t trigger a rollout.**

## How to apply it

### 1. Calculate the improvement needed to break even

Express the extra cost and the savings in the same unit. Calculate how many additional people you would need to help to break even. List any problems that would put the plan on hold.

Suppose a theater wants to assign someone to help guests save tickets before a show. This separate simulation counts staff time only.

- The extra shift takes 30 minutes per show.
- Each request for help avoided at the door saves an average of 3 minutes.
- 30 ÷ 3 = 10. Preventing 10 requests per show breaks even. Preventing fewer costs staff time.

You need a [comparable baseline](../control-groups/README.md) to estimate how many requests the shift prevents. If the data can’t yet distinguish an average reduction of 6 requests from 14, keep the trial small and gather more evidence. This calculation also leaves out time guests might save in line.

## How to check

Test values on either side of the threshold. Six fewer requests save 18 minutes per show. Fourteen save 42 minutes. The two results should lead to different decisions about spending 30 minutes.

## Related content

In [Reviewing a Ticket Reminder](../../cases/ticket-saving/README.md), a reproducible failure to open a ticket offline after seeing “Saved” calls for a fix even if the save rate rises. The threshold of 10 requests applies only to the staffing decision above.

[Reading Guide · Decision Thresholds](../../resources/reading/decision-thresholds.md) How many fewer requests would justify extra staff?
