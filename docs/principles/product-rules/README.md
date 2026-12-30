# Product Rules

**When several people act on the same item, product rules define who can do what, when an action takes effect and what others can still do.**

## How to apply it

### 1. List each person’s permissions after each event

Write down what must stay true throughout the task. List the events that change permissions and check each person’s options after each event.

Suppose you want to forward A2 for Sunset Jazz to Mia and keep A1. Both tickets are unused. The scanner can check which barcode is currently valid. The rule is that **A2 admits one person once, and transferring it leaves A1 unchanged**.

| Event | Your options | Mia’s options |
| --- | --- | --- |
| A2 shows “Sent” | Keep A2 for now or withdraw the invitation | Open the link and accept or decline |
| You withdraw or Mia declines | Keep A2 and send a fresh invitation | The old link no longer works |
| The system confirms acceptance | You can no longer withdraw or use the old barcode | Mia holds A2 and can show the new barcode |
| The holder uses A2 to enter | No further transfer or entry with A2 | No further acceptance or entry with A2 |

Keeping the ticket with you until acceptance lets you withdraw and resend if Mia never responds. The trade-off is an extra step for Mia after she receives the link.

### 2. Reverse the order of two competing actions

Find two actions that can’t both succeed. Try each order. Decide which event determines the order and how the person whose action failed will find out.

You tap “Withdraw” just as Mia taps “Accept.” Suppose the system honors whichever action it confirms first. If withdrawal wins, Mia should see that the invitation was withdrawn. If acceptance wins, you should see that Mia accepted. If either phone loses its connection, check the result after reconnecting before offering a retry.

## How to check

Send an invitation using a test ticket. Scan the original A2 before Mia accepts. When she taps “Accept,” the system should say the ticket has been used and issue no new valid barcode. Repeat with Mia accepting first. The original barcode should now fail at the gate. Check that A1 still works in both trials.

If both barcodes work, check how quickly the scanner learns of the transfer. Suspend this transfer option if the scanner can’t verify the current holder in time.

## Related content

- Use [Mental Models](../mental-models/README.md) to check whether both people know when the old barcode stops working.
- Return to [Product Design](../../practice/product-design/README.md#how-will-you-test-it) to test withdrawal and acceptance in both orders.

[Reading Guide · Product Rules](../../resources/reading/product-rules.md) Which status tells the sender it’s too late to cancel?
