---
description: "How the timing and basis of collection determine who pays."
---

# Stamped money, holding charges and transaction fees

A **holding charge** depends on the balance and how long someone holds it. A **transaction fee** depends on a transfer. A **stamp** can collect either kind of charge, depending on when a new stamp is required.

## Costs to users and holders

Suppose a network replaces a flat fee per transfer with a holding charge that raises the same amount. Someone who pays often but keeps little money on hand may pay less. A bakery that keeps a week's wages ready for payday may pay more. If a dealer holds money for customers, it can pass the charge on through its exchange rates.

Fewer transfers mean less fee income. With a fixed supply and the same rate on every coin, the network collects as many coins in a quiet week as in a busy one. [What the network can buy](what-should-happen-to-the-proceeds.md#network-priorities) still depends on their price.

## The collection date

In [Gesell's proposal for Free Money](https://www.community-exchange.org/docs/Gesell/en/neo/part4/1.htm), the holder bought stamps worth a thousandth of a note's face value each week. Keeping a £100 note fully stamped for 52 weeks would cost £5.20, paid separately. The note would still be worth £100.

Suppose a £1 stamp is due each week on a £1,000 note. Alice holds it for six days and pays the baker just before the deadline. The baker owes the entire pound. A charge proportional to time would cost Alice six sevenths of a pound and the baker one seventh.

![A week in which Alice holds £1,000 for six days and the baker for one. A stamp costs the baker £1. A charge by time costs Alice 86p and the baker 14p.](../../assets/images/weekly-stamp.svg)

A weekly deadline can encourage last-minute spending and refusal of notes near expiry. A stamp required on every transfer makes frequent use more expensive. Compare the [historical schemes](../evidence-and-open-questions/the-history-of-demurrage.md) by the trigger for payment.

## Measuring time

A provider could use the average of each day's closing balance. That gives the same split if Alice holds the money at the end of the first six days. It misses anyone who receives £1,000 each morning and moves it to an exempt account before every close. A ledger can instead multiply each balance by the time it lasted and add up the results when the charge falls due.

The collector needs a rule for money in transit. Suppose Alice loses access at noon and the baker receives funds at 4 pm. Assign the four hours to the provider that controls settlement, or specify when the obligation passes. Counting the time against both customers would collect twice. Leaving it uncovered could reward a provider for delaying settlement.

Keep a record of what has accrued if the owner spends everything before collection. A rule that waives the bill on closing an account rewards repeated closure. Give holders a way to check the amount and challenge errors without exposing the details of every purchase to the collector.

## Annual rates

A simple charge of 5% on an unchanged £1,000 costs £50 over a year. Deducting 0.05 ÷ 365 of the remaining balance daily leaves about £951.23 after 365 days. To leave exactly £950, the daily proportion must be `1 − 0.95^(1/365)`.

State the effective annual cost and specify when amounts are rounded. If a deposit pays negative interest on the same balance for the same period, the arithmetic can match. A negative rate on central bank reserves reaches households only through changes in the terms banks offer. An expiry date can remove an entire balance at once.

Choose the basis that fits the purpose. A fee can cover the work of a transfer. A continuous charge changes the cost of waiting even when nothing moves. [Coverage](which-balances-are-charged-and-who-pays.md) determines whether changing the form of the balance avoids it.
