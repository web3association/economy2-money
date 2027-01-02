---
description: "Separate the means of payment from the asset that finances the network and the rules a payment must follow."
---

# Network coins, tokens and programmable money

A **network coin** is a network's native unit. A **token** records a claim, right or unit on that network. People can pay for goods in familiar money while operators collect fees in another unit. Separate the currency people need from the asset used to finance the network.

## The payment currency and the fee

A customer can pay in a token worth £1 while the network charges fees in its own coin. The seller needs to know the proceeds after conversion, fees and delay. A service can buy the fee coin on the user's behalf. Holding it directly exposes the user to an extra price risk.

For bills in pounds, a [redeemable claim](stablecoins-backing-and-redemption.md) may work better than a volatile coin. A group that prices, earns and spends in its own unit may prefer direct payment. A basket spreads some price risk but can still move against the currency of a bill.

The network can charge for processing a transfer while the token issuer separately charges for holding the token. The two [treasuries](../demurrage/what-should-happen-to-the-proceeds.md#network-priorities) have different responsibilities. Wallets and contracts must allow for a holding charge to reduce a balance between transfers. If a token represents money already charged, [count that holding cost only once](stablecoins-backing-and-redemption.md#charges-on-the-backing-and-terms-for-users).

## Deposits in the network coin

A Web3 network could give operators a reason to hold its coin without waiting for a government to act. For example, a storage provider could lock 100 coins to take on a year's work. If it stops storing the files, a valid claim on the deposit can help pay a replacement. The locked coins still pay the ordinary holding charge, and the provider earns its pay for the work. Keep [one rate for every coin](../collateral-and-liquidity/reduced-demurrage-for-collateral-and-liquidity.md#one-rate-for-a-network-coin), because software can't tell a useful lock from one set up to pay less.

A country has more options because it can check who its residents are. One that uses the network for payments could ask them to keep a [small coin deposit alongside national money](../collateral-and-liquidity/public-service-deposits-and-currency-demand.md#national-money-and-the-network-coin). A fixed number of coins makes the cost of joining rise when the coin price rises. Compare that cost with paying operators directly from the national budget.

## Lending, exchange and security

Pounds can secure a lease priced in pounds. Network coins can secure a contract priced in coins. Either deposit can also back a [loan in the same asset](../collateral-and-liquidity/liquidity-for-lending-and-exchange.md#single-asset-lending-and-borrowing) or supply one side of a [token swap](../collateral-and-liquidity/liquidity-for-lending-and-exchange.md#token-exchange-liquidity).

A pool pairing pounds with the network coin helps users buy coins for fees and operators convert their earnings into pounds. A supplier can [pledge a share of that pool](../collateral-and-liquidity/liquidity-for-lending-and-exchange.md#security-from-a-pool) for the amount it can reliably pay out in time. The national authority can [lower the charge on the pounds](../collateral-and-liquidity/reduced-demurrage-for-collateral-and-liquidity.md#who-can-offer-a-reduction) and take more off for a longer commitment, which encourages providers to stay. It can also [approve other assets](../collateral-and-liquidity/reduced-demurrage-for-collateral-and-liquidity.md#token-swaps-on-national-and-web3-systems). The coins pay the network's ordinary rate.

## Staking, appreciation and demurrage

A network can offer a substantial return to owners who delegate validation. Deduct operating costs and penalties. Compare the owner's share of the supply before and after issuance. Then check voting power, including control exercised through pools. [Staking and secured borrowing](../saving-liquidity-and-interest/sources-of-low-risk-investment-returns.md#staking-and-lending-together) can combine a reward with access to spendable funds.

If 100 coins become 98 after a charge while the supply falls from 1,000 to 980, the owner still holds 10%. Reissuing all 20 coins to other people with the total restored to 1,000 reduces that owner's share to 9.8%, provided the owner receives none of the reissue. Appreciation can still increase the value of those 98 coins in other currencies.

Even if transaction fees cover every bill, owners who reinvest staking rewards can gain a growing share of the coins and votes. This can happen when the coin is needed only as security and customers pay in tokens. First reconsider rewards, access to staking and voting rules. Then calculate [the charge that would prevent a rising share](../demurrage/how-should-the-rate-be-set.md#network-coins) from the low-risk returns that remain, after allowing for switching.

Keep the charge in place even when ownership is stable, because new low-risk returns can appear. It can [pay operators, fund maintenance](../demurrage/what-should-happen-to-the-proceeds.md#network-priorities) and allow lower fees per transfer. Operators who lock coins to secure their work pay the same rate as everyone else. Check whether users can make more useful payments, what operators receive and how much demand for the coin remains.

## Interchangeable claims

Tokens are interchangeable for a bill if either discharges it on the same terms. Transferability alone says little about what a holder receives.

A warehouse receipt depends on quantity, quality, collection terms and prior pledges. A share of a building's sale proceeds may rank behind a mortgage and carry no right to rent or votes. [A pool](../alternative-systems-of-exchange/commitment-pooling.md) needs to preserve those distinctions. A common unit makes prices comparable. It cannot make the issuers equally reliable.

More shops attract customers and vice versa, especially where members make [regular purchases from one another](currencies-for-countries-local-communities-online-communities-and-games.md). Fragmented markets can make conversion costly.

## Programmable payments and programmable money

In a **programmable payment**, Bob tells a service to pay the mill on delivery. The mill can spend the proceeds freely. **Programmable money** carries restrictions such as expiry or approved uses to later holders. [The Bank of England distinguishes these two designs](https://www.bankofengland.co.uk/the-digital-pound/progress-update-digital-pound-design-phase).

A courier's scan could release payment for an empty parcel. An indefinite veto could delay payment for sound goods. Allow inspection, independent review and refunds proportionate to the sums involved. A refund after settlement is a new transfer. Reversing completed entries could affect money Bob has already spent.

Check eligibility for a discount at purchase. Restrictions inside the unit increase issuer control and spread the effects of software or data errors. Reserve them for conditions every custodian must enforce and that later holders understand.

## Failures across services

One token issuer can fail while the network continues to process payments in other currencies. A shared ledger outage can interrupt them all. Even with the ledger running, [shared reserves or redemption promises](stablecoins-backing-and-redemption.md#dependence-on-other-assets) can spread losses between issuers.

A bridge moving claims between networks must prevent two claims on the same reserve. If a network splits, the custodian needs a rule determining which history it recognises and a way for holders to dispute errors.

Keep transaction details private where possible. Check whether a person can switch providers, withdraw and appeal a freeze. Two wallets subject to the same block offer little independence.

A shared network has a stronger case where independent organisations need transferable claims and cannot agree on one administrator. A common payments service may be cheaper where the parties already trust an accountable operator. In either case establish [who can redeem](stablecoins-backing-and-redemption.md), who can change the rules and how people will pay during a [failure](what-happens-when-a-currency-fails.md).
