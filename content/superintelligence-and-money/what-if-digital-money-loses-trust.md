---
description: "How to keep paying, borrowing and settling debts if people stop trusting digital approvals, whether through quantum computing, P = NP or a long failure."
---

# What if digital money loses trust?

**Keep a way to pay, hold money and prove a debt that does not depend on digital approvals.** If people could no longer rely on them, balances might still be recorded and prices still be in the same currency, but money in one place would no longer be as good as money in another. Cash, records that can be checked in person and local agreements would carry urgent payments while the system was repaired.

A farmer sells grain to a mill. The mill pays on time and both can see the £100 credit. The mechanic needs £100 for a tractor repair today. The mechanic's bank will accept the farmer's instruction only if someone can independently confirm who can spend the balance, and nobody can do that before sowing starts.

First check the agreement. If a final credit settles the mill's debt, the farmer may now have a claim against the provider while the mill owes nothing further. If the agreement requires usable funds and the credit is provisional, the mill may still owe the farmer. Record who must make good the payment before asking the mill to send it twice.

## What could cause it?

| Cause | What fails | How it might appear |
| --- | --- | --- |
| A practical way to break widely used digital signatures | Evidence of who approved a payment | Disputed payments that pass every normal check |
| [Fraud](how-can-people-protect-payments-from-fraud.md) too common and convincing to filter | Confidence that a request is real | Banks delay or refuse ordinary payments |
| A long failure or attack at a shared provider | Access to records and approvals | Whole districts cannot pay |
| A dispute over who controls the records | Agreement on which balances count | Two versions of the same account |

## Could quantum computing or P = NP break digital money?

Two distinct cryptographic threats require very different defences.

* **Algorithm-specific breaks, especially quantum computing.** A large, fault-tolerant quantum computer running Shor's algorithm would break the public-key signatures (RSA, ECDSA and EdDSA) that currently secure most bank messaging, payment certificates and Web3 wallets, without resolving any deeper mathematical question. Against this threat, digital money can remain digital: systems can migrate in advance to **post-quantum cryptography (PQC)** (such as the [first standards published in the US in 2024](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)) and rely on symmetric authentication with larger key sizes, provided operators build crypto-agility into payment rails. The acute transition hazards are dormant accounts and Web3 addresses whose public keys are already exposed before migration, alongside "harvest now, decrypt later" collection of encrypted payment histories.
* **A general collapse of computational cryptography (practical P = NP).** The [P versus NP question](https://www.claymath.org/millennium/p-vs-np/) asks whether every yes-or-no problem with short, efficiently checkable evidence for a yes answer can also be decided efficiently. P = NP would mean it can, removing the mathematical basis for trusting one-way functions altogether, including post-quantum and standard symmetric schemes. "Efficiently" still allows running times too long for any practical use, so a proof alone gives no date for cheaper repairs or unreliable payments; [Stephen Cook explains the distinction](https://www.claymath.org/wp-content/uploads/2022/02/MPPc.pdf#page=91). If a practical method did emerge, software patches would not suffice: payments would have to fall back on information-theoretic, pre-shared-secret, physical or institutional verification (cash, in-person witnesses, physical security devices and local ledgers).

A practical computational breakthrough would pull in two directions. It could let mechanics schedule work and share spare parts at very little cost. It could also leave banks, shops and currency networks unable to rely on their usual evidence of consent. Either can happen without a resolution of the mathematical question.

Before restricting payments, look for independent evidence of disputed approvals or failed settlement and test whether the proposed remedy restores access.

## Can the farmer afford the repair?

Suppose better planning cuts the cost of the repair by £20 and the mechanic passes on all of it. When the payment is disputed, a local buyer will pay £85 in cash for the farmer's entire £100 claim. The buyer can establish the assignment in person, afford to wait and bear the risk of receiving less. Assume the farmer has no other ready money. All figures are illustrative.

| Scenario | Money available today | Repair quote | After allowing for the repair |
| --- | ---: | ---: | --- |
| Existing baseline | £100 | £100 | Exactly enough |
| Computational breakthrough | £100 | £80 | £20 left |
| Digital trust crisis | £85 | £100 | £15 short |
| Combined transformation | £85 | £80 | £5 left |

In the last case the farmer can sow, but has surrendered a claim worth up to £100. A tenant selling the same claim to meet a fixed £100 rent is still £15 short. If the only mechanic keeps the saving, the farmer faces that gap too. If nobody can establish even the right to sell the claim, the £85 offer disappears.

The buyer's discount is the price of taking on delay and uncertainty. It tells us little about the general price level. There is a deeper change if shops routinely take £100 of completed payments through one provider for goods that cost £115 through another, even after both payments settle. The [singleness of money](https://www.bis.org/publications/aer-2025/next-generation-monetary-financial-system) depends on people being able to treat the same amount from either source as worth the same.

## Could better planning reduce the need for money?

Suppose the depot used to keep ten £20 parts on hand so every farm could have a repair immediately. If better forecasting and shared transport let it guarantee the same service with six, the depot can release £80 of working capital as it runs down its stock. Across many depots that could reduce demand for short loans. Test the guarantee in a bad season when several tractors need the same part.

Take the change further. A co-operative might automate its workshop and give each member a right to timely repairs. The farmer no longer needs £100 on the day a tractor breaks down. The co-operative may still need cash for imported parts, and members need a rule for sharing the last one. Compare the cost of membership and the wait for an urgent job with [paying for each repair](will-superintelligence-make-money-unnecessary.md).

A cheaper repair also lets £100 buy more. If the price of a tonne of grain falls from £100 to £80 as well, a tonne still buys one repair, but the farmer needs a quarter more grain to meet a fixed £100 loan repayment. [Falling prices](what-happens-when-prices-continually-fall.md) can improve living standards while putting some borrowers under pressure.

## What if the split lasts for years?

The mill could offer cash at a lower price for grain. A farmer able to wait can sell elsewhere. One who borrows each spring may have to accept the mill's price, buy from its chosen mechanic and give it first claim on the harvest. A mill with sole access to both districts' payment systems could earn more from changing money than from milling. Compare the prices growers actually receive after conversion and credit costs.

A lender might still finance a repair against independently confirmed grain deliveries. If several lenders can each produce a record giving them first claim to the same grain, a prudent lender might require more security or lend only to established customers. Cheaper assessment of crop prospects could help a new grower while leaving this obstacle intact. Record rejected applications and the cost of credit for new farms alongside losses on approved loans.

Trade can continue on different terms. Local producers might [share equipment directly](could-superintelligence-coordinate-an-economy-without-money.md) or clear debts among themselves, paying only the difference in cash. A parts supplier abroad may accept neither local credit nor an hour on the tractor. Whoever can supply a currency the exporter accepts can set terms for the whole district. A common unit for old debts can survive long after people have switched the money they use to trade and save.

## Who should advance the money?

Take ten farmers with the same £100 claim and a £100 repair. Compare three offers.

* **Lend the shortfall.** If all ten sell for £85, another £150 would complete the repairs. The farmers have given up their claims and still owe £150 plus any interest. This works best for a profitable crop and a short delay.
* **Buy the claims at face value.** An authorised public fund advancing the whole amount needs £1,000 available now. If it recovers £850 in total it loses £150 before costs. Full recovery leaves only funding and administration costs. Record each transfer of rights independently so the same claim cannot also be paid to the grower.
* **Arrange the repairs.** If nobody can safely take title, a co-operative could allocate its own workshop time. Decide whose crop is most at risk, publish the rule and hear objections before the final slot goes. The growers keep their claims. The workshop still needs parts and a source of payment.

In the first route private buyers already supply £850 and bear any shortfall on the claims. Together with the £150 loan that makes the same £1,000 of immediate funding as a public purchase. With full recovery the buyers gain £150 before costs while farmers still owe £150. If recovery is only £700, buyers lose £150. A public buyer would then lose £300. Compare the cost of tying up funds, the risks shifted to farmers and the protection each can actually obtain.

Prefer an advance against a confirmed claim where the delay is temporary. A standing guarantee at face value could let weak providers pass losses to everyone else. Require providers to contribute to the cost, investigate repeated failures and limit new commitments. Where ownership is contested, fund urgent help separately and let an independent decision settle title. The [Bank of England's exercise](https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/letter/2023/thematic-findings-2022-cyber-stress-test.pdf#page=4) examined alternatives including emergency cash and credit. It gives no estimate of the cost of running a replacement for years.

## Which kind of money would still work?

A fully backed account protects the funds set aside for payment. It can still leave two people claiming the same balance. A public account helps where the issuer can recognise the owner independently and traders will accept the payment. A collection of local banks with separate records and enforceable guarantees may perform better if a national decision could wrongly exclude the entire district. Cash permits immediate local exchange but takes time and money to deliver across borders.

For a [cryptocurrency or token](../monetary-systems-and-monetary-policy/network-coins-tokens-and-programmable-money.md), a community might agree to start again from earlier balances. Growers who delivered grain since then need a way to prove delivery and recover payment. Two successor communities can each recognise a balance. They cannot each collect the same debt from the mill. A coin with no promise of redemption depends on what others still accept for it. Check [which agreement settles an old invoice](../implementation-and-transition/how-can-new-payment-systems-be-introduced.md#what-if-nobody-owes-the-coins-face-value) before treating the new units as payment.

Keep separate ways to pay and [reconsider charging people to hold money](../choosing-a-monetary-system/should-holding-money-carry-a-charge.md) if the only reliable reserve now carries a penalty. Judge the replacement by whether an unfamiliar farmer can receive a payment, buy the part and contest a mistake at a reasonable cost without giving a single provider a permanent record of every purchase.
