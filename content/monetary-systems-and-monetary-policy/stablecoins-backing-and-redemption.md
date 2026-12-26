---
description: "Why a token can trade below £1 with £1 of assets behind it, and how the order of withdrawals changes who loses money."
---

# Stablecoins, backing and redemption

A token is as good as the money it promises only if its holder can get that money when it is needed. That depends on what backs it, who has the right to redeem it, how quickly and what happens if the issuer fails.

A shop accepts 500 tokens because each is supposed to be worth £1. Its supplier wants national currency this afternoon. The issuer publishes a statement showing £1,000 of reserves against 1,000 tokens. The statement alone does not show that the shop can get its £500 in time.

A **stablecoin** aims to track a reference value. The shop also needs to know which assets belong to the holders, when they can be sold, who has a right to redeem and when the money will arrive.

## Follow the claim to the bank account

Suppose a customer pays £500 to an issuer. The issuer adds £500 to a reserve account and issues 500 tokens. The customer pays the shop. Ownership of the tokens changes. The balance at the reserve bank need not move. For the shop to receive money at its own bank, someone must still transfer national currency.

![At issue a customer pays £500 into reserves. At the till 500 tokens pass to the shop while reserves stay put. At redemption the tokens are cancelled and the shop receives £500 if the issuer can pay.](../../assets/images/token-redemption.svg)

An eligible dealer can buy tokens for 97p and redeem for £1. At a cost of 1p per token, the dealer earns 2p before financing and risk. A small holder facing a fixed £5 charge for redeeming 100 tokens would receive only £95. Selling all 100 to the dealer for £97 could be better. If redemption closes over a weekend, the dealer has to finance the purchase and bear the risk of a loss on Monday.

Check whose terms apply. [Circle's USDC terms for holders outside the European Economic Area](https://www.circle.com/legal/usdc-terms) require a Circle Mint account in good standing for direct redemption with Circle. Within the area, [Circle France describes a separate route for retail holders](https://www.circle.com/legal/mica-redemption-policy) using a request form, eligibility and identity checks and a bank account in the area. A shop redeeming business receipts cannot assume it qualifies as a retail holder. A secondary market price reflects what a buyer will pay now. It can move even when the issuer's formal promise is unchanged. That weakens the **singleness of money**, the expectation that every payment in the same currency trades reliably at face value across the economy.

Follow the reserve income too. An issuer holding short government bills that earn 4% while paying token holders 0% captures substantial private seigniorage, income that public cash and central bank reserves normally return to the treasury. When interest rates fall, that business model can also tempt issuers to reach for riskier or less liquid reserve assets.

## Which holder can redeem?

Keep the full £1,000 available in cash. Two parties each claim the same 500 tokens. The network agrees which account received them, but the earlier holder disputes permission to transfer them. The other 500 tokens are undisputed.

Subject to the terms, honour the undisputed claims and preserve £500 pending a hearing. Paying all three claims in full would require £1,500. A separate guarantee could supply the extra £500. The issuer would still need to establish who ultimately bore the loss.

The [Financial Stability Board's recommendation 9](https://www.fsb.org/uploads/P170723-3.pdf#page=13) calls for a robust legal claim and timely redemption for users of global stablecoins. Inspect who actually owes what under the agreement. A directly held network coin without a redemption promise may have no comparable debtor. A trading platform may owe its customer something different from what the network recognises.

## When selling reserves creates the loss

Suppose all 1,000 holders have equal direct claims of £1. The reserve contains £200 available immediately and bills that pay £800 in a month. Assume the bills will pay in full but a hurried sale today yields only 80p per £1 due. Ignore interest and costs. The unusually large discount makes the consequences easy to see.

The first 500 claims arrive today. Paying £500 requires £300 beyond the cash. The issuer has to sell £300 ÷ 0.80 = £375 of the bills. That leaves £425 due next month for the remaining 500 claims.

| Response | What the first 500 receive today | What is left for the other 500 |
| --- | ---: | ---: |
| Sell just enough bills to pay the first group | £500 | £425 at maturity, or 85p each |
| Sell all bills today and share the proceeds equally | £420 | £420 today, or 84p each |
| Wait for maturity and pay everyone together | £0 | Both groups receive £500 each in a month |
| Borrow £300 until maturity at no cost | £500 | £800 less £300 repaid leaves £500 in a month |

The last row assumes a willing lender. A £6 fee leaves £494 for later holders unless the issuer or a separate buffer pays it. A limit on withdrawals can preserve the bills but deprive the shop of money needed now. A reserve of safe assets and a promise of immediate payment are compatible only if the timing also works.

## When waiting cannot help

Now suppose the bills themselves will pay only £640. Together with £200 cash the reserve is worth £840 even at maturity. Borrowing £300 to pay the first group leaves £340 for the other 500 after the loan is repaid. Late holders recover 68p each. Sharing the loss equally would yield 84p for everyone. An independent guarantee covering £160 could restore £1, provided it pays on time.

Ownership matters as much as valuation. A custodian may have pledged assets to someone else. The issuer could have other creditors with earlier claims. A reserve report for one date may omit tokens issued elsewhere or liabilities due tomorrow. Reconcile all issues and cancellations with assets available exclusively to holders, identify who has priority and verify actual small and large withdrawals under stress. A reserve that includes a claim on the issuer itself can disappear precisely when needed.

## Can overcollateralisation replace a cash reserve?

Suppose a borrower locks £150 of a traded asset and issues 100 tokens. A 40% fall leaves £90 of collateral. Selling then at a further 10% discount yields £81. The original surplus of £50 has become a shortfall of £19. If losses fall only on token holders, £81 supports 81p per token.

A rule could sell earlier or demand more collateral. Its effectiveness depends on how fast prices move, whether the quoted price is reliable and whether enough buyers can settle. If many positions use the same trigger, forced sales can depress the price that determines the next sale. A capital fund can absorb a loss if it holds independent assets. Requiring more collateral uses resources that could have financed something else.

## Can an adjustment rule hold the price on its own?

One design lets a holder exchange a token for £1 worth of a second coin created on demand. If that coin trades at £2, the issuer creates half a coin. At 20p it has to create five. A holder who can sell immediately has a reason to buy discounted tokens and redeem them. If prospective buyers doubt the future value of the second coin, each redemption can make the next one harder.

The [BIS account of TerraUSD and Luna](https://www.bis.org/publications/aer-2022/future-monetary-system) describes how this process broke down in May 2022. The promised exchange depended on buyers continuing to value newly issued Luna. An automatic rule for exchanging units could keep running while the ability to obtain dollars collapsed. A system supported by outside revenue or separately held reserves needs evaluating on the strength of those resources.

Another rule changes every holder's balance to influence the price per unit. If a person ends with 80 tokens worth £1 each after starting with 100 worth 80p, the quoted price has recovered. Their £100 bill still exceeds what they own by £20.

## What happened when a reserve bank failed?

In March 2023 [Circle reported $3.3 billion of USDC reserves at Silicon Valley Bank](https://www.circle.com/pressroom/3-3-billion-of-usdc-reserve-risk-removed-dollar-de-peg-closes), about 8% of its total. [The BIS and Bank of England's Project Pyxtrial report](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf#page=14) records the temporary departure from the dollar price. The US authorities protected uninsured deposits at the failed bank. The [FDIC subsequently adopted a special assessment](https://www.fdic.gov/news/fact-sheets/special-assessment-final-rule-11-07-23.pdf#page=1) to recover the associated insurance fund losses from the failures of Silicon Valley Bank and Signature Bank.

The deposit exposure was real. Treating the whole $3.3 billion as a realised loss would be wrong. A reserve-backed token inherited a bank risk and benefited from the response to that failure. Its recovery tells us little about a future case in which authorities allow large depositors to bear losses.

## Could another currency lose value as well?

Dai offered facilities that exchanged it at a fixed rate against USDC and other stablecoins. [Du, Sonawane and Watsky reconstruct the weekend of the bank failure](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html). As holders sought a way out of USDC, those facilities ran short of alternatives and Dai also traded below a dollar. The link ran through the terms of exchange, even though the second currency had no direct deposit at the failed bank.

Suppose a facility holds 100 units of a second coin available at one for one. Holders offer 140 units of the troubled coin. The first 100 can leave on the stated terms. The last 40 need another buyer or a replenished facility. The example isolates a limit on capacity. It cannot tell us the price of either currency in that episode. A fallback is only as independent as the reserves, trading facilities and operators it needs in a crisis.

## Can a fully backed token escape the charge?

Suppose 1,000 tokens promise £1 each on demand and the provider sets aside £1,000. Demurrage at 5% leaves £950 after a year. Cancel 50 tokens in proportion to customer balances and the remaining 950 are still backed at £1 each. Merely transferring 50 tokens to the treasury would leave all 1,000 claims outstanding against £950. Give the treasury either the £50 collected on the backing or the corresponding tokens with their backing intact. Taking another £50 for the same holding would charge twice.

Keeping all 1,000 tokens redeemable requires someone to supply £50. A subsidy from the provider can preserve full backing while leaving customers free to keep money indefinitely at no cost. Identify who pays, how long it can continue and whether it creates a privileged route around the [holding rule](../demurrage/which-balances-are-charged-and-who-pays.md#which-balances-should-the-rule-cover). If the reserve consists of another token, trace the claim to the final settlement asset.

A wallet promising immediate redemption of charged currency should segregate one accessible unit for each unit due. A fund that lends the backing or pledges it as stake must identify who waits or bears a loss. A high quoted market value cannot guarantee that the funds will be available on demand.

## When is a token suitable for ordinary bills?

For pay, rent and essential purchases, favour assets available when the bill is due, a clear claim for the end holder, independent loss protection and a tested exit through more than one provider. Compare the result with [a protected bank balance](protecting-everyday-payment-balances.md) on the same fees, hours and privacy terms. If only dealers can redeem, test how much they will buy on a bad day. Where a promise depends mainly on the resale of a related coin, people who cannot bear a loss need another way to be paid.
