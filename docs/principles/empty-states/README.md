# Empty States

**An empty state explains why a list is empty so people know what they can do next.**

## How to apply it

First check that the list loaded successfully. Then see whether it has any items or a filter has hidden them all.

### 1. Give first-time users a starting point

Explain what will appear here and give people a way to get their first item.

You open your ticket wallet for the first time and see “No tickets yet.” Add “Your tickets will appear here after you buy them” and a “Browse shows” button so you can start looking for a show right from the wallet.

![Both wallets are empty. The left shows only a dashed ticket outline. On the right, a yellow button with a musical note takes you to the shows.](./assets/wallet.svg)

### 2. Offer a way to clear the filter

Keep the active [filter](../filtering/README.md) visible. Say which tickets you couldn’t find and let people clear the filter right there.

You bought two tickets for Saturday but selected Friday by mistake. “No tickets yet” might send you back to check your order. Try “0 of 2 tickets for Friday.” Tap the × next to Friday to bring both Saturday tickets back.

![Both wallets have Friday selected. The left shows zero tickets. The right shows that zero of two tickets match and adds an × next to Friday to clear the filter.](./assets/filter.svg)

## How to check

Try a new account and one with two Saturday tickets. The first should lead to shows to browse. In the second, filter for Friday and check that clearing the filter brings back both tickets.

If the wallet fails to load, the ticket count is still unknown. [Explain what went wrong](../error-messages/README.md) and offer a retry. Save “No tickets yet” for a wallet you know is empty.

## Related content

![Knowledge map linking Empty States to Specificity and The Next Step.](./assets/related-principles.svg)

- **[Specificity](../specificity/README.md)** · “0 of 2 tickets for Friday” tells you that your tickets are still there, just for a different day.
- **[The Next Step](../next-step/README.md)** · Can a first-time visitor browse shows and someone who picked the wrong day clear the filter?

[Reading Guide · Empty States](../../resources/reading/empty-states.md) What helps first-time buyers versus people whose filters match nothing?
