---
description: "What a bank failure, a settlement outage and a run on a stablecoin reveal about protecting the money people need to spend."
---

# Monetary reform and the security of payments

A bakery has enough to pay its staff on Friday. Its bank fails on Thursday evening. The owners need to know how much of the balance will survive, whether the payroll file will run and what to do if a worker needs money before the bank reopens. A promise to make good the full balance answers only the first question.

## Can a bank fail without its customers losing their deposits?

In March 2023 the [Bank of England transferred Silicon Valley Bank UK to HSBC](https://www.bankofengland.co.uk/explainers/what-happened-to-silicon-valley-bank-uk). The UK business could continue with a new owner. The Bank reports that the transfer required no UK taxpayer funds. A buyer willing to take on the business and an authority able to arrange a sale at short notice made this possible. A forced sale can also concentrate banking in fewer hands. A crisis affecting several banks may leave few willing buyers.

The US parent failed separately. More than $40 billion had been withdrawn in one day, according to a [Federal Reserve reconstruction](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html). Authorities protected even uninsured depositors. The [US deposit insurer's special assessment](https://www.fdic.gov/news/fact-sheets/special-assessment-final-rule-11-07-23.pdf#page=1) sought to recover losses attributable to protecting uninsured deposits at Silicon Valley Bank and Signature Bank from the banking industry. The firms paying the assessment could absorb it in profits or change what they charge customers. The assessment alone cannot tell us who ultimately paid.

A payroll account can exceed an insurance limit for just one day. Raising a limit permanently reduces exposure on that day but also gives large depositors less reason to monitor a bank. Compare a protected payroll service with a wider guarantee. Check whether staff claims are separately recorded and whether wages actually arrive on time. An unrecorded claim is difficult to transfer however sound the assets behind it.

## What happens to money built on top of those deposits?

Circle had [about $3.3 billion of reserves for USDC at the US bank](https://www.circle.com/pressroom/3-3-billion-of-usdc-reserve-risk-removed-dollar-de-peg-closes). USDC is a token intended to exchange for one dollar. Holders could trade tokens with each other while direct exchange with the issuer was constrained over the weekend. The [Federal Reserve study](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html) reports trades as low as 86 cents. Its chart of hourly observations shows a less extreme low. The price recovered as deposit protection and access to reserves became clearer.

Consider the amounts. $3.3 billion was about 8% of the backing. Even losing that entire slice would leave roughly 92 cents of assets per token on simplified assumptions of exact initial backing, no further losses and equal treatment. A seller accepting 86 cents could have doubted other assets, feared being last to redeem or needed dollars immediately. The temporary price alone cannot tell us which. Neither the 14-cent fall nor the subsequent recovery measures the loss on the bank deposit.

Keep the hypothetical 8% loss and take 100 tokens. If the first 80 holders can each redeem one for a dollar, only $12 remains for the last twenty, or 60 cents each. Equal treatment would have given everyone 92 cents. The order of claims can give even a well-informed holder a reason to sell at 86 cents. This example assumes a loss that the observed price does not establish.

The same study traces a further effect. Holders could exchange USDC for another token, Dai, through a facility quoting a fixed exchange rate. This gave some holders an exit while moving exposure into the assets backing Dai. Check whether two apparent alternatives rely on the same bank or on one another. Compare [who can demand redemption and on what terms](../monetary-systems-and-monetary-policy/stablecoins-backing-and-redemption.md).

Runs are not confined to commercial banks or crypto tokens. In September 2008 the Reserve Primary Fund, a US money market fund that held Lehman Brothers debt, could no longer value its shares at $1. [Investors withdrew $439 billion from money market funds](https://elischolar.library.yale.edu/journal-of-financial-crises/vol4/iss2/30/) before the US Treasury stopped the run with a guarantee. This matters for full-reserve proposals. Backing payment accounts in full leaves the risk in place if companies and savers move their cash into uninsured substitutes that promise to trade at face value.

## Did payments finish on time?

On 20 October 2014 a failure of the Bank of England's system for settling payments interrupted CHAPS, a UK high-value payment service. The [independent review](https://www.bankofengland.co.uk/-/media/boe/files/report/2015/independent-review-of-rtgs-outage-on-20-october-2014.pdf?hash=95DAB90636DD5D501E135832B54F5C359C8AE72F&la=en#page=8) reports that all submitted payments, worth £289.3 billion, settled within hours extended to 8 pm. A Law Society survey with 157 responses suggested several hours of delay for 51% of housing transactions due that day and possible failure to complete that day for up to 30%. The survey was indicative. The respondents may have been unusually affected.

Both accounts can be true. A payment can settle at 7 pm after an office closes, keys become unavailable and a family pays for a hotel. A payment a solicitor could never submit is also absent from the total submitted. The relevant denominator for the family is every purchase due to complete. Ask users about the deadline before looking at the operator's success rate.

Test a second route by disabling the bank, its identity service and the settlement system in separate exercises. Two cards on the same account might cover a broken card reader and fail together when the account is inaccessible. Cash can buy food locally but may be impractical for a payroll run. [Offline payments](https://www.bankofengland.co.uk/report/2025/offline-payments-design-note) require rules for lost devices, duplicate spending and whose record prevails when connections return.

## What can reform prevent?

| Arrangement | Protection if loans go bad | What still needs testing |
| --- | --- | --- |
| Insured deposits with rapid transfer | A fund or buyer protects eligible balances | Coverage, access before transfer, reliable records and a crisis with few buyers |
| Separately held client assets | A pool kept apart from the provider's own business can be returned | Missing money, failure of the custodian and time to identify the owners |
| Fully reserved accounts | Settlement money backs covered balances in full if the rule is enforced and claims are protected | Access to reserves, fraud, operating failures and finance for borrowers |
| Direct public accounts | Households have a claim on the public issuer even if their intermediary fails | Ability to change provider, privacy, exclusion and failure of shared infrastructure |

The [UK distinction between safeguarding and deposit insurance](https://www.fca.org.uk/consumers/using-payment-service-providers) matters here. The FCA describes two ways authorised payment and electronic money institutions can safeguard funds. They can separate the funds in a bank account or arrange insurance or a comparable guarantee. Check the bank's ability to release the money in the first case and the terms and speed of a claim in the second. A right to a share of a pool and a guarantee to restore an eligible balance can give different results when assets are missing. A direct public option could protect those choosing it while leaving other banks free to issue deposits. To justify making it exclusive, ask what additional failure exclusivity prevents, how much activity would move to unprotected promises and who could prevent a valid payment.

## How much lending would survive?

[Benes and Kumhof's Chicago Plan study](https://www.imf.org/en/publications/wp/issues/2016/12/31/the-chicago-plan-revisited-26178) models much more than changing a reserve requirement. Their transition restructures debt and changes the public balance sheet. The model produces large gains, including a level of output approaching 10% above the comparison path. The authors can specify who provides funding at conversion and what happens to debt afterwards. A country would have to secure those commitments. Assigning the whole gain to full reserves would credit one rule for an entire package. [Giuseppe Fontana and Malcolm Sawyer](https://eprints.whiterose.ac.uk/id/eprint/103348/) raise further objections. They argue that full-reserve proposals neglect shadow banking, tend to hold back spending and leave room for near-moneys that undermine the rule.

The [Bank of England's illustrative exercise](https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money) instead shifts around a fifth of household and non-financial company deposits to new forms of digital money. Banks replace funding with longer-term market borrowing. Under one pricing assumption their lending rates rise around 0.2 percentage points, £200 a year on a constant £100,000 balance. Different pricing and policy responses alter that estimate. Multiplying it by five to predict complete conversion would assume the fifth tranche costs the same as the first and the same borrowers still qualify. [The later stress exercise](../choosing-a-monetary-system/how-should-people-hold-and-exchange-money-safely.md) asks how well banks could meet withdrawals and uses household deposits payable on demand as its starting point.

Attempts to move in this direction show where the resistance lies. In the United States the Federal Reserve [refused an account to The Narrow Bank](https://www.bankingdive.com/news/fed-denies-tnb-master-account-after-six-years/708648/) after a six-year application, citing risks to financial stability and to its control of monetary policy. In Iceland, [a 2015 report commissioned by the Prime Minister](https://www.stjornarradid.is/media/forsaetisraduneyti-media/media/skyrslur/monetary-reform.pdf#page=14) called sovereign money a promising basis for reform and recommended a feasibility study. In Switzerland's [2018 sovereign money (*Vollgeld*) referendum](https://swissvotes.ch/vote/618.00/kurzbeschreibung-de.pdf#page=3), 75.7% of voters rejected the proposal. The [chairman of the Swiss National Bank had argued](https://www.snb.ch/en/publications/communication/speeches/2018/ref_20180503_tjn) that it would disrupt lending, politicise the central bank and limit its response to a crisis.

A vote leaves the nationwide system untried and cannot supply missing data on later loan offers. Compare [a bank and an issuer through conversion and the next lending decision](modelling-alternative-monetary-systems.md). A solvent bank can run short of funding if its public advance falls due before replacement savings arrive.

## What should be tried first?

Require a credible way to pay through a provider failure, including access for people without another account. Practise transferring records and paying wages. Compare a protected option with better insurance and continuity arrangements on the same deadlines, losses and cost. Record mandates wrongly stopped and the time to correct them. A provider that refuses every difficult customer can otherwise appear unusually safe.

If even a well-run transfer cannot protect essential balances, a direct or fully backed option becomes more attractive. If the main failures concern authentication or a common outage, changing the issuer leaves the main weakness intact. Before withdrawing other arrangements, demonstrate that the alternative can handle peak loads, allow an independent route of appeal and keep viable borrowers financed through a bad year.

There is a separate case for [backing all payment balances](../choosing-a-monetary-system/who-should-create-money.md) even if a rescue always succeeds. It removes the need to replace settlement assets lost on private lending and lets issuance respond to the demand for money separately from loan approvals. This requires actual segregation and independent control of issue. The cases above test parts of that case. They leave open the [commitments savers will make under demurrage](modelling-alternative-monetary-systems.md#when-will-savers-close-the-funding-gap).
