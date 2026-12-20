---
description: >-
  The recommended starting design for a network coin holding charge: rates,
  qualification rules, fees and rollout.
---

# Recommended demurrage implementation

Compare [the costs of fee funding, a holding charge and mixed funding](who-pays-under-holding-charges-and-transaction-fees.md) and weigh [the risks](risks-and-challenges.md) before choosing parameters. The design below is the recommended starting point, introduced through [a time-limited pilot](how-to-pilot-review-and-stop-a-holding-charge.md) so that its rates are tested before the network relies on them.

The recommended initial design is a fixed-supply network coin with a periodic percentage charge on balances. Collected coins are transferred to the network treasury and returned to circulation through node compensation and approved expenditure. Selected uses that directly support the network receive reduced rates.

This should be treated as an initial monetary design rather than a permanent configuration. Rates and incentives should begin conservatively and change only in response to sustained evidence.

<br>

## Core mechanism

Demurrage should be expressed as an annual percentage rate and accrue over time in smaller increments. The protocol may settle accrued charges periodically or when a balance is accessed, provided that both methods produce the same predictable economic result.

The charge should:

* Apply proportionately to the amount held and the time for which it is held
* Apply to balances in both wallets and smart contracts
* Follow the balance when coins are moved so that transfers between controlled addresses cannot reset accrued liability
* Use a public formula that wallets, applications and long-term contracts can calculate independently
* Preserve the fungibility of the coin by applying to balances rather than creating coins with different expiry dates

No organisation or address category should receive an automatic exemption. Any reduced rate should result from a verifiable network function rather than the identity of the holder or the type of account used.

<br>

## Treasury collection and initial supply

Collected coins should be transferred to the network treasury rather than burned. The treasury should spend them back into circulation, keeping the total coin supply initially fixed.

Treasury expenditure should be prioritised as follows:

1. Essential node operation and network security
2. Protocol maintenance, security reviews and shared infrastructure
3. Development and other ecosystem work
4. Wider public goods, if sufficient funding and legitimate governance exist

Node compensation should reflect measurable work and resources, such as availability, validation, storage and reliability. Demurrage income should not be redistributed to holders in proportion to their balances.

Funding should normally be released against milestones or observable contributions. If the treasury persistently collects more than it can allocate productively, the demurrage rate should be reconsidered rather than allowing a large inactive treasury balance to accumulate.

<br>

## Base and reduced rates

The protocol should establish:

* **Base rate** for ordinary wallet and contract balances
* **Reduced rates** for positions that provide defined network benefits

The initial qualifying uses should be limited to:

* Consensus staking
* Token exchange liquidity
* [Fully collateralised single-asset lending](stable-demand-incentives-and-network-effects/financial-liquidity-incentive-options.md#single-asset-lending-and-borrowing) of the network coin
* Network coins locked as collateral for a set period

Reduced rates should never be zero once the charge is running. Qualifying positions may also generate staking rewards, lending income or exchange fees; the combined outcome should not create a low-risk mechanism through which large holders can compound their ownership indefinitely.

The difference between the base and reduced rates should be meaningful but not so large that users are effectively compelled to enter financial protocols. A participant should remain able to retain a directly accessible balance and pay the base rate.

<br>

## How lent coins are charged

Lending hands coins from the lender to the borrower. There is still one set of coins, and the treasury charges them once, at the rate that applies wherever they are held. The lender bears the reduced rate through the loan, not as a second payment to the treasury.

The loan agreement records who owes what. The amount owed falls over time at the reduced rate, so lenders share the effect of demurrage but lose less than if they had left the coins idle. The network sets this rate as the starting point for each loan, and lenders and borrowers can agree different terms.

Suppose Alice lends Bob 1,000 coins for a year, and he locks coins of his own as collateral. The base rate is 5 per cent and the reduced rate is 3 per cent.

* **Bob owes Alice 970 coins.** The amount owed falls by 30 coins over the year.
* **Alice is better off lending.** Left idle, her coins would have fallen to 950.
* **The treasury collects up to 50 coins.** It charges Bob while he holds the borrowed coins, then whoever he pays. His locked collateral is charged separately.

Alice might be able to charge interest as well, but this is unlikely on a low-risk loan while more coins are offered than borrowed. Everyone holding coins has the same reason to lend them or put them to another productive use, so lenders compete for borrowers. A loan without full collateral, made outside the network's lending protocol, could still carry interest to [cover expected losses](../saving-liquidity-and-interest/what-makes-up-an-interest-rate.md#follow-the-80).

Each loan is matched to particular lenders' coins, and one lender's coins can be split between several borrowers. Coins still waiting to be borrowed are idle, so they pay the base rate. Suppose Alice and Carol each offer 1,000 coins and only Alice's are borrowed. Alice is owed 970 coins after a year, while Carol's fall to 950.

Borrowers are matched with the best terms first, then with whoever offered first. Carol can wait, offer better terms or move her coins to token exchange liquidity or another productive use. [Borrowing her own coins and offering them again](stable-demand-incentives-and-network-effects/financial-liquidity-incentive-options.md#single-asset-lending-and-borrowing) would gain her nothing, because the same 1,000 coins would still be waiting.

<br>

**What lenders can earn**

Losing less may be all a lender gains. The 970 coins Bob owes are a starting point, and competition can move it either way:

* **More coins offered than borrowed.** Lenders compete by accepting less back, such as 965 coins.
* **More borrowers than coins.** Borrowers compete by promising more back, such as 985. Once the amount owed passes 1,000, the lender is earning interest.

Borrowing can also offset the charge. Suppose Bob keeps 1,000 coins in a position at the reduced rate, which costs him 30 coins a year. He borrows 1,000 coins against it and spends them. Over the year his debt falls from 1,000 to 970 coins, so he gains back the 30 coins he lost on the position.

If many people want to do this, there may not be enough coins to borrow. To secure a loan, borrowers agree to owe more at the end of the year, such as 980 coins or 990. At 1,000 coins the debt no longer falls, so borrowing offsets nothing and this reason to borrow disappears. The closer the amount owed gets to 1,000, the less lenders lose.

This assumes the coin's purchasing power stays the same. If it rises by more than about 3 per cent over the year, Bob would have done better to keep his coins than to spend them now. When people expect that, fewer will borrow and lenders may have to accept less back. If purchasing power falls, borrowing becomes more attractive.

If lenders stop losing anything for long periods, large holders can avoid the charge by lending, and it does less to limit concentration.

A trial should track how many coins are offered, how many are borrowed and what lenders earn. If too few people offer to lend, the gap between the base and reduced rates may be too small. The network can widen it by raising the base rate, which also affects everyone who is not lending, or by lowering the reduced rate, though never to zero. Lowering the reduced rate only changes where loans start, so it has less effect once competition decides what borrowers owe. If many coins wait without being borrowed, the gap may be wider than it needs to be.

<br>

## Qualification rules

Eligibility should depend on the economic function performed rather than on depositing coins into a particular contract.

Qualifying rules should consider:

* The amount and duration of the commitment
* Whether the coins are genuinely available to other users
* Liquidity depth, or whether the coins have been borrowed, where relevant
* Withdrawal conditions and reliability
* Distribution across independent providers
* Resistance to artificial markets, transactions and self-dealing

Raw transaction volume or wallet counts should not independently determine eligibility because both can be manipulated.

Token exchange and single-asset lending reductions should initially be broadly comparable. This allows participants to choose according to the contribution and risk involved rather than directing activity towards whichever category receives the largest subsidy.

Where one position genuinely performs several qualifying functions—such as providing token exchange liquidity while also serving as contract collateral—those reductions can stack so that both productive uses are incentivised, subject to a published minimum charge that is never zero once the charge is running. Even with a non-zero charge, a stacked position can still cross a zero per cent net return if trading volume and fee rewards rise on an established, stable token pair. Temporary spikes are not a problem, but low-risk positions should not earn a zero or positive net return over prolonged periods; if sustained fees let a stable, low-risk pair compound passively without exposing holders to real risk of loss, governance should narrow the reduction for that category or raise the minimum charge.

Locking coins as collateral qualifies whatever the coins secure, because the network gains predictable demand either way. What matters is that they cannot be withdrawn before the agreed date.

Multi-asset lending, stablecoin issuance, collateralised debt positions, derivatives and synthetic assets may use the network coin, but should not initially receive protocol-level reductions. Additional categories should be introduced only when they demonstrate a direct, broadly shared and verifiable network benefit.

<br>

**Stacking locking with lending**

Lending lowers the rate on a holder's position, and locking that position as collateral lowers it further. The amount the borrower owes falls at the same rate as the position it is matched to.

Suppose Alice lends Bob 1,000 coins at a reduced rate of 3 per cent. After a year her position has fallen to 970 coins, and Bob owes 970. If she also locks the position and the rate drops to 2 per cent, it falls to 980 and Bob owes 980. He pays back 10 coins more, in return for coins that stay available to him for the whole year. Either way, the borrowed coins pay the base rate while they sit in his wallet.

Repeating the cycle does not add to the reduction. If Alice borrows against her position and lends those coins too, each new position comes with a matching debt that falls at the same rate, so she still ends the year with 980.

<br>

## Transaction fees

Demurrage income should provide the base funding for network operation. Transaction fees can still be used for resource allocation and spam prevention.

Fees should be set near the minimum required to prevent excessive resource consumption. They should not be expected to fund the entire operating budget. If another reliable and inclusive anti-spam mechanism becomes available, fees may be reduced further.

<br>

## Initial rate and rollout

Demurrage may be absent or minimal during genesis while the network attracts participants, establishes liquidity and develops qualifying uses.

A modest base rate should be introduced during the growth phase using:

* Advance notice
* A published implementation schedule
* Conservative initial base and reduced rates
* A defined maximum adjustment within each governance period
* Sufficient transition time for wallets, contracts and financial positions

As the network matures, the rate may be adjusted in relation to low-risk staking and lending returns. Because dispersion is an objective, passive or low-risk positions should not consistently provide a net return that increases their share of the coin supply.

Transitions should depend on network conditions rather than fixed dates. Relevant conditions include application use, liquidity, staking participation, node decentralisation, ownership distribution and the treasury's ability to use collected income effectively.

<br>

## Governance and adjustment

Rate changes should be infrequent, gradual and predictable.

The governance framework should specify:

* Who can propose and approve a change, and which changes are automated
* The indicators used to evaluate proposals
* The permitted range for the base and reduced rates
* The maximum size of an adjustment
* The required notice and implementation period
* A more demanding process for changing the permitted range itself

Founding entities may have limited authority during the earliest phase, but that authority should be transparent and transferred progressively to decentralised governance.

Published indicators should inform decisions rather than change rates automatically. Automatic adjustment should not be introduced until the network has reliable, manipulation-resistant data and sufficient operational evidence.

<br>

## Monitoring

The network should assess the implementation using longer-term trends in:

* Idle and active balances
* Coin ownership distribution
* Staking participation and concentration
* Exchange-liquidity depth, duration and distribution
* Lending supply and utilisation
* Use of the coin as contract collateral
* Node participation and operating costs
* Treasury income, expenditure and recipient concentration
* Optional demand for the coin
* Long-term appreciation and market volatility

No single measure should trigger a policy change. Adjustments should reflect sustained conditions across several indicators.

<br>

## Supply-policy review

The total supply should remain fixed initially. Persistent appreciation should first be evaluated against the effective demurrage rate and its effect on passive holding.

A modest and predictable expansionary policy should be considered only if appreciation persistently disrupts network-coin access, lending, liquidity or collateral use. Elastic supply should not be introduced unless its inputs and adjustment mechanisms are sufficiently reliable for a mission-critical protocol.

<br>

## Initial configuration

The initial recommended implementation therefore consists of:

* A fixed network-coin supply.
* An annualised demurrage rate that would be introduced when the genesis funding allocation is near depletion or when the ecosystem is showing signs of meaningful growth.
* Equal application of demurrage to wallet and smart-contract balances.
* Network coin taxes used as an income source for the ecosystem treasury.
* A base demurrage rate for ordinary balances and reduced but non-zero rates for staking, token exchange liquidity, single-asset lending and contract collateral use cases.
* Qualifying uses (such as token exchange liquidity or lending plus contract collateral) can stack reductions subject to a published minimum charge—never zero once the charge is running—reviewed over time so low-risk positions do not keep a zero or positive net return over prolonged periods without real risk of loss.
* Treasury that prioritises node operation costs and then it would help with funding essential network development and maintenance.
* Transaction fees would be minimised and only be used for the purpose of resource allocation and spam prevention.
* Demurrage rates would initially be very conservative and be governed through bounded, gradual and well communicated changes.
* Monitored data sources would be used to influence any demurrage rate, incentive mechanism or the supply policy related changes.

This configuration provides a practical starting point that can be implemented and evaluated without making the network's monetary system dependent on unnecessary complexity.
