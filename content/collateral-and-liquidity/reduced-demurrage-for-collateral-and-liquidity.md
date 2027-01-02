---
description: "How a national authority can reward people for locking money or supplying a trading pool without opening a way to avoid the charge."
---

# Reduced demurrage for collateral and liquidity

A lower **demurrage** rate can reward people who commit their money to a national currency. They could earn it by locking money for a set time or by supplying an approved trading pool. Lending needs no reduction, because a lender [already avoids the charge](#no-reduction-for-loans).

**Only a national authority can offer these reductions reliably.** It can check who qualifies, limit how much each person claims and withdraw a reduction from anyone who abuses it. An open network can't do that, so its coin should carry [one rate for everyone](#one-rate-for-a-network-coin).

**The rates here are examples, not recommendations.** They show how the reductions could work. [Experiments with different rates](../implementation-and-transition/how-should-monetary-dividends-and-demurrage-be-tested.md#the-size-of-each-reduction) would be needed to work out which ones make the most sense.

## Combining demurrage reductions

Maya keeps a [£500 public-service deposit](public-service-deposits-and-currency-demand.md). At 5% she pays £25 a year. In these examples she can pay less in two ways.

* **Locking.** Money she can't withdraw for six months is charged at 4%. Shorter locks earn a smaller reduction.
* **Supplying a pool.** Pounds in an approved trading pool earn a reduction of 0.2 percentage points. Locking them there earns both reductions.

| Use of £500 for a year | Annual rate | Cost to Maya |
| --- | ---: | ---: |
| Available to spend | 5% | £25 |
| Locked for six months at a time | 4% | £20 |
| Approved pool, available to withdraw | 4.8% | £24 |
| Approved pool, locked for six months at a time | 3.8% | £19 |

Here the reductions cover the first £500 each person commits. Anything above that pays the full 5%.

**Most people could use the lock.** Maya locks her deposit for six months at a time and lets it [secure her rent](money-as-collateral-for-contracts.md). She pays £20 a year, keeps the whole £500 in pounds and takes no risk on the price of another asset.

**The pool is an optional extra.** Maya could put the same pounds into a pool that pairs them with the network coin. She'd pay £19 and earn a share of the trading fees. She'd also need about £500 in coins and would share in any fall in their price. If a coin fell from £1 to 64p, [only £400 of her pounds would be left](liquidity-for-lending-and-exchange.md#security-from-a-pool), £100 short of her deposit. Everyone in the pool would fall short at the same moment. Starting with £625 on each side would still leave £500 in pounds after that fall.

## Who can offer a reduction

Any reduction tempts people to look as though they've earned it. Someone has to tell a real commitment from a staged one. A national authority, such as a central bank or a body it appoints, can take on that job.

* **Check who qualifies.** Confirm each person once, so opening ten accounts or registering ten companies earns nothing extra. Checking who someone is needn't involve recording what they buy.
* **Limit the amount.** With a £500 limit, someone who beat the rules for a lock would save £5 a year. That is hardly worth the trouble.
* **Approve the contract or pool.** Publish a small set of standard locks and check each trading pool before it earns anything.
* **Disqualify people and pools that break the rules.** Charge the full rate from then on and recover what they saved. Give reasons and let them appeal to [an independent reviewer](../choosing-a-monetary-system/how-should-people-hold-and-exchange-money-safely.md#responsibility-and-limits-on-power).

Each country decides this for its own currency and bears the cost of the tax it gives up. The rules apply whether the currency runs on a Web3 network or on a system of the country's own.

## Locks of different lengths

The longer people commit their money, the more predictable demand for the currency becomes. In a panic, people who have locked their money can't all withdraw at once. Here the reduction grows in step with the length of the lock and reaches one percentage point at six months.

| Length of each lock | Annual rate | Charge on £500 if renewed all year |
| --- | ---: | ---: |
| One week | 4.96% | £24.81 |
| One month | 4.83% | £24.17 |
| Three months | 4.5% | £22.50 |
| Six months or longer | 4% | £20 |

The authority could ask for a year before giving the full reduction. That would reward longer commitments but offer less to people who can only spare their money for a few months.

**Each lock follows a standard contract in the owner's name.** The contract sets the amount, the release date and what the money can be used for until then. The owner could let it [secure a tenancy](money-as-collateral-for-contracts.md#predictable-demand-for-the-currency), supply an approved pool or leave it untouched. They can't transfer the contract or promise the same pound to two people. If they could sell a claim on the locked money, they'd pay the lower rate and still be free to leave the currency the next day.

The lock has to hold. If any of the money leaves early, recalculate the charge on that sum using the rate for the time it was actually locked. A £120 rent claim two months into a six-month lock would cost Maya an extra 13p. Her landlord would still be paid straight away. Without this rule someone could act as their own landlord, lock money for six months and claim it back after a week.

## No reduction for loans

**Lending already saves the lender the whole charge.** Once Maya lends money, she no longer holds it. The borrower pays the charge until they spend it, then the person they paid does. The treasury still collects the full 5% and doesn't need to know about the loan.

The lender and borrower agree the interest, which can be below zero.

| What Maya does with £500 for a year | What she ends up with |
| --- | ---: |
| Keeps it available at 5% | £475 |
| Lends it at 0% | £500 |
| Lends it at −3% | £485 |

At −3% the borrower repays £15 less than they borrowed. Maya still ends up £10 better off than if she'd kept the money, before allowing for risk and costs. A reliable borrower with several offers can push the rate down further. Where lenders compete, the charge can therefore limit what they gain from safe loans. [Alice and Bob's loan](../a-simple-worked-example.md#what-demurrage-changes-for-alice) shows how two people might settle on a rate. The charge does less where another [low-risk investment](../demurrage/where-can-people-earn-a-low-risk-return-today.md) pays more or few lenders will take the risk.

The saving is the same whether or not the loan has security. A new business with nothing to pledge offers a saver as much relief from the charge as someone borrowing against savings. The lender still has to judge the risk. If useful loans remain hard to get, a [guarantee](../money-creation-banking-and-credit/collateral-guarantees-and-access-to-credit.md#responsibility-for-a-shortfall) or direct support through an approved lender can target them.

**Lending to yourself saves nothing.** If someone moves £1,000 from one of their accounts to another and calls it a loan, the £1,000 still pays £50. Repeating it doesn't help. They could spend the money, repay the loan from their wages and start again, but spending ends their charge with or without a loan and the wages pay 5% until they are spent.

Any extra reward for a loan would create a way to avoid the charge.

* **A payment for each loan.** Suppose the treasury paid £20 for every £1,000 lent. Someone could lend the same £1,000 to themselves ten times and collect £200 against a £50 charge. Users of two Web3 lending services [earned rewards in a similar way](../implementation-and-transition/how-should-monetary-dividends-and-demurrage-be-tested.md#the-extra-service-from-a-discount).
* **A lower rate on money pledged for a loan.** Someone with £1,000 could borrow £500 from themselves, pledge the other £500 at 4% and pay £45 instead of £50. They could repay themselves and withdraw the money whenever they liked. Even an honest loan hands back the spending power that a lock takes away. The pledge therefore pays the full 5%.
* **Loans that can be spent.** Claims people can spend or withdraw on demand work like [a payment account](../demurrage/which-balances-are-charged-and-who-pays.md#claims-available-on-demand). If they counted as loans, people could pay one another with them and only the small reserve behind them would bear the full charge. The same goes for the money backing a stablecoin.

A loan doesn't count towards the lender's public-service deposit either. Only [the person holding the money](liquidity-for-lending-and-exchange.md#whose-deposit-the-money-counts-towards) can count it.

## The charge during a loan

Suppose [Dan's loan](liquidity-for-lending-and-exchange.md#single-asset-lending-and-borrowing) runs for a year. He pledges £550 of savings and the garage keeps its payment. Both pay the tax separately.

| Balance | Who pays | Annual tax |
| --- | --- | ---: |
| Dan's £550 of pledged savings | Dan at 5% | £27.50 |
| £500 Dan paid the garage | Garage at 5% | £25 |

The treasury collects £52.50 on £1,050. Dan would pay the same £27.50 without the loan. His pledge counts towards his own deposit. Maya pays no tax on the £500 she lent, and Dan owes her that sum plus or minus the interest they agreed.

## Token swaps on national and Web3 systems

Where a national currency runs on a Web3 network, start the pool reduction with one pair: **the currency and the network coin**. Users can buy coins to pay network fees. Operators can sell coins to cover bills in pounds. Other tokens can still trade through the coin. A [share of the pool](liquidity-for-lending-and-exchange.md#security-from-a-pool) may also secure rent if the landlord can collect in time.

**The monetary authority, such as a central bank, can decide which other assets qualify.** It could approve any [fungible asset](../resources/glossary.md) that helps people trade, such as another country's currency or a widely traded token.

Two countries could each approve a pool that pairs their currencies directly, such as pounds and euros. Each would lower the charge on its own currency alone. Trading through a shared coin needs far fewer pools. Linking 50 currencies takes 50 pools through the coin or 1,225 if every pair has its own. Each trade through the coin takes two swaps, so busy pairs may still justify a pool of their own.

Without approval the reduction would be easy to abuse. Someone could create a token, keep the whole supply and pair it with their pounds. Nobody else could trade, so they would pay less without helping anyone or risking a loss. Approve an asset only if no single owner can control its supply and independent buyers and sellers set its price.

Approval can raise demand for an asset, so its issuer and holders will want it on the list. Publish the criteria, give reasons for each decision and keep the choice [independent of those who would gain](../choosing-a-monetary-system/how-should-people-hold-and-exchange-money-safely.md#responsibility-and-limits-on-power). If an asset no longer meets them, remove it. Honour the reduction until existing locks end for people who kept to the rules.

**Count only the funds traders can use at the market price.** Some exchanges let providers choose a price range, and [funds outside it stay inactive](https://developers.uniswap.org/docs/get-started/concepts/liquidity-providers/concentrated-liquidity). Someone could pick a range far from the market price or set a fee so high that nobody trades. Approve the pool and its fee as well as the asset, and measure the funds available over time.

**Apply the national reduction to the pounds alone.** The coins beside them pay the network's ordinary rate. This keeps the reward independent of the price someone quotes for a token.

Providers free to leave at any moment might withdraw just when traders need the money. That is why most of the saving comes from the lock. Six months at 4.8% costs £12 on £500. At 3.8% the same period costs £9.50, so Maya saves £2.50 by committing for the full term. Traders can still swap throughout. Staggering release dates can help keep funds available and [limit price swings during large sales](liquidity-for-lending-and-exchange.md#token-exchange-liquidity).

## One rate for a network coin

Anyone can join an open network and create as many wallets as they like. Nobody approves them and nobody can disqualify them. Software can check how long a coin stays locked or which pool it sits in, but it can't tell why. **A network should therefore charge every coin the same rate.** Each reduction it might offer can be copied cheaply by someone who gives nothing in return.

* **Locked coins can be sold.** Suppose a network charged 5% and took a point off for locking. A service could lock £10 million of coins for its customers, free some of them each week and give customers a token to trade instead. They'd pay the lower rate and could still sell whenever they liked. Saving £100,000 a year would pay for running the service. Once most people used it, the full rate would fall on those who hadn't heard of it.
* **Pools can be staged.** Someone could create a token, pair it with their coins and be the only person trading. Software can't tell a useful token from a worthless one.
* **Balances can be split or shared.** A reward for holding a set number of coins can be met by dividing coins between wallets or renting them from someone else.

The network has simpler ways to give its coin steady demand. Users can pay fees in it, operators can lock coins as security for their work and trading pools can earn fees. If people need more reason to hold it, the network can lower the rate for everyone.

A country has the checks a network lacks. It can [ask residents to keep a few coins](public-service-deposits-and-currency-demand.md#national-money-and-the-network-coin) alongside their pounds and lower the charge on pounds that are paired with the coin in an approved pool. Both support the coin without changing the network's own rules.

## The value of a discount

**Collecting less tax is worthwhile when the money does more good in use.** Maya's public-service deposit earns no reduction by itself. She keeps it in return for services. If she locks it to secure her rent, she doesn't have to find a second £500. That can be worth more to her and her landlord than the £5 of tax given up.

Locking £500 for six months at a time saves Maya £5 a year, which the treasury gives up in return for steadier demand. That buys less if she leaves the money untouched or would have kept it in place anyway. A small reduction and a limit per person contain the cost. If 50 million people each locked £500, the treasury would give up £250 million a year. In the UK, [each 1% of the charge](../demurrage/what-should-happen-to-the-proceeds.md#how-much-could-a-national-charge-raise) could raise roughly £23 billion to £32 billion. Compare the [revenue given up](../demurrage/what-should-happen-to-the-proceeds.md#replacing-a-tax-on-work) with [paying for the service directly](../implementation-and-transition/how-should-monetary-dividends-and-demurrage-be-tested.md#the-extra-service-from-a-discount).

After temporary token rewards ended, [two of five Uniswap pools](https://gov.uniswap.org/t/uniswap-liquidity-mining-analysis/21416) showed clear gains in both the value deposited and trading volume relative to similar pools. The short follow-up leaves open how long those gains lasted.

On [Uniswap v3](https://www.bis.org/publ/work1227.htm), a few specialist providers supplied much of the liquidity. Without a limit per person, the largest providers could receive most of the tax saving even if they commit no extra money. Check who benefits and [what price traders get](liquidity-for-lending-and-exchange.md#token-exchange-liquidity) when a large provider leaves or a reward ends.

## Low-risk returns

A few owners can accumulate a growing share of the money by continually reinvesting low-risk returns. Suppose the reductions had no limit. An owner earning 5% a year after costs and paying 3.8% in demurrage could reinvest 1.2%. With a fixed supply, a 10% share grows to about 12.7% in 20 years.

**Keep the rate after all discounts above the low-risk return an owner can repeatedly earn on that balance.** Matching the return cancels the gain. A small margin allows for uncertainty. Even a 4% return would make the 3.8% combined rate too low. A £500 limit adds a second safeguard, because a large owner pays the full rate on nearly everything.

A lender pays no charge on money they've lent, so the charge can't cancel their return directly. It works there by [lowering the interest they'll accept](#no-reduction-for-loans).

If the money supply grows by 2% a year to [keep prices stable](../choosing-a-monetary-system/how-should-the-supply-and-purchasing-power-of-money-be-managed.md#changing-the-supply) and others receive the new money, the 10% share above falls to about 8.5% instead. If the issuer keeps creating money to reduce the owner's share, spending could grow faster than producers can supply goods and services. That risks [persistent inflation](../prices-debt-and-monetary-stability/what-causes-inflation.md#increases-in-spending).

Prefer demurrage for limiting accumulation on these balances. If the charge drives people into other currencies and the standard rate needs to fall, narrow the discounts or change the underlying reward to preserve the margin. [Review the minimum rate](../demurrage/how-should-the-rate-be-set.md#the-lowest-rate-an-owner-can-obtain) as yields change or adjust it automatically within published limits.
