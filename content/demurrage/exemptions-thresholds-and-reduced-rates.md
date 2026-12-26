---
description: "How to protect essential balances and judge whether a lower rate pays for an extra service or rewards a change of label."
---

# Exemptions, thresholds and reduced rates

**Protect essential reserves with an allowance or an equal payment to each person. Offer a lower rate only where it buys a service worth more than the receipts given up, and set the standard rate high enough that the lower rate still stops a passive owner's share growing.** Protecting households and rewarding a service are separate decisions. The best protection for a household need have little in common with the best way to buy a lending service.

A family needs £1,000 available in case the boiler fails. A landlord has £1,000 waiting for the next investment. At 5% a year both pay £50 if they keep the balance for a year. The landlord can move into another asset. The family may be unable to risk a delay in getting the money back. A single rate treats them alike and makes the bill easy to verify. Anything else needs a reason that survives the cost of checking claims.

## A protected amount or a payment to everyone?

Compare a single annual 5% rate with three ways to protect £500. For now balances are constant, each person has one account and the £25 payment comes from a separate budget. Negative figures mean the participant receives money overall.

| Balance | 5% on all of it | First £500 free | £25 payment to each person, 5% on all balances | 5% on the whole balance once above £500 |
| --- | ---: | ---: | ---: | ---: |
| £0 | £0 | £0 | −£25 | £0 |
| £100 | £5 | £0 | −£20 | £0 |
| £500 | £25 | £0 | £0 | £0 |
| £501 | £25.05 | £0.05 | £0.05 | £25.05 |
| £1,000 | £50 | £25 | £25 | £50 |

Under the last rule, receiving £1 at the boundary could cost £25.05. Charging only the excess removes that cliff. A fixed payment has the same effect as the protected band above £500, but helps people with little or no money more. It also keeps the incentive to reduce even small balances. Someone who needs their whole balance for a bill may prefer the protected band.

A community promising £25 to everyone needs to fund it even if many people hold less than £500. If it uses [only the charge receipts](what-should-happen-to-the-proceeds.md), the payment can change. Payment dates matter too. A refund next month cannot save this week's rent.

## Does the protection follow the person or the account?

A person keeping £1,000 in one account pays £25 with a £500 protected band. Two accounts of £500 each pay nothing if the band applies per account. Choosing how to prevent splitting is a trade-off between financial privacy, resistance to account splitting (known as a Sybil attack) and upfront funding.

| Design | Balance privacy | Account-splitting resistance | Switching and outage resilience | Upfront funding needed |
| --- | --- | --- | --- | --- |
| Cross-provider per-person exempt band | Poor: requires aggregating each person's balances across all providers | Strong if cross-provider identity linking is enforced | High once linked | None (forgone receipts only) |
| Single nominated exempt account | Moderate: requires a uniqueness check without pooling all balances, though the nominated account is linked | Moderate: stops one person claiming twice, but invites splitting across family members or nominees | Weak: a switch, separation or provider outage can leave the wrong account protected | None (forgone receipts only) |
| Flat charge on all accounts plus equal per-person payment | Strong: accounts can remain unlinked or pseudonymous; identity is checked only once to claim the payment | Complete: splitting money across ten accounts saves nothing | High: payment arrives regardless of which account holds bills | Requires budgeted funding even when average balances are small |

Privacy and resistance to splitting favour a flat charge paired with an equal payment to each person wherever the payment can be funded and arrive on time. Where upfront funding is unavailable, a single nominated account backed by a privacy-preserving uniqueness credential avoids building a centralised wealth register, provided users can reassign it quickly during an outage or separation.

A joint household account, a sole trader's payroll account and money held on someone else's behalf present different claims. Paying by household can disadvantage unrelated adults sharing accommodation. Offer an alternative for people without standard documents and an appeal with prompt temporary protection.

**When the band applies** also matters. A worker has £1,000 for half a year and nothing for the other half. The yearly average is £500. Exempting the first £500 of that average leaves nothing to pay. Exempting the first £500 at every instant leaves £500 exposed for half a year, costing £12.50. The second rule charges more for irregular income even when the annual average is identical.

A household facing an unusually large medical or repair bill may need more than a standard allowance. A temporary waiver or direct grant can meet that need. Requiring proof of every intended purchase can delay help and expose private information. Where ordinary payments would require repeated intrusive checks, favour an allowance or a payment everyone can claim.

## Should companies and charities have an allowance?

Usually not, because an allowance for each organisation is easy to multiply. Suppose the first £500 is free and the rate is 5%. Each organisation saves up to £25 a year. A business that divides itself into ten companies could save £250 instead of £25 without changing what it does. A larger allowance makes the paperwork more worthwhile. An allowance for each person avoids this where identity is checked, because one person cannot register as several.

Charging the whole balance has a cost too. Suppose a charity sets aside £20,000 for wages a week before each monthly payday. At 5% a year that costs about £19 a month, or £230 a year. A large firm that can move money automatically or borrow for a few days may avoid most of the charge.

Start with the reason for holding the money. [Prompt payment](../choosing-a-monetary-system/should-holding-money-carry-a-charge.md#could-prompt-payment-do-the-same-job) and [short-term working capital](../money-creation-banking-and-credit/financing-working-capital-and-investment.md) can shorten the time an employer needs to keep it. If the remaining cost threatens useful work, a rebate based on wages actually paid follows the number of workers, however many companies employ them. Someone still has to check the payroll records.

An allowance could be the better choice where companies can be traced reliably to their owners, so that a whole group shares one, and where checking wages would cost more than the help is worth.

## Can a discount pay for itself?

Suppose a scheme has average balances of £50 billion. It charges 3% a year except on £10 billion qualifying for a reduced rate of 1%. Assume the currency keeps its purchasing power and ignore administration at first.

* At 3% on all £50 billion the collector receives £1.5 billion.
* With the discount, £40 billion × 3% plus £10 billion × 1% gives £1.3 billion.
* The difference on the same stock is £200 million. At 3%, recovering it requires £200 million ÷ 0.03, about £6.67 billion of balances.

The useful comparison is with the amount people would have held **without** the discount. Keep the discounted scheme at £50 billion and vary that estimate.

| Average balances without a discount | Receipts at a uniform 3% | Advantage of collecting £1.3 billion with the discount |
| --- | ---: | ---: |
| £50 billion | £1.50 billion | −£200 million |
| £45 billion | £1.35 billion | −£50 million |
| £43⅓ billion | £1.30 billion | £0 |
| £40 billion | £1.20 billion | +£100 million |

The discount improves gross receipts only if it preserves **more** than £6⅔ billion of otherwise lost standard-rate balances. If it costs an extra £30 million a year to verify, it needs to preserve more than £230 million ÷ 0.03, about £7.67 billion. At £40 billion without the discount the advantage after that cost is £70 million.

On a fixed ledger where every unit remains covered, selling to someone else cannot remove £10 billion from the total. The case for maintaining the number of units requires a route out, such as redemption and cancellation. Even with a fixed stock, a fall in the currency's value can reduce the services the receipts will buy. Compare [voluntary demand, exchange prices and actual costs](monetary-demand-velocity-and-avoidance.md) in a common unit.

## Does a useful service justify a lower rate?

Being able to charge less for useful activity is one of demurrage's strengths. The community might accept less revenue in exchange for a service. A reserve of £1,000 charged at 2% instead of 5% saves its provider £30 a year. If it produces £1,000 of extra year-long lending and the whole saving reaches borrowers, borrowing costs could fall by three percentage points. If the provider makes the same loans on the same terms, it keeps the £30.

An unused promise to lend can itself have value. A bakery may keep employing people because it knows it can draw £1,000 if the mill pays late. Test whether the funds are really available when several firms draw at once, what the contract allows the provider to refuse and how much the bakery would pay for the commitment. A zero draw in a quiet year says little about its reliability.

Compare the concession with paying providers directly for verified availability on equal terms. A discount proportional to balances can overpay someone who already has ample funds and underpay a small provider doing costly checks on a borrower without collateral. A direct contract invites disputes about performance and favouritism. Ask for competing offers, publish what was purchased and review the failures.

## When a label pays better than the service

Two companies with the same owner could lend to each other solely to qualify. With a £30 discount and £5 in paperwork, the owner could gain £25 without funding any outside business. Requiring a long lock-up raises the cost of the arrangement but can also make a genuine lender unable to meet withdrawals. A fixed minimum rate stops a complete exemption. It cannot establish that the promised service has been supplied.

A single balance might support lending and be pledged against a second obligation. Count the balance once in the budget. Test whether both services can be performed on the same day. If a £100 approved claim falls due against a position from which only £80 can be withdrawn, name who supplies the other £20, when they pay and who bears the loss if the position never recovers. [Collateral and guarantees](../money-creation-banking-and-credit/collateral-guarantees-and-access-to-credit.md) allocate that risk.

## Can a useful service still reward passive ownership?

Suppose a provider commits 10,000 units for a year. After paying for the work, insurance and ordinary expenses, the owner receives 400 units in fees. The standard charge is 5%. Lending or supplying liquidity earns a reduction of two percentage points. Calculate both amounts on the same 10,000 for this example. Assume constant prices and no losses this year.

| Arrangement | Net service income before the charge | Charge | Change for the owner |
| --- | ---: | ---: | ---: |
| Idle balance at 5% | 0 | 500 | −500 |
| Service at 5% | 400 | 500 | −100 |
| Service at 4% | 400 | 400 | 0 |
| Service at 3% | 400 | 300 | +100 |

Even at the full rate the service saves the owner 400 relative to leaving the money idle. At a 5% standard rate, the two-point discount turns that advantage into a positive return. At 4% the owner can preserve the balance indefinitely on these terms. At 3%, repeating the arrangement and reinvesting at the same rate grows 10,000 to about 12,202 in 20 years. Follow who pays those fees and whether the same opportunity can continue as more people enter.

The discount can stay if the standard rate allows for it. Raise the standard rate to 6% and the same two points leave the provider paying 4%. An idle balance now loses 600 and the provider breaks even, so the service is worth 600 to the owner without letting the balance grow. [Set the reduced rate first](how-should-the-rate-be-set.md#what-if-some-balances-pay-a-reduced-rate), then the standard rate above it.

**A low-risk position that lets a passive owner's share of total wealth keep growing is a design failure.** Here total wealth is constant, so any positive return raises the share. If total wealth grew by 1% a year, the owner could keep 1% without gaining on everyone else. The [method for setting the rate](how-should-the-rate-be-set.md#what-is-the-test) applies the same test to the lowest rate an owner can reach.

A year without a loss is insufficient to show that a position is low-risk. Separate payment for work, the cost of giving up access and the possibility of losing principal. Test what remains on the best terms a large owner can get.

The service can still be worth rewarding. If a provider needs 150 units to keep an additional lending facility open, invite competing offers for that work. A discount of 200 on a balance the owner would have kept anyway costs the community 50 more and could still leave the facility unavailable when borrowers need it. Pay for the capacity actually provided and check the return left to the owner after paying the operator.

## Who bears the loss?

**Staking.** An operator can earn a fee for checking transactions. A holder who delegates the work may receive part of the rewards and a transferable claim, as in [pooled staking on Ethereum](https://ethereum.org/staking/pools/). Deduct the operator's fee and any insurance premium. If the operator breaks the rules, whose balance falls? If a guarantor makes the holder whole, check how much it can pay when several operators fail. A payment for running equipment and a protected return to its passive financier have different justifications.

**Fully collateralised lending.** Suppose a borrower pledges assets worth 12,000 against a loan of 10,000. If a sale nets 9,500 when repayment fails, someone must absorb 500. [Aave's liquidation rules](https://aave.com/help/borrowing/liquidations) illustrate why relative prices and the timing of a sale matter. If the collateral instead consists of 10,000 units of the same currency, readily available to the lender, check whether it will still cover the debt after charges. A guarantee can move a loss to others even when the lender faces little risk.

Follow the [actual coins and the loan claim](which-balances-are-charged-and-who-pays.md#where-does-a-loan-leave-the-charge). Once the borrower spends the coins the next holder pays the charge on them. Any reduction of the amount owed to the lender is a contract term. It produces no second receipt for the treasury. A contractual reduction that makes lending just as costly as keeping the money can remove the incentive to lend.

**Combined reductions.** Suppose a stake earns a one-point reduction and using its receipt as collateral earns another. Together they turn 5% into 3%. If the same owner still earns 4% after costs and can exit at face value, the last row of the table applies. Check the owner's combined position across contracts, including the cost of financing and the loss if both commitments are called. Cap the total reduction on the underlying balance so that the lowest combined rate still passes the test. Paying for a verified service directly can be simpler than classifying every combination.

## Should public services require a balance?

Requiring a person to keep £1,000 at 1% creates a recorded balance and collects £10 a year. Someone who has to borrow that £1,000 at 8% pays another £80 if the principal stays outstanding all year. Someone unable to borrow could lose access entirely. Paying the £10 says little about whether the person wants to hold the currency.

For a real risk, such as failure to return rented equipment, estimate the loss and compare a proportionate deposit with a guarantee, insurance, a smaller deductible or accepting occasional losses. Specify who can claim, what evidence they need, who hears disputes, how hardship is handled and when the money is released. If the deposit itself falls under the charge, say who replenishes it. A claim for £1,000 against £990 needs another £10.

Keep access to essential services independent of supporting demand for a currency. A need for revenue gives the issuer no special claim to a household's emergency reserve. The [Tax documentation](https://tax.economy2.org/non-distortionary-taxes/public-services-and-collateral-in-the-currency) considers a wider deposit proposal. Test the currency with voluntary balances alone.

[Check a household's ability to save for a future bill](../saving-liquidity-and-interest/liquidity-and-the-value-of-holding-money.md#what-will-alice-need-to-buy-in-five-years) under the proposed rate. Compare a simple allowance and a funded payment before adding categories. Offer a reduction for a service only where its additional value justifies the cost, including verifying claims, tying up funds and the higher standard rate everyone else pays.

[Follow a claim for 100 when only 80 can be withdrawn](../choosing-a-monetary-system/should-people-be-required-to-hold-money.md). The priority of competing claims and a guarantee determine whether the claimant, the holder or someone else must cover the remaining 20.
