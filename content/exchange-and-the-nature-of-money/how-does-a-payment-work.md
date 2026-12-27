---
description: "When a payment settles, what the seller can spend and who bears the risk if it goes wrong."
---

# How does a payment work?

A **payment** is a transfer that settles all or part of an obligation. A card payment can be approved before the seller can spend the money. Even after the banks settle, a dispute can lead to a separate debit from the seller's account.

| Term | What happens |
| --- | --- |
| Authorisation | The payer consents and the provider approves the instruction where required. |
| Clearing | Participants establish which payments they have accepted and how much they owe each other. |
| Settlement | A transfer of money or another agreed asset discharges the obligation. |
| [Finality](https://www.bis.org/committees/cpmi/glossary?selection=30) | Settlement becomes unconditional and irrevocable under the system's rules. |
| Availability | The recipient can spend the proceeds. |

These events can coincide or come in a different order. The buyer's debt to the seller, the provider's obligation to the seller and the debts between banks have separate terms. A provider can advance the seller money before [the banks settle](../money-creation-banking-and-credit/how-payments-between-banks-are-settled.md).

## Three ways to pay for a £2 loaf

Suppose Alice buys bread from Bob. He needs £2 for flour this afternoon.

![Bob can use the coin at once. In this card example he waits for a payout of £1.98. Two tokens can be transferred before they are redeemed for national currency.](../../assets/images/three-ways-to-pay.svg)

With **cash**, Bob accepts a genuine £2 coin and the sale settles immediately, even during an outage. Bob must check the coin and keep it safe. He can spend it at once if his supplier accepts cash. A refund would be a new payment.

For a **debit card** payment, suppose Alice's bank sets aside £2 when it approves the purchase. Of her £10 balance, £8 remains available. If the approval expires unused, the bank can release the £2. If the sale goes through, [the card scheme](https://www.bankofengland.co.uk/explainers/how-do-card-payments-work) helps Alice's bank (the issuer) and Bob's provider (the acquirer) calculate and settle what they owe.

Suppose Bob pays a 1% fee on the £2 sale. He gets £2 − 2p = £1.98. The fee can cover the acquirer's costs and margin, scheme fees and an **interchange fee** paid to the issuer. A [fee retained by a bank](../money-creation-banking-and-credit/what-happens-when-a-loan-is-repaid.md) can reduce total customer deposits.

Bob pays the provider, but if he raises the price of every loaf to cover card fees, his cash customers bear some of the cost too.

If Bob accepts **tokens** redeemable for £1 each, Alice can send two and pay the [network fee in a separate coin](../monetary-systems-and-monetary-policy/network-coins-tokens-and-programmable-money.md). Bob can spend both tokens if his supplier takes them. Otherwise he needs redemption or a buyer.

Suppose redemption costs 10p per request and a dealer offers 96p per token. If both routes are equally quick and accessible, selling two brings £1.92 against £1.90 from redemption. With three, redemption pays £2.90 and the dealer pays £2.88. Waiting spreads the fixed fee but leaves Bob exposed to [the issuer](what-forms-can-money-take.md), who may be able to freeze tokens or restrict redemption even after a final transfer.

## Who can challenge a payment?

A card purchase is a **pull payment**. The seller requests payment with the buyer's consent. Under [chargeback rules](https://www.financial-ombudsman.org.uk/consumers/complaints-can-help/credit-borrowing-money/goods-services-bought-credit), buyers can challenge a debit or credit card payment through their bank. The seller's provider can [deduct the disputed amount](https://docs.stripe.com/disputes/how-disputes-work) when the dispute opens. This separate debit leaves the original settlement between banks intact. The seller can contest the claim, for example by providing proof of delivery. The rules determine who bears any unrecovered loss.

When Alice instructs her bank to send Bob £2 through [Faster Payments](https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/types-of-faster-payment-transactions/), she initiates a **push payment**. Card chargebacks do not apply. Providers may still [charge fees](https://stripe.com/gb/pricing/local-payment-methods). If someone is tricked into paying, [separate reimbursement rules](../superintelligence-and-money/how-can-people-protect-payments-from-fraud.md#who-should-bear-the-loss) may apply.

## Privacy and access

Cash can change hands privately and cannot be frozen remotely. Banks and card providers can see and sometimes block transactions. A public ledger can let people pay without a bank while exposing a lasting record of transfers between addresses that others may link to individuals.

A backup must work when the first method fails. Two apps depending on the same bank or connection can fail together. People also need a way to pay with the devices, accounts and identification available to them.

Bob needs flour today, so a £1.98 card payout tomorrow is both late and 2p short. He can pay on time with the coin or the two tokens if his supplier accepts them. A buyer ordering from an unfamiliar seller may value the right to challenge a card payment more.
