---
description: "How banks settle individual payments or offset them, and why the order of payments can change how much funding they need."
---

# How payments between banks are settled

Alice buys a £2 loaf from Bob. They use different banks. Bob's phone shows the £2 immediately. The banks may still have payments to settle with one another.

Suppose the same two banks handle fifty such purchases in one direction and forty in the other. Customers have paid £180 altogether. Under one arrangement the banks can settle everything by moving £20. Under another, a bank with £20 might have to delay the very first group of payments.

## What the banks owe

Assume every customer has enough money, all instructions are valid and there are no fees. Treat the fifty payments from customers of Bank A to customers of Bank B as one group of £100 and the forty in the other direction as a group of £80. Each bank has £100 of reserves to start with.

A customer deposit is a bank's obligation. When A debits a customer's balance by £2, it owes that customer £2 less. B is about to owe its customer £2 more. B needs something in exchange. Here the banks settle using [balances at the central bank](cash-reserves-and-central-bank-money.md).

## Settle as payments arrive

In **real-time gross settlement**, each payment settles separately for its full amount as it is processed. Assume A's fifty instructions arrive first. No incoming payment, borrowing or other transaction intervenes.

| After settlement | A's reserves | B's reserves | Change in A's customer deposits | Change in B's customer deposits |
| --- | ---: | ---: | ---: | ---: |
| Opening | £100 | £100 | £0 | £0 |
| Fifty payments from A to B | £0 | £200 | −£100 | +£100 |
| Forty payments from B to A | £80 | £120 | −£20 | +£20 |

A used all £100 before receiving £80 back. The system moved £180 of reserves over the day and finished with the same £200 of reserves it started with.

What if A starts with only £20 and B with £180? The first ten £2 payments use all A's reserves. Even with £80 expected later, the eleventh must wait unless A obtains more funds. To prevent payment gridlock, central banks routinely supply **collateralised intraday liquidity** (such as intraday repos or daylight overdrafts repaid before the system closes), alongside short interbank loans. The lender still wants reliable collateral or assurance that incoming payments will arrive.

## Can timing alone save £80?

Keep the £20 and £180 starting balances. Suppose both sets of instructions are available when processing begins. Settle forty pairs of payments. In each pair, A sends £2 to B, then B sends £2 to A. A's balance falls from £20 to £18 and returns to £20. After the fortieth pair, A can use its £20 to settle the final ten payments.

Every payment still settled individually. A needed £20 of opening funds in this sequence, compared with £100 when all its payments went first. After any step, subtract cumulative receipts from cumulative payments. The largest positive difference is the funding A must find over that sequence, assuming no other funds arrive.

Reordering can make someone wait. If a settlement rule requires the fiftieth payment before a supplier releases goods, treating all orders as equally flexible obscures the cost. If both banks hold back outgoing payments while hoping for incoming funds, neither may start.

![For ninety payments of £2 each, peak net outflow from A is £100 if it sends all fifty first and £20 if payments alternate. Both end with £20 sent net.](../../assets/images/settlement-order.svg)

## Settle the difference

Under **deferred net settlement**, participants agree which payments count and settle their combined positions at a later point. In this example A owes £100 and is owed £80. Under an enforceable agreement that offsets those obligations, A can pay B £20 once. The customers still bought ninety loaves for £180.

| Method, starting again with A holding £100 | Total value transferred in reserves | Largest amount A needs from its starting funds |
| --- | ---: | ---: |
| A pays everything first | £180 | £100 |
| Opposite payments alternate, then A pays the remainder | £180 | £20 |
| One net settlement | £20 | £20 |

Netting cut the value of reserve transfers by £160 compared with alternating payments. It saved no further opening funds in this example. The same distinction matters when [three firms settle £2,200 of invoices with £400](../alternative-systems-of-exchange/clearing-obligations-between-participants.md).

The saving depends on which claims can be offset and what happens if a participant fails. Suppose B has credited customers and A cannot provide the final £20. Who stands behind those credits? A system could require funds to be set aside in advance, cap the amount a bank can owe, arrange a guarantee or delay availability. A limit of £100 backed by £100 of reserved funds could tie up more than the £20 actually due.

The [Bank of England describes both arrangements in sterling](https://www.bankofengland.co.uk/payments/payment-settlement). CHAPS settles individual payments in central bank money. Faster Payments can give customers near-immediate access while the participants settle net obligations at scheduled times. Prefunding protects settlement by reserving funds against a participant's permitted exposure.

## What if a bank has no direct connection?

A smaller provider might hold an account with A and use A to settle with B. Suppose a customer of that provider sends Bob £2. The provider debits the customer, A debits the provider's account, A transfers reserves to B and B credits Bob.

The provider has exchanged £2 less owed to a customer for £2 less held with A. Bank A has £2 less in reserves and owes the provider £2 less. Only A and B needed to transfer central bank balances.

Using an intermediary can spare a small provider the cost of running a direct connection. It also leaves the provider dependent on A's fees, operating hours, credit limits and continuity. Two apparently independent services relying on A may both be unavailable when A fails.

Across national borders—where banks share no common central bank—this tiered model operates through **correspondent banking**. A domestic bank holds an account (**nostro/vostro** account) with a correspondent bank in the foreign currency's jurisdiction. Payment messaging networks such as **SWIFT** transmit payment instructions, not money; actual settlement happens only as balances move down a chain of correspondent accounts. A long chain ties up funds at each step, adds fees and takes time. A small country can lose access altogether if its main correspondent closes the account.

## What if the currencies differ?

A British bakery buys parts priced at €120. A dealer agrees to deliver €120 in exchange for £100. Assume the rate is fixed for the day and ignore fees. The bakery pays pounds through its bank. The dealer must arrange the transfer of euros through a separate account.

Suppose the sterling payment becomes final at noon and the dealer fails at 12.05, before the euros arrive. The bakery has given up £100 and may still owe the supplier €120. Even if the exchange rate has barely moved, the whole amount sent is at risk. A claim in the dealer's insolvency may eventually recover part of it.

In June 1974 Bankhaus Herstatt was closed after counterparties had delivered Deutsche marks and before they received dollars in New York. The [Bank for International Settlements describes the resulting disruption](https://www.bis.org/publ/qtrpdf/r_qt1912x.htm). Each domestic payment system could operate correctly while the two sides of the exchange failed to complete together.

**Payment versus payment** (operated globally for major currencies by **CLS**, Continuous Linked Settlement) makes final settlement of either currency conditional on final settlement of the other. If one side cannot deliver, neither principal changes hands under that arrangement. Much trading happens without it. A [survey by the Bank for International Settlements](https://www.bis.org/publ/qtrpdf/r_qt2606c.htm) found that about 36% of daily foreign exchange settlement used payment versus payment in 2025, and [currencies of emerging economies are less often covered](https://www.bis.org/publ/qtrpdf/r_qt2212i.htm). The bakery may still miss delivery, have funds tied up or pay more to find a replacement dealer. The arrangement also needs support for both currencies and participants able to fund both sides in time.

## Where is immediate settlement worth its cost?

If losing a principal payment would jeopardise a business, favour a method that removes the gap between linked transfers. For frequent small payments in opposite directions, compare netting and reordering against the same target for customer access. Include funds tied up for protection as well as funds actually transferred.

For the person buying bread, [an approval, a usable credit and a final settlement](../exchange-and-the-nature-of-money/how-does-a-payment-work.md) can all feel like one event. Looking at the banks separately reveals who supplies the funds or bears the risk that makes that possible.
