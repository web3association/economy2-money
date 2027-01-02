---
description: "Savings can secure a loan, and money in a trading pool can help people exchange currencies while it also secures a contract."
---

# Liquidity for lending and exchange

**Liquidity** means being able to get money when it is needed. A loan can cover a bill before savings become available. A trading pool lets someone exchange coins for the currency a supplier accepts.

Maya already uses her [£500 public-service deposit](public-service-deposits-and-currency-demand.md) to [secure her rent](money-as-collateral-for-contracts.md). She could also supply a trading pool with it if her landlord agrees and can still collect on time. She can lend anything she has above that deposit.

## Single-asset lending and borrowing

Dan needs £500 to repair his van. He cannot withdraw his £550 of savings until next year. As with a [loan against a savings certificate](https://www.circlefcu.org/share-secured-loans), he can pledge them. Suppose the provider can draw on them early to settle the loan. Ignore interest, fees and the [holding charge](reduced-demurrage-for-collateral-and-liquidity.md#the-charge-during-a-loan) for now.

In a **single-asset loan**, Dan borrows pounds against pounds. He could also borrow network coins against the same coin. The loan is **fully collateralised** while the lender can recover everything due from the pledge.

1. Dan pledges £550. The provider reserves £500 for repayment and £50 for possible costs.
2. Maya has saved another £500 on top of her deposit. She lends it to Dan, who pays the garage.
3. Dan's pledge counts towards his own £500 minimum. Maya's loan doesn't count towards hers, so she keeps her deposit in place.

![Maya lends £500 of spare savings to Dan, who pays the garage. Dan pledges £500 to cover repayment, which also counts as his deposit, and sets aside a separate £50 for costs.](../../assets/images/van-loan-and-deposit.svg)

When Dan repays, the provider releases his savings. If he defaults on the full £500, the provider uses them to repay Maya. Dan keeps £50 before costs and has time to rebuild his deposit.

Dan can use his van again. Borrowing against savings he could already spend would give him no extra spending power.

Other assets give weaker cover. If Dan pledged tokens worth £500 today, a 20% fall in their price would leave only £400 to cover a £500 debt. With pounds on both sides, the provider can count the pounds directly. It still needs to allow for interest and fees.

Without any savings to pledge, Dan could still ask for a loan. Maya would face a bigger risk of losing the money, but her own deposit would be safe because she lends only what she has above it.

## Whose deposit the money counts towards

**Each pound counts towards one person's deposit: the person who holds it.** It can be available to spend, locked, in a trading pool or pledged to a lender. A loan is a promise of money later, so it doesn't count for the lender, however well it is secured.

Counting the loan for Maya as well would cause two problems.

* **Less money than there seems to be.** Maya and Dan could each show a £500 deposit with only £500 behind the two of them. Four friends could pass the same £500 along as loans and each claim to hold the minimum. The treasury would collect £25 in place of £100.
* **One person's missed payment would affect another.** Suppose Maya's claim on Dan also secured her rent and she fell £120 behind. Her landlord would be paid out of Dan's savings. His pledge would drop to £380, below his own minimum, even though he had paid every bill.

When each person keeps their own £500, Maya's landlord takes the £120 [from her deposit](money-as-collateral-for-contracts.md#locking-the-deposit). Dan's savings and his loan stay as they were.

**Each pound can back one promise at a time.** The £500 Dan pledged to Maya can't also secure his rent. Any savings he hasn't promised can.

**People can borrow a deposit.** Someone without savings could borrow £500 and pledge the same £500 to the lender. They hold the money and pay the charge on it, so it supports demand for the currency and can count towards their minimum. It gives them nothing extra to spend or to offer a landlord, because all of it is already promised.

If a deposit is £500 per person, almost all of a country's money stays free to lend. For 50 million people the deposits come to £25 billion. That is less than 1% of the [£3.25 trillion held in UK accounts and cash](../demurrage/what-should-happen-to-the-proceeds.md#how-much-could-a-national-charge-raise).

## Token exchange liquidity

Maya could supply pounds and network coins to a trading pool. Users can buy coins for network fees and operators can sell coins to pay bills in pounds. Maya earns a share of the trading fees.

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

For her [public-service deposit](public-service-deposits-and-currency-demand.md#national-money-and-the-network-coin), only the £400 in pounds counts towards Maya's national minimum at 64p. She needs another £100. Everyone else in the pool is short at the same time, so give people time to top up. Someone who starts with £625 on each side still has £500 in pounds after that fall. The coins may qualify separately for the network deposit.

A [six-month lock](reduced-demurrage-for-collateral-and-liquidity.md#locks-of-different-lengths) prevents Maya from withdrawing at will. A valid rent claim must still be payable on time. A replacement provider could buy her share and take over the remaining term. Without a reliable way to pay early, arrange separate cover.
