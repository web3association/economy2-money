---
description: "Why a weekly stamp, a fee on each transfer and a daily charge give people different reasons to change when they pay."
---

# Stamped money, holding charges and transaction fees

Alice pays a baker £1,000 a minute before the weekly stamp is due. The baker immediately owes £1 to keep the notes valid at their full value. Had Alice paid two minutes later, she would have had to buy the stamp herself.

A weekly stamp and a charge by time held could each collect £1 a week on £1,000. Under one, a minute can change the whole bill. Under the other, it changes each person's bill by a fraction of a penny.

## What triggers payment?

In [Gesell's proposal for Free Money](https://www.community-exchange.org/docs/Gesell/en/neo/part4/1.htm), the holder bought stamps worth a thousandth of a note's face value each week. Keeping a £100 note fully stamped for 52 weeks would cost £5.20, paid separately. The note would still be worth £100.

The same physical stamp can serve a very different purpose. [Irving Fisher compared dated and undated schemes](https://userpage.fu-berlin.de/~roehrigw/fisher/stamp6.html). In [Hawarden, Iowa](https://www.clevelandfed.org/-/media/project/clevelandfedtenant/clevelandfedsite/publications/economic-commentary/2008/ec-20080401-stamp-scrip-money-people-paid-to-use-pdf.pdf#page=3), customers bought a stamp when spending the local scrip. Keeping it another day could be free. Passing it to someone else cost money.

Suppose the same £1,000 circulates for a week, always as one balance. Pay any fees from separate funds. For comparison, set every charge at 0.1% of the amount to which it applies.

| Rule | No transfers | One transfer | Ten transfers of £1,000 |
| --- | ---: | ---: | ---: |
| Stamp due at the end of the week | £1 | £1 | £1 |
| Charge on the average balance over the week | £1 | £1 | £1 |
| Fee per transfer | £0 | £1 | £10 |

A fee on transfers can make it worthwhile to combine orders, clear debts before paying or move payments outside the system. A charge on the amount held gives each person a reason to pass the balance on. The total cost to this group is the same however quickly it moves, as long as the full £1,000 remains in equally charged accounts.

## Whose week was it?

Measure each person's share of the week by how long they held the money. Alice holds £1,000 for six days, then the baker holds it for one. A **time-weighted average** counts money kept for six days six times as much as the same amount kept for one day. The pair's total for the week is £1,000 × 7 days.

| Holder | Balance averaged over seven days | Weekly charge on the average | Charge on the final balance |
| --- | ---: | ---: | ---: |
| Alice | £1,000 × 6 ÷ 7 | 86p | £0 |
| Baker | £1,000 × 1 ÷ 7 | 14p | £1 |

Moving the payment a day earlier transfers another seventh of the time-based charge to the baker. The weekly stamp still falls entirely on the baker. Moving it from one minute before the deadline to one minute after shifts the full stamp to Alice. At the time-based rate the cost of two minutes is £1 × 2 ÷ 10,080, about 0.02p.

![A week in which Alice holds £1,000 for six days and the baker for one. A stamp costs the baker £1. A charge by time costs Alice 86p and the baker 14p.](../../assets/images/weekly-stamp.svg)

The baker might refuse unstamped money on the last afternoon or ask Alice to add £1. Another bakery might absorb the cost to win the sale. Notice whose alternatives matter. A worker required to accept wages just before the deadline may have little power to choose the date.

## Measuring the balance and collecting the money

A provider could add up each day's closing balances and divide by the number of days. That works for the table if Alice holds the first six closing balances. It can miss someone who receives £1,000 each morning and transfers it to an exempt account before every close. Charging on elapsed time removes that particular deadline. A ledger can add the previous balance multiplied by the elapsed time whenever the balance changes, then add the final interval at settlement.

The collector needs a rule for money in transit. Suppose Alice loses access at noon and the baker receives funds at 4 pm. Assign the four hours to the provider that controls settlement, or specify when the obligation passes. Counting the time against both customers would collect twice. Leaving it uncovered could reward a provider for delaying settlement.

Measurement can be continuous even when bills are monthly. Someone who has already transferred the whole balance may be unable to pay the bill. A provider could reserve the amount as it accrues and show what is spendable, deduct little by little or collect later against an agreed limit. Reserving funds reduces what people can spend now. Billing later exposes the collector to non-payment. Show the cost before authorising a payment, carry fractions of a penny forward and allow corrections when a payment is reversed. Rounding every small balance down at each update could reward splitting it.

For example, after six days Alice owes about 86p. If she has only £1,000 and the provider has reserved the fee, she can transfer £999.14. A baker requiring exactly £1,000 would have to accept less or Alice would have to find the difference. The table assumes she pays from other funds.

A rule that forgives all past charges whenever a unit moves has another weakness. Two accounts can pass the same money back and forth. A time charge that accrues up to the instant of transfer and starts again from that instant gives no such saving when both pay the same rate.

## What does an annual rate mean?

On a £1,000 balance kept constant for a year, a simple 5% assessment costs £50. At £1,000 × 0.05 ÷ 365 it accrues at about 13.7p a day. Collecting it from a separate account leaves the measured balance unchanged.

Now deduct 0.05 ÷ 365 of the **remaining** balance each day. With no top-ups, each day's deduction is slightly smaller. After 365 deductions £1,000 × (1 − 0.05 ÷ 365)³⁶⁵ remains, about £951.23. To leave exactly £950 before rounding, each day's retained fraction must multiply by itself 365 times to give 0.95. Subtract that daily fraction, the 365th root of 0.95, from one. The daily deduction is about 0.01405%.

State whether the annual figure is the sum of the quoted daily rates or the effective loss over a year. State how leap days, rounding, payment failures and rate changes work. A predictable rule lets a household calculate how much to set aside for rent.

## When is negative interest the same thing?

A deposit paying minus 5% over a year and a deposit subject to a single 5% deduction both leave £950 from £1,000 under the same terms. Where the money goes is a further choice. A bank might retain the fee. A public charge might [fund a service or return to households](what-should-happen-to-the-proceeds.md).

A policy rate of minus 5% on a bank's reserves applies to the bank's balance at the central bank. How much reaches a depositor depends on the amount covered, competing products, alternative funding and the terms of the account. A household earning 3% on a deposit subject to a separate 5% charge on the same opening balance loses 2% before other fees. A household whose bank absorbs the charge could see its published rate unchanged.

An expiry date has a different effect again. A £100 voucher that expires tonight can be worth its full £100 against a purchase today and nothing tomorrow. It puts particular pressure on anyone ill or unable to travel today. A renewal fee, a partial deduction and outright expiry require separate comparisons of access and acceptance.

## Which rule fits the purpose?

For a charge intended to change the cost of waiting, a small predictable assessment by elapsed time gives the clearest relationship between a decision and its cost. Require providers to explain the calculation, protect essential balances and settle final bills on exit. A simple daily measure may be sufficient when overnight movements are rare and the extra precision would cost more than it saves.

Where physical cash or offline payments remain available, collecting demurrage without physical stamps requires a separate mechanism: a published conversion schedule discounting paper notes gradually against electronic accounts, dated note series that exchange at a stated schedule or offline hardware wallets that track elapsed time (each with trade-offs for change-giving, accessibility and clock tampering). See [which routes remain outside the system](which-balances-are-charged-and-who-pays.md#which-routes-remain-outside-the-system) for the privacy and enforcement boundaries.

For a service whose cost or congestion rises with transactions, a fee per transfer can reflect that cost. A £1 fee takes 10% of a £10 purchase and 0.1% of a £1,000 purchase. A percentage fee avoids that disparity but charges more for a large payment that may require exactly the same work. Compare both with a subscription or payment from a shared budget where access to small payments matters.

[The history of demurrage](../evidence-and-open-questions/the-history-of-demurrage.md) follows these rules from paper notes to digital accounts. [The regional comparisons](../evidence-and-open-questions/what-have-experiments-with-demurrage-achieved.md) explain why a high turnover figure can survive a fall in sales.

The next choice is [what counts as a balance and who ultimately bears the cost](which-balances-are-charged-and-who-pays.md).
