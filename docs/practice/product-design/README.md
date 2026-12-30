# Product Design

**A feature needs a clear purpose, a decision maker at each step and a way to recover from mistakes.**

Take the fictional Sunset Jazz show from [Unmet Needs](../../principles/unmet-needs/README.md). You bought A1 and A2. Your friend Mia will arrive later. You want to hear the first song and Mia wants to get in on her own. Is a ticket transfer feature worth building?

## Could an existing option work?

Start with [Market Research](../research/README.md). How did the two friends get in last time? If one took a screenshot, use [User Motivation](../../principles/user-motivation/README.md) to check whether she wanted a backup or a ticket to send to a friend. If Mia can collect a ticket with ID but missed the instructions, start with [Content Planning](../planning/README.md). Try getting the pickup instructions to her before she leaves home.

For this prototype, assume the theater offers no separate pickup and rejects screenshots. Both phones have a connection before departure and lose it at the underground entrance. The scanner can check which barcode is currently valid. Try a single-ticket transfer.

## What should the prototype support?

Make five decisions in order. Give the answers to the person drawing the prototype.

| Method | Decision |
| --- | --- |
| [Usage Scenarios](../../principles/usage-scenarios/README.md#2-find-the-last-moment-someone-can-act) | Where is Mia’s last chance to accept and save A2? |
| [Feature Prioritization](../../principles/feature-prioritization/README.md#1-remove-one-candidate-feature-at-a-time) | Which should come first, withdrawal or batch transfer? |
| [Product Rules](../../principles/product-rules/README.md#1-list-each-persons-permissions-after-each-event) | When does the original barcode stop working? |
| [Mental Models](../../principles/mental-models/README.md#1-ask-each-person-separately-before-revealing-the-result) | When you see “Sent,” do you expect Mia to be able to get in? |
| [Product Personality](../../principles/product-personality/README.md#1-turn-an-intended-impression-into-a-trade-off) | What should Mia get to keep private when she declines? |

## Draft transfer flow

> **Your wallet**　Keep A1 in “My tickets.” Select A2, tap “Forward,” enter Mia’s number, check that it ends in 1023 and tap “Send.”<br>
> **A2 · Sent**　Waiting for Mia to accept. You can withdraw until then.　“Withdraw”<br>
> **Mia’s invitation**　Sunset Jazz · Saturday 19:30 · A2　“Accept”　“Decline”<br>
> **Once acceptance is confirmed**　Your A2 barcode stops working. Mia sees A2 and “Save to phone” in her wallet.

Start with one ticket and allow withdrawal. Revisit batch transfer when you have a group to test with. Keep the line after “Sent” so the sender can tell that the invitation went out and the ticket hasn’t moved yet.

## How will you test it?

Recruit two friends who have bought tickets together and arrived separately. Give them two phones and test tickets. Tell them only the arrival plans. Use [Task Observation](../../principles/task-observation/README.md) to record what they do independently.

1. Have both friends prepare for entry. Reopen the wallets offline and scan A1 and A2 separately. If Mia has only a link, ask when she thought she had the ticket.
2. Try fresh tickets. Have one person withdraw and the other accept. [Reverse the order](../../principles/product-rules/README.md#2-reverse-the-order-of-two-competing-actions). Only one person should hold a valid A2 each time. If both can get in with A2, pause the trial and check the admission rules.
3. Let Mia decline. Can she do so directly? Can the sender tell that A2 is available for someone else?

Review the working flow in [Interaction Design](../../principles/interaction-design/README.md) to check controls and feedback. If Mia struggles to save the ticket after accepting it, test the reminder from [Content Creation](../creation/README.md) separately.
