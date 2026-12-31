---
description: "A deposit can finance a loan or help someone exchange tokens while it continues to secure a contract."
---

# Liquidity for lending and exchange

**Liquidity** means being able to get money when it is needed. A loan can cover a bill before savings become available. A trading pool lets someone exchange coins for the currency a supplier accepts.

Maya already uses her [£500 public-service deposit](public-service-deposits-and-currency-demand.md) to [secure her rent](money-as-collateral-for-contracts.md). She could also lend it or supply a trading pool if her landlord agrees and can still collect on time.

## Single-asset lending and borrowing

Dan needs £500 to repair his van. He cannot withdraw his £550 of savings until next year. As with a [loan against a savings certificate](https://www.circlefcu.org/share-secured-loans), he can pledge them. Suppose the provider can draw on them early to settle the loan. Ignore interest and fees.

In a **single-asset loan**, Dan borrows pounds against pounds. He could also borrow network coins against the same coin. The loan is **fully collateralised** while the lender can recover everything due from the pledge.

1. Dan locks £550. The provider reserves £500 for repayment and £50 for possible costs.
2. Maya lends £500 to Dan, who pays the garage. Her right to repayment now secures her rent.
3. Maya's right to repayment counts towards her £500 minimum. Dan's pledge counts towards his. Under this proposal, both qualify for public services and the provider collects [one holding charge](reduced-demurrage-for-collateral-and-liquidity.md#the-charge-during-a-loan) on the £500 backing the loan.

![Maya lends £500 to Dan, who pays the garage. Dan locks £500 to cover repayment and sets aside a separate £50 for costs.](../../assets/images/van-loan-and-deposit.svg)

When Dan repays, the provider releases his savings. If he defaults on the full £500, the provider takes that sum from his savings to restore Maya's deposit. Dan keeps £50 before costs.

Dan can use his van again. Borrowing against savings he could already spend would give him no extra spending power.

## A rent claim during the loan

Suppose Maya owes £120 in rent. The provider pays her landlord from Dan's locked savings. This settles her rent and repays £120 of his loan early. **Dan now owes £380.** Of the £430 still locked, £380 secures his debt and £50 remains set aside for costs.

Each is now £120 short of the £500 minimum.

* **Dan** can put £120 of his own money into his account straight away. He keeps his eligibility even if Maya takes longer to restore hers.
* **Maya** remains responsible for adding £120 to her own account. Her deposit then consists of £120 in cash and the £380 Dan owes her.

![Dan and Maya each add £120 to reach £500. The same £380 backs both commitments, so the two deposits tie up £620 in qualifying money.](../../assets/images/after-a-rent-claim.svg)

Allow each person time to restore their balance, for example 30 days before suspending a non-essential benefit. Allow longer in hardship. Paying the missing tax alone would do nothing to restore demand for pounds.

**The two deposits tie up £620 in qualifying money.** Count the £380 backing the loan once and add the two £120 payments. A country requiring £1,000 of separate backing would need another £380.

## Eligibility for a lending discount

Limit the [lending discount](reduced-demurrage-for-collateral-and-liquidity.md#qualifying-commitments) to loans fully secured in the same asset. If Dan pledged tokens worth £500 today, a 20% fall in their price would leave only £400 to cover a £500 debt.

With pounds on both sides, the provider can count the pounds directly. It still needs to allow for earlier claims, interest and fees. If it cannot pay the landlord on time, Maya needs separate cover.

## Token exchange liquidity

Maya could instead supply pounds and network coins to a trading pool. Users can buy coins for network fees and operators can sell coins to pay bills in pounds. Maya earns a share of the trading fees.

A mill needs £950 for wages. It sells 1,000 coins into a pool holding 20,000 coins and 20,000 tokens worth £1 each. Each sale costs £3.

| Sale of 1,000 coins | Pounds available after fees |
| --- | ---: |
| First sale | £949.38 |
| Second sale with no intervening trades | £862.80 |
| First sale if providers had withdrawn half of both assets | £906.09 |

The first sale falls 62p short. A dealer offering £960 would cover wages. If providers withdraw half the liquidity before the sale, the same order moves the price further and the shortfall grows to £43.91.

Under a simplified [constant product rule](https://developers.uniswap.org/docs/get-started/concepts/how-uniswap-works), the two balances always multiply to 400 million in the original pool. After the first sale, the pool has 21,000 coins and 400 million ÷ 21,000 = 19,047.62 tokens. The mill receives 952.38 tokens, worth £949.38 after the fee.

## Security from a pool

Suppose Maya supplies £500 and 500 network coins worth £1 each. She could pledge her £1,000 share of the pool to secure £500 of rent. A busy market makes it easier to exchange the coins for pounds when a claim falls due.

As people trade, the mix of assets changes. In this example the pounds and coins in Maya's share have equal market values. Under the same constant product rule, the number of pounds multiplied by the number of coins stays at 500 × 500 = 250,000. Ignore fees for now.

![Maya's £1,000 share is worth £800 if a network coin falls to 64p and £1,200 if it rises to £1.44. At each price half the value is in pounds and half in coins.](../../assets/images/pounds-and-network-coins.svg)

At 64p, Maya's share contains £400 and 625 coins worth £400. Holding the original assets separately would have left her £820. The £20 shortfall is called **impermanent loss**. At £1.44 her share is worth £1,200, again £20 less than the £1,220 she would have held separately.

A £500 rent claim stays at £500 even if the pound buys less. Either position could cover it if Maya can sell enough coins in time. At 64p a £1,000 claim would leave a £200 shortfall even before fees or any further price fall caused by the sale.

Agree a lower collateral value that allows for price falls, selling costs and earlier claims. Require extra cover if the margin runs low.

For her [public-service deposit](public-service-deposits-and-currency-demand.md#national-money-and-the-network-coin), only the £400 in pounds counts towards Maya's national minimum at 64p. She needs another £100. The coins may qualify separately for the network deposit.

A [six-month lock](reduced-demurrage-for-collateral-and-liquidity.md#six-month-commitments) prevents Maya from withdrawing at will. A valid rent claim must still be payable on time. A replacement provider could buy her share and take over the remaining term. Without a reliable way to pay early, arrange separate cover.
