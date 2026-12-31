# Content Planning

**A useful content brief names the reader, the moment they need help, and the result that will show whether the content helped.**

Suppose [Market Research](../research/README.md) found that some people assumed their Sunset Jazz ticket was saved as soon as it appeared in the wallet. At the underground theater, guests need to [show the barcode even without a signal](../../principles/user-tasks/README.md). By the time they discover the barcode won’t load, it may be too late to download it.

## Content brief

| Decision | Choice for this guide |
| --- | --- |
| Topic | How do I save my ticket before heading to the underground theater? |
| Audience | People who first open the wallet at least 24 hours before the show and already have a digital ticket for it. Include only those who haven’t saved it offline. Assume one ticket per person for this show. |
| Reader’s question | My ticket is already in the wallet. Why save it again? |
| [Alternatives](../../principles/alternatives/README.md) | Load the barcode online at the door. Some guests already have a downloaded email attachment the venue accepts. |
| [User Value](../../principles/user-value/README.md) | Saving in advance can spare someone a trip upstairs for a signal. For guests with a usable attachment, it may just add a step. |
| Channel and format | Place a short reminder beside the ticket. Let people expand the instructions to check the result. Leave email out of this test. |
| [Value proposition](../../principles/value-proposition/README.md) | The underground theater has poor reception. Save in advance to show the barcode without a signal. |
| Action | Guests without an offline ticket tap “Save to phone” and wait for “Saved.” Those with a usable attachment can skip this step. |
| Before publishing | [Check the offline promise](../../principles/benefits/README.md#how-to-check) with a test ticket. Hold the guide if only the seat number loads. |

## Why test a short reminder first?

Suppose guests can save the ticket and open the barcode offline after a single prompt. The feature already works for them. A short reminder lets us check whether a few words clear up the misunderstanding. The wallet can’t tell who has an attachment, so keep the existing controls available and let people skip the reminder. Include attachment users in the test. Do they think they must save a second copy?

If a guest wants to send a ticket to a friend arriving later but both barcodes are on one phone, use [Product Design](../product-design/README.md) to explore separate entry.

For [Content Creation](../creation/README.md), include views of the ticket before and after saving. Ask the writer to give both groups [the same entry task](../creation/README.md#how-do-you-test-the-draft). Both must be able to show the barcode offline. Guests with a usable attachment should also know they can skip the save.

## Why start with the wallet?

A confirmation email can reach people earlier, but they still have to [return to the app and find the ticket](../../principles/user-costs/README.md). Use [Audience Segmentation](../../principles/audience-segmentation/README.md) to choose the channel. This test is for people who already see their ticket and may think it’s ready. For people who never open the wallet before leaving, try an earlier reminder in a separate test.

Ask [Distribution and Operations](../operations/README.md) to keep the existing wallet for one group. Both groups can tap “Save to phone.” Only one sees the guide.

## How will you decide whether to keep the guide?

Use [Meaningful Outcomes](../../principles/meaningful-outcomes/README.md) to choose the primary measure, then write a [testable hypothesis](../../principles/testable-hypotheses/README.md). We expect a higher [24-hour save rate](../analytics/README.md#how-do-we-calculate-the-24-hour-save-rate) in the reminder group than in the original wallet group. If only taps increase, check for failed downloads.

During [Analysis and Iteration](../analytics/README.md), check for delays at the door too. If people see “Saved” but can’t open the barcode at the door, investigate before expanding the test, even if the save rate rises.

[Reading Guide · Content Planning](../../resources/reading/planning.md) What must the ticket guide achieve before publication?
