---
description: "How to distinguish a failed provider from a failing unit of account and keep payments working while losses are recognised and disputed."
---

# What happens when a currency fails?

The grocer refuses 100 local units. The terminal could be offline. The issuer might have suspended withdrawals. Or the grocer might expect a replacement order costing 100 today to cost 150 tomorrow.

A new currency could leave the same terminal broken, the same reserve shortfall unpaid and the same budget creating pressure on prices. Find out which promise failed before replacing it.

## What still works?

Try a small purchase through another provider. Ask for a cash price, a price for delivery next month and a firm conversion quote for the whole balance. Compare several sellers. One refusal may reflect one shop's policy.

| Observation | First explanation to check | Evidence that would change the response |
| --- | --- | --- |
| A transfer stalls but cash in the same unit buys the usual amount | A service interruption | Payments through unrelated routes also fail or merchants change their prices |
| Deposits at one institution trade at a discount | Doubt about that institution's ability to pay | Its assets are sound and a short settlement delay explains the difference |
| A token trades below its promised value | A barrier to redemption, reserve loss or a shortage of willing dealers | Verified redemption by ordinary holders resumes at low cost |
| Several providers work, yet sellers shorten quotes or ask for another unit | Loss of confidence in future purchasing power | The rise is confined to one scarce item and other contracts remain unchanged |
| The official exchange rate holds but nobody will sell at it | Convertibility has been rationed | A buyer can obtain the full amount on time at the quoted price |

These failures can cause one another. An outage can start a run. Selling reserves to meet the run can create losses. Issuing money to cover large losses can raise prices if spending outruns supply. The sequence determines which intervention can still prevent damage.

## Keep the next payment possible

Alice sends £100 just before a system stops responding. Bob sees nothing. If Alice pays cash and the original instruction later settles, Bob receives £200. If both wait and the first payment has failed, Bob may miss payroll.

Give both parties a receipt identifying the instruction and a route to check whether it was accepted, settled or cancelled. A fallback provider can advance the amount to Bob, recover it from the incoming transfer if it completes and pursue the agreed payer if it fails. Define who covers an advance that cannot be recovered. Reconcile outstanding instructions before processing duplicates.

On 20 October 2014 the Bank of England's real-time gross settlement service suffered a nine-hour disruption. [The independent review announcement](https://www.bankofengland.co.uk/news/2015/march/boe-publishes-independent-review-of-rtgs-outage) records that all submitted payments, worth £289.3 billion, settled that day after operating hours were extended. Same-day completion leaves open the effect of missed earlier deadlines. Track time to usable funds for a house completion, a payroll and a medical supplier alongside the total settled.

## Separate a delay from a permanent loss

An issuer owes holders 1,000 units and has only 200 immediately available. If another 800 is due tomorrow from a dependable payer, an advance or a brief, clearly communicated delay may preserve value. If only 600 will arrive, [financing the delay](stablecoins-backing-and-redemption.md) cannot remove the loss of 200.

Suppose there are ten equal claims of 100. The issuer has no further assets and owners' funds are exhausted. Total recovery is 800. Compare possible settlement rules before paying anyone.

| Rule | First five holders, each | Other five, each | Who absorbs the loss? |
| --- | ---: | ---: | --- |
| Equal proportional recovery | 80 | 80 | Everyone loses 20 |
| Pay the first five in full | 100 | 60 | The other five lose 40 each |
| Protect all claims using an outside guarantee | 100 | 100 | The guarantor supplies 200 |

The table shows eventual recoveries. With only 200 available now, even the equal settlement needs another 600 to deliver all ten payments of 80 today. A guarantee covering the final loss of 200 leaves 600 still to find if everyone needs 100 today. The same advance could cover either delay if the other 600 really does arrive tomorrow.

A household needing 90 for rent cannot meet it with 80. A temporary hardship payment can protect that household without rewarding whoever reached the queue first. Fund it explicitly. Changing creditor priorities after people have relied on them can itself undermine confidence. Establish the applicable rights, publish the valuation and allow a challenge to both the balance recorded and the treatment of the claim.

For a currency issuer able to create the promised domestic units, a negative accounting position has different consequences. The issuer may still settle in those units. It cannot create foreign exchange or guarantee what the domestic payment will buy. [The BIS discussion of central bank losses](https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead) identifies the importance of fiscal arrangements and credibility for continued independence.

## When prices lose their meaning

If a loaf rises from 2 to 20 to 200 units, a worker paid monthly may try to spend on payday. Sellers can shorten contracts, demand advance payment or quote in a more reliable unit. Faster spending reinforces the rise. High inflation also erodes the real value of tax receipts between assessment and collection, widening the public deficit and tempting the government to print still more money to cover the gap. Investigate losses of production, foreign obligations, the public deficit, monetary financing and whether people expect those conditions to continue.

Replacing 100 old units with one new unit turns a price of 200 into two. A wage of 10,000 becomes 100. Each still buys 50 loaves. Removing zeros can simplify bookkeeping once stability returns. It leaves the reasons for further price increases untouched.

Ending hyperinflation requires stopping the fiscal deficit from driving money creation. Countries have achieved that through two broad routes. Some restored a domestic currency with a credible limit on its supply. Germany [ended its 1923 hyperinflation](https://www.nber.org/books-and-chapters/inflation-causes-and-effects/ends-four-big-inflations) by stopping its central bank from financing the government and introducing the strictly limited **Rentenmark**. Brazil's **Real Plan** of 1994 first introduced [a stable unit of account, the URV](https://www.bcra.gob.ar/archivos/Pdfs/Institucional/presentacion-Franco-14-10-2024.pdf). Contracts and prices could settle in that unit before it became the new currency, the real. Others abandoned their own unit: in early 2009 Zimbabwe adopted a multicurrency system after hyperinflation. [The IMF's 2010 mission statement](https://www.imf.org/en/news/articles/2015/09/14/01/49/pr10107) credited the change with helping restore price stability and financial intermediation alongside changes in public finances. The episode shows that an outside unit can help restart exchange under severe conditions. It does not isolate the effect of the unit from the policy changes or settle how the country should fund banks in a later crisis.

## What does a fair conversion require?

Suppose the grocer owes 1,000 old units on a loan and holds a deposit of 1,000. At ten old units per new unit, both become 100. Converting the deposit at twenty and the loan at ten leaves the grocer with 50 against a debt of 100. Compared with converting both at ten, the deposit bank owes 50 less. A separate lender still has a claim of 100. If the shortfall causes the grocer to default, the lender could lose even as the deposit bank gains.

Inventory cash, deposits, loans, prices, wages, benefits, tax liabilities, advance orders and pending transfers. State the conversion time, rounding rule, treatment of arrears and position of people unable to present records on that date. A foreign creditor may still require the original currency. A domestic announcement cannot ensure acceptance elsewhere.

Keep old statements accessible, publish worked conversions and give people an independent route to correct errors without losing access to the undisputed amount. Test conversion through a second provider and with people who have only paper records. Reopening after an outage, resolving an insolvent issuer and adopting another unit need different powers. Prefer the narrowest change that restores dependable payment and addresses the cause of the failure.

Before moving to another unit, [convert the contracts](../implementation-and-transition/what-happens-to-existing-savings-wages-and-debts.md) as well as the cash. Test a foreign debt whose value in local wages changes even after every domestic figure is converted correctly.
