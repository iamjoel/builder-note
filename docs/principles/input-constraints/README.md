# Input Constraints

**Input constraints help people choose valid values the first time, saving them a round of corrections after submission.**

## How to apply it

### 1. Disable the increment button at the limit

Identify the values that are impossible under the current conditions. Show the valid range beside the control and keep adjustments within it.

Only three tickets remain for Saturday. You select three, but the plus button is still active. Another click lets you choose four. You only find out at checkout that you can’t buy that many.

Show the limit beside the quantity. At three tickets, display “3 / 3” and disable the plus button. Keep the minus button active. When the quantity drops to two, enable the plus button again.

![Three tickets remain on both sides. On the left, the plus button is active at three. On the right, the counter reads 3 / 3 and only the minus button remains active.](./assets/quantity.svg)

## How to check

Increase the quantity from two to three and try for four. It should stop at three. After you reduce it to two, the increment button should work again.

Availability can change. Check it again at checkout. If only two tickets remain, keep the selected show and [explain the new limit](../error-messages/README.md) beside the quantity.

## Related content

![Knowledge map linking Input Constraints to Error Prevention.](./assets/related-principles.svg)

- **[Error Prevention](../error-prevention/README.md)** · Enforcing the limit early keeps people from ordering more tickets than are available.

[Reading Guide · Input Constraints](../../resources/reading/input-constraints.md) What happens if you enter four when only three tickets remain?
