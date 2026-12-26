---
description: "Follow a £2 payment in cash, by card and with a token, from the buyer's instruction to what the seller can spend."
---

# How does a payment work?

Approval, receipt of the money and the point at which nobody can take it back can come at three different times. Cash combines them. Cards and tokens often separate them, and somebody carries the risk in between.

Alice buys a loaf from Bob for £2. A message on his till says "Approved".

He can reasonably hand over the bread even if he cannot spend the £2 yet and the payment could still be reversed. He may trust a promise that he will be paid later. How much that trust costs him depends on the route Alice uses to pay.

## What has to happen?

Consider four steps. Some can happen together and some systems can dispense with a step altogether.

| Step | Question it answers |
| --- | --- |
| Authorisation | Has the payer consented and has the provider approved the instruction under the applicable rules? |
| Clearing | Which payments have the participants accepted and how much do they owe one another? |
| Settlement | What transfer of money or other agreed asset discharges those obligations? |
| Availability | When can the recipient use the proceeds for another payment? |

**Finality** concerns the point at which settlement becomes unconditional and irrevocable under the rules of the system. Identify the particular obligation. Alice's debt for the loaf, the card provider's obligation to Bob and one bank's obligation to another can all have different terms.

## Alice hands over a £2 coin

Alice starts with one genuine £2 coin. Bob starts with none. They agree to exchange the coin for the loaf. Bob accepts the coin and hands over the bread. Alice has no coin left and Bob has £2 immediately available.

No bank has to approve or reconcile that handover. Bob can hand the coin to a flour supplier even during a network outage. He still needs a way to check that the coin is genuine, keep it safe and get it to the supplier. If the supplier accepts only transfers, Bob may need to deposit it first.

Alice cannot take the coin back by cancelling an instruction on her phone. If the loaf proves unsafe, Bob might still have to refund her. Returning the coin or paying her another £2 would be a new transfer.

## Alice uses a debit card

Suppose Alice starts with a £10 bank deposit and Bob's account is empty. In this simplified example Alice's bank approves a £2 purchase and sets aside £2. She now has £8 available. Her statement may show the purchase as pending. Bob has an approved sale but no new balance he can spend yet.

![Bob can use the coin at once. In this card example he waits for a payout of £1.98. Two tokens can be transferred before they are redeemed for national currency.](../../assets/images/three-ways-to-pay.svg)

The card system passes on the information needed to calculate what the providers owe. A typical four-party card network connects Alice's bank (the issuer), the card scheme, Bob's payment processor (the acquirer) and Bob. The fees are split between the **interchange fee** paid to Alice's bank, scheme fees and the acquirer's margin. Suppose the purchase goes through, the providers settle and Bob's provider credits him after deducting a fee of 1% of the sale. Ignore every other payment and cost.

| Recipient of the original £10 of purchasing power | Amount |
| --- | ---: |
| Alice retains | £8.00 |
| Bob receives | £2 × 0.99 = £1.98 |
| The provider receives as its fee | £2 × 0.01 = £0.02 |

Alice has paid the full price. Bob has accepted a separate cost to collect it. If the provider is a bank and retains the fee as income, the 2p need not remain a customer deposit. [What happens to a bank fee](../money-creation-banking-and-credit/what-happens-when-a-loan-is-repaid.md) depends on the recipient and what it does next.

The [Bank of England's account of card payments](https://www.bankofengland.co.uk/explainers/how-do-card-payments-work) illustrates the gap between what a customer sees and what moves between banks. Bob's provider could make funds available before interbank settlement, advancing them on the strength of the payment instruction. Alternatively Bob might have to wait for a scheduled payout.

Suppose instead that Alice agrees to pay a separate 2p service fee on the £2, where that arrangement is allowed. Her balance falls to £7.98 and Bob receives £2. If all sellers raise prices to recover the cost of accepting cards, cash customers might bear part of it too. The account charged initially tells us who pays the provider. It takes a comparison of prices and alternatives to establish who ultimately bears the cost.

## What if the payment is challenged?

Suppose the approval expires without a completed purchase. The bank can release the amount set aside for Alice. No completed interbank payment needs to be undone.

Now suppose the sale was completed and Alice later disputes it. Card payments are **pull** instructions backed by formal **chargeback** rules: under a valid claim, her provider may reimburse her and seek recovery from Bob's provider through a new payment or deduction from a later payout, leaving the original [interbank settlement](../money-creation-banking-and-credit/how-payments-between-banks-are-settled.md) final.

Direct bank transfers between accounts work differently. They include UK Faster Payments and Bacs, euro SEPA transfers and US ACH, and they are the main route for wages, rent and supplier invoices. They skip card schemes and merchant percentage fees, crediting Bob directly once banks settle, and they are **push** payments initiated by the payer. Because push payments lack card chargebacks, reversing an authorised transfer made to a fraudster is far harder and relies on separate reimbursement rules. See [how to protect payments from fraud](../superintelligence-and-money/how-can-people-protect-payments-from-fraud.md).

Agreeing to give buyers a remedy can encourage them to buy from unfamiliar sellers. It also creates a risk that Bob has delivered the bread and loses the proceeds. The evidence required, who decides a dispute and which provider absorbs an unrecovered refund all affect the value of that protection.

## Alice sends two tokens

Assume Bob accepts a token whose issuer offers £1 on redemption. Alice has ten tokens (plus network coins for fees) and sends two tokens to Bob, paying a 0.01-coin network fee. After the network has accepted the transfer as final under its rules, Alice holds eight tokens and Bob holds two tokens.

If Bob started with one network coin for future fees and zero tokens, he now has one coin and two tokens. A later transfer costing 0.01 coin would leave him with 0.99 coins before any other changes. The coin pays for use of the network. The token carries the value the customers agreed to transfer.

Bob's wholesaler might take the two tokens directly. If it wants national currency instead, what can Bob obtain?

| How Bob obtains national currency | Proceeds from the two tokens before network costs |
| --- | ---: |
| Immediate redemption at £1 with no fee | £2.00 |
| Redemption with a fixed 10p fee for this request | £1.90 |
| Sale to a dealer at 96p each | £1.92 |

At this size Bob would get 2p more from the dealer than by paying the redemption fee. Each extra token costs another 4p to sell at a discount. At three tokens the dealer pays £2.88 and redemption brings £2.90, reversing the choice if both are equally quick and accessible. If he collects 100 tokens first, one redemption nets £99.90 and the same dealer price gives £96. Waiting saves on fees while exposing him longer to [changes in the issuer's ability to redeem](what-forms-can-money-take.md).

The payment record may be final while the issuer can still freeze future transfers or refuse redemption under its terms. A shared network changes how participants agree on a transfer. The promise attached to the asset needs its own examination.

## Which arrangement serves the people making the payment?

Suppose Bob has to pay £2 for flour this afternoon. Cash works if the supplier takes the coin. An approved card sale paying £1.98 tomorrow leaves both a shortfall and a delay. A token payment works now if the supplier accepts the two tokens, even when redemption is expensive. Changing only the supplier's terms can reverse the ranking.

For a small local purchase, immediate use, financial privacy and a way to pay through an outage may matter most. For a distant order, proof of delivery and a route to recover a mistaken payment can be worth the fee. Someone who lacks a particular device, account or form of identification needs an accessible alternative. A second payment app offers little protection from an outage if it depends on the same bank, connection and approval service.

Privacy and control also differ between the routes:

* **Cash** passes directly between two people and cannot be frozen remotely, but it has to be handed over in person.
* **Cards and bank transfers** show intermediaries a full transaction history and can be frozen or blocked under legal or provider rules.
* **Tokens on a public ledger** need no bank to route the payment. Transfers are recorded permanently under pseudonyms, which exchanges can often link to an identity. Some issuers can also freeze their tokens.

Follow the payment through the recipient's next purchase. Count the time, the fees, any need for an advance and what each party can do when a step fails. That gives a more useful comparison than the time it takes a screen to report success.
