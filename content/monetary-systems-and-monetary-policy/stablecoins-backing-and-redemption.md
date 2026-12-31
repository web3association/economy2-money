---
description: "How a token can lose its promised value even with enough assets to cover every holder at maturity."
---

# Stablecoins, backing and redemption

A **stablecoin** aims to track a reference value. A token trading near £1 and a right to receive £1 on demand are different things. Check who may redeem, at what cost and how quickly.

## Reserves and redemption

Suppose a shop needs £500 today. A customer wants to pay in tokens.

The customer pays £500 into the issuer's reserve and receives 500 tokens. Paying the shop transfers the tokens. The reserve stays put until someone redeems.

![At issue a customer pays £500 into reserves. At the till 500 tokens pass to the shop while reserves stay put. At redemption the tokens are cancelled and the shop receives £500 if the issuer can pay.](../../assets/images/token-redemption.svg)

Check whose terms apply. [Circle's USDC terms for holders outside the European Economic Area](https://www.circle.com/legal/usdc-terms) require a Circle Mint account in good standing for direct redemption with Circle. Within the area, [Circle France describes a separate route for retail holders](https://www.circle.com/legal/mica-redemption-policy) using a request form, eligibility and identity checks and a bank account in the area. A shop redeeming business receipts cannot assume it qualifies as a retail holder. A secondary market price reflects what a buyer will pay now. It can move even when the issuer's formal promise is unchanged. That weakens the **singleness of money**, the expectation that every payment in the same currency trades reliably at face value across the economy.

An issuer earning 4% on reserve bills while paying holders nothing keeps the income before costs. Falling yields can encourage a search for riskier assets.

The [Financial Stability Board's recommendation 9](https://www.fsb.org/uploads/P170723-3.pdf#page=13) calls for a robust legal claim and timely redemption for users of global stablecoins. Inspect who actually owes what under the agreement. A directly held network coin without a redemption promise may have no comparable debtor. A trading platform may owe its customer something different from what the network recognises.

## Illiquidity and insolvency

The issuer owes 1,000 holders £1 each. It has £200 cash and bills paying £800 in a month. Paying 500 claims today means raising £300. At a sale price of 80p per £1 due, that takes £375 of bills, leaving £425 for the remaining 500 holders.

Waiting a month preserves full repayment if the bills pay in full. Borrowing £300 until maturity gets the first group paid today, but any fees must come from somewhere.

If the bills pay only £640 at maturity, total assets are £840. Borrow £300 to pay early holders in full and £340 remains after repayment, or 68p per later token. Sharing the loss yields 84p each. A timely £160 guarantee could restore full payment.

Check prior pledges, creditor priority and tokens issued elsewhere. Reconcile all outstanding claims to assets reserved for holders. A claim on the issuer itself can fail just when needed.

A 40% fall turns £150 of collateral behind 100 tokens into £90. Selling at a further 10% discount yields £81, or 81p each. Calling for extra security or selling earlier helps only if prices, buyers and timing allow it.

## Dependence on other assets

An issuer promising £1 of a second coin per token must create half a coin at £2 or five at 20p. If holders sell immediately, each redemption can depress the price and force a larger issue next time.

The [BIS account of TerraUSD and Luna](https://www.bis.org/publications/aer-2022/future-monetary-system) describes how this process broke down in May 2022. The promised exchange depended on buyers continuing to value newly issued Luna. An automatic rule for exchanging units could keep running while the ability to obtain dollars collapsed. A system supported by outside revenue or separately held reserves needs evaluating on the strength of those resources.

In March 2023 [Circle reported $3.3 billion of USDC reserves at Silicon Valley Bank](https://www.circle.com/pressroom/3-3-billion-of-usdc-reserve-risk-removed-dollar-de-peg-closes), about 8% of its total. [The BIS and Bank of England's Project Pyxtrial report](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf#page=14) records the temporary departure from the dollar price. The US authorities protected uninsured deposits at the failed bank. The [FDIC subsequently adopted a special assessment](https://www.fdic.gov/news/fact-sheets/special-assessment-final-rule-11-07-23.pdf#page=1) to recover the associated insurance fund losses from the failures of Silicon Valley Bank and Signature Bank.

The deposit exposure was real. Treating the whole $3.3 billion as a realised loss would be wrong. A reserve-backed token inherited a bank risk and benefited from the response to that failure. Its recovery tells us little about a future case in which authorities allow large depositors to bear losses.

Dai offered facilities that exchanged it at a fixed rate against USDC and other stablecoins. [Du, Sonawane and Watsky reconstruct the weekend of the bank failure](https://www.federalreserve.gov/econres/notes/feds-notes/in-the-shadow-of-bank-run-lessons-from-the-silicon-valley-bank-failure-and-its-impact-on-stablecoins-20251217.html). As holders sought a way out of USDC, those facilities ran short of alternatives and Dai also traded below a dollar. The link ran through the terms of exchange, even though the second currency had no direct deposit at the failed bank.

A trader may [pledge a share of a pool](../collateral-and-liquidity/liquidity-for-lending-and-exchange.md#security-from-a-pool) that holds redeemable tokens. That share gives the trader rights over the assets left in the pool. It gives no additional right to the issuer's reserves. If the issuer has already promised those reserves to a lender, check who can draw first and what remains for redemption.

## Charges on the backing and terms for users

A 5% charge on £1,000 of backing leaves £950. Cancelling 50 of 1,000 tokens proportionately preserves £1 backing per remaining token. Transferring 50 to the treasury instead leaves 1,000 claims against £950.

Give the treasury the £50 from the backing or the corresponding tokens with backing intact. Charging both counts the same holding twice. If the provider contributes £50 to keep all tokens redeemable, who funds this exception to the [holding rule](../demurrage/which-balances-are-charged-and-who-pays.md#cash-and-other-ways-to-switch)?

Trace each token to the settlement asset. Lending or pledging the reserve can force holders to wait even when its quoted value covers every token.

For pay, rent and essential purchases, favour assets available when the bill is due, a clear claim for the end holder, independent loss protection and a tested exit through more than one provider. Compare the result with [a protected bank balance](protecting-everyday-payment-balances.md) on the same fees, hours and privacy terms. If only dealers can redeem, test how much they will buy on a bad day. Where a promise depends mainly on the resale of a related coin, people who cannot bear a loss need another way to be paid.
