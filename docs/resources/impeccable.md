# Reviewing and Improving Interfaces with Impeccable

**With Impeccable, you can ask an AI coding assistant to review an interface against a user’s goal, then use a single command to improve one part of it.**

[Impeccable](https://impeccable.style/) is a set of design skills for coding assistants such as Codex and Claude Code. You can ask the assistant to identify the biggest obstacle to a task, then focus on one component to adjust the layout, cut clutter, or rewrite copy.

## Which command fits the problem?

| Your question | [Command](https://impeccable.style/docs/) | What to ask for |
| --- | --- | --- |
| Something feels off. Where do I start? | `critique` | Rank issues by how much they interfere with the task. |
| Important details get lost. What can I cut? | `distill` | Combine repeated content and keep what people need to decide. |
| Can people tell what a button does? | `clarify` | Rewrite the label to match what happens on a tap. |
| Will this page work on a phone? | `audit` | Check for technical issues with responsive layouts and accessibility. |

## Try it in Codex

Follow the [official setup guide](https://impeccable.style/tutorials/getting-started/) and reload your coding assistant. In Codex chat, enter `$impeccable init` and describe your audience and their goals. The assistant saves this context in the project’s `PRODUCT.md` for later commands. In Claude Code, use `/impeccable` in place of `$impeccable`.

Take the fictional Sunset Jazz show from [Redesigning a Ticket Checkout](../aesthetics/checkout-redesign/README.md). Suppose your project already has a checkout page. Start with a review of the delivery options.

> $impeccable critique Review only the delivery options at checkout. A buyer has ¥365 to spend and wants a paper ticket as a souvenir. What on the page tells them whether they can afford it? What do they have to calculate? Leave the code unchanged for now.

If the page shows only the ticket price and postage, buyers have to add them up. Put a total beside each option, then try simplifying the section.

> $impeccable distill Simplify the delivery options. Remove the redundant line “Choose a delivery option” beneath the “Delivery options” heading. Keep both totals, the postage fee, and the amount on the payment button.

## Does the same amount need to appear twice?

Buyers use the totals beside the options to compare prices and the amount on the button to verify the charge. Keep both.

Switch from digital to paper tickets. Both totals should stay visible at ¥360 and ¥370 while the button changes from “Pay ¥360” to “Pay ¥370.” If buyers can no longer tell why paper tickets cost ¥10 more, restore the postage label.

[Reading Guide · Reviewing and Improving Interfaces with Impeccable](reading/impeccable.md) Can buyers still verify the charge after simplifying delivery options?
