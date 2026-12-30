# Funnel Analysis

**Counting the same people through each required step shows where to investigate a drop in completion.**

## How to apply it

### 1. Count required steps and separate optional branches

Walk through the shortest successful path. Treat any step you can skip as a branch. Check each person’s records in time order and count them at a step only if they completed the preceding steps in sequence.

Suppose 100 people at another show meet the [ticket trial’s eligibility rules](../../practice/analytics/README.md). These simulated counts cover the 24 hours after each person’s first wallet visit. Count each person once per step. Group people by whether they opened the guide before their first save attempt. For those who never tried, use the full window.

| Path | Eligible | Tapped save | Saved |
| --- | ---: | ---: | ---: |
| Opened guide | 40 | 30 | 24 |
| Skipped guide | 60 | 40 | 36 |

Making the guide mandatory in the analysis would hide 36 people who saved directly. Across both paths, 70 of 100 tapped save and 60 succeeded. Overall [conversion](../conversion-rates/README.md) was 60%.

## How to check

Add the successful saves from both paths. The sum of 24 and 36 should match the 60 distinct people who saved a ticket.

Thirty people never started and ten started without finishing. First, watch whether people in the larger group can find the button. People chose whether to read the guide, so the table alone can’t tell you what effect it had.

## Related content

Use [Task Observation](../task-observation/README.md) to investigate where people stop. To estimate the guide’s effect, set up [Control Groups](../control-groups/README.md).

[Reading Guide · Funnel Analysis](../../resources/reading/funnel-analysis.md) How should the funnel handle people who skip the guide?
