---
description: "How payment order, netting and settlement rules affect the funds banks need and the risks they bear."
---

# How payments between banks are settled

When customers of different banks pay each other, one bank owes its customer less and the other owes its customer more. The banks can settle what they owe each other by transferring [reserves at the central bank](cash-reserves-and-central-bank-money.md). The recipient may be able to [spend the money](../exchange-and-the-nature-of-money/how-does-a-payment-work.md) before the banks settle.

## Gross and net settlement

**Real-time gross settlement** completes each payment individually for its full amount as it is processed. **Deferred net settlement** offsets agreed obligations and transfers the difference later.

Suppose customers make fifty £2 payments from Bank A to Bank B and forty in reverse. All are valid and there are no fees. A sends £100 and receives £80. How much does it need before payments start if it cannot borrow?

| Method | Reserves transferred in total | Opening funds A needs |
| --- | ---: | ---: |
| A settles all its payments first | £180 | £100 |
| Banks alternate for forty pairs, then A sends the rest | £180 | £20 |
| Banks settle the net amount once | £20 | £20 |

After each payment, subtract A's receipts so far from its payments so far. The largest positive difference is the amount A must have available at the start. If A starts with £20 and all its payments come first, the eleventh must wait. If the banks alternate, each pair restores A's £20 until the last ten payments use it up.

![For ninety payments of £2 each, peak net outflow from A is £100 if it sends all fifty first and £20 if payments alternate. Both end with £20 sent net.](../../assets/images/settlement-order.svg)

Reordering saves A £80 of opening funds. [Netting](../alternative-systems-of-exchange/clearing-obligations-between-participants.md) then cuts the value transferred by £160 without saving further opening funds. None of these transfers changes total reserves.

## Funding payments before settlement

The banks can alternate only if they have instructions from both sides in time. Delaying payment can hold up a delivery. If each bank waits for the other, both can stall. An interbank loan or secured central bank credit repayable that day can keep payments moving.

If B credits customers before A settles, someone must cover a failure by A. A system can limit what banks owe, require guarantees, delay access or **prefund** settlement by setting money aside. Covering a £100 limit can tie up £100 even when only £20 falls due.

In the UK, [CHAPS settles payments individually](https://www.bankofengland.co.uk/payments/payment-settlement). Faster Payments lets customers receive money almost immediately while participants settle net amounts at scheduled times. Compare methods at the same promised speed for customers, including the cost of protection.

## Indirect and cross-border payments

A smaller provider can pay through Bank A. The provider debits its customer. A debits the provider's account and sends reserves to B, which credits the recipient. This saves the cost of a direct connection. It also makes the provider depend on A's fees, hours, credit limits and reliability.

In **correspondent banking**, a bank uses an account at another bank, often to pay in a foreign currency. The same account is *nostro* to its owner and *vostro* to the bank that provides it. SWIFT carries instructions. Balances change on the banks' books. Each intermediary can add delays, fees and funding needs. Losing the only correspondent can cut off access.

## Exchanging currencies

If a dealer fails after receiving pounds but before delivering euros, the payer risks the whole amount sent even at an unchanged exchange rate. **Payment versus payment** makes final settlement of each currency conditional on the other. If one side fails, neither payment goes through. Funds may still be tied up and replacing the trade may cost more.

Use that protection where losing the principal would threaten the business. Services such as Continuous Linked Settlement (CLS) require eligible currencies and timely funding on both sides. The [Bank for International Settlements](https://www.bis.org/publ/qtrpdf/r_qt2606c.htm) found that payment versus payment covered 36% of foreign exchange settlement value in April 2025. [Coverage varies across markets](https://www.bis.org/publ/qtrpdf/r_qt2212i.htm).
