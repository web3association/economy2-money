---
description: >-
  Worked numerical comparisons showing how network costs fall on different users
  under transaction fees, holding charges and mixed funding.
---

# Who pays under holding charges and transaction fees?

Suppose a network needs £10,000 for one year of operator costs. It processes 100,000 transactions, the annual average balance subject to the standard charge is one million coins, and one coin buys £1. Hold those assumptions fixed for the first comparison. The options below all meet the same budget before collection costs.

<br>

## Three ways to raise the same amount

* **Usage fees.** A fee of 0.10 coin per transaction raises 10,000 coins. Someone who never transacts pays nothing. Revenue falls when activity falls.
* **Holding charge.** A 1% annual charge on one million coins raises 10,000 coins. A holder pays for time and balance even during a quiet month. A network might still need a congestion fee to allocate scarce capacity.
* **Mixed funding.** A 0.5% annual charge raises 5,000 coins. A fee of 0.05 coin on each of 100,000 transactions supplies the other 5,000. The network takes some risk on both balances and activity.

<br>

## Who pays?

An occasional holder averaging 100 coins and making two transactions pays 0.20 coin under fees, 1 coin under the holding charge or 0.60 coin under mixed funding. A frequent user averaging 20 coins and making 200 transactions pays 20, 0.20 or 10.10 coins respectively.

A bakery averaging 2,000 coins for wages and ingredients and making 50 transactions pays 5, 20 or 12.50 coins. A balance can look idle on the ledger while it serves as next week's payroll. The operator receives 10,000 coins under each baseline design. Its ability to pay bills depends on what those coins buy when spent.

<br>

## Follow Alice's money through Bob's bakery

The [introductory example](../introduction/a-simple-worked-example.md) uses larger rates to make the cash flows easy to see. Assume one coin is worth £1 throughout the year, charges settle once on the opening balance, and there are no fees. Alice needs to decide what to do with 1,000 coins.

* **Keep an emergency reserve.** At 5% a year the treasury collects 50 coins. Alice ends with 950 immediately available coins. She may prefer access to the money over the risks of lending.
* **Lend for the oven.** At 2% interest, Bob owes 1,020 coins at year end. If he repays in full, Alice receives 1,020 and pays the reduced charge of 30 coins on her 1,000-coin lending position. She ends with 990. Bob pays 20 coins for credit, and the treasury receives 30. If only 900 coins are recovered and the same charge is due, Alice ends with 870. This example assumes she bears the loss and no guarantor covers it.
* **Switch to another asset.** Alice can exchange her coins for an uncharged asset. She bears its price and conversion risks. The buyer now holds the coins. A sale alone leaves the aggregate charge unchanged if the buyer pays the same rate.

<br>

## When assumptions change

If half the one million coins move from the 1% band into positions charged at 0.2%, receipts fall to 6,000 coins: 5,000 from the standard band and 1,000 from the reduced band. At £1 per coin the treasury is £4,000 short. A move to an exempt band would leave receipts of only £5,000. Moving to another wallet at the same rate changes neither total.

If the price instead halves to £0.50 with the original rate bands, 10,000 coins cover only £5,000 of operator costs. With both the reduced-rate shift and the price fall, 6,000 coins buy £3,000. Conversely, if transaction volume halves at the original price, the fee-only design raises £5,000 and the mixed design raises £7,500 with unchanged balances. Predictable transaction volume favours fee funding. A dependable chargeable balance favours a holding charge. Mixed funding can cushion a fall in one source, at the cost of charging users in two ways.

<br>

## Explore other rates and ownership outcomes

The first spreadsheet compares fee arrangements with annual holding charges of 0.1% and 1%. These are sensitivity cases. On one million coins at £1, they yield £1,000 and £10,000 respectively before reductions. The 5% example above illustrates a household decision. None of the three rates is an estimate of what a network can sustain.

{% embed url="https://docs.google.com/spreadsheets/d/18uxCbSpag4xotIpxdNlbZk4fKwn_1rIwg65Pod3__xs/edit?gid=0#gid=0" %}

<br>

**Key takeaways**

* **Fee-only funding puts the cost on active users.** People who hold the coin idle pay nothing towards the network, while those who use it pay every fee. Above, the frequent user pays 20 coins under fees but 0.20 under a holding charge. Raising fees to fund a treasury makes this worse and gives active users a reason to move to cheaper networks. The bakery shows the exception: a business holding working balances pays more under a holding charge, which is why reduced rates and qualification rules matter.
* **Fees can be low under either design, but income is steadier under a holding charge.** If operators are paid a fixed amount for their work, both designs can cut fees once that cost is covered. A fee-funded network has to forecast transaction volume and usually keeps a buffer so operators are always paid, and a fall in volume or price cuts their income. A holding charge does not depend on volume, so it gives operators more reliable income, although it still depends on the coin's price.
* **A holding charge needs lasting demand to sustain it.** Open-source networks can be copied and run with a lower charge once development costs fall. A network that wants to keep its charge above the bare cost of operation needs incentives for productive use, or network effects strong enough that users stay.

<br>

The second spreadsheet varies investment returns and appreciation. Read its outputs in three units: coins held, market value in the pricing currency and percentage of the total supply. Compare the assumed investment yield with the charge and allow for timing differences between earnings and collection. Neither spreadsheet observes how holders would respond in practice.

{% embed url="https://docs.google.com/spreadsheets/d/1M6G4NXRzf_ECmqUrcjCrB5RITkoSHTgsB55l8L3w6ZY/edit?usp=sharing" %}

<br>

**Key takeaways**

* **Coins disperse when the charge is above the yield holders can earn.** Most holders then gradually own fewer coins, which spreads ownership more widely, prevents it concentrating and strengthens the network's decentralisation and security. Because the coin's price may rise, owning fewer coins does not necessarily mean a holder loses purchasing power.
* **Some holders can still increase their share for a time.** A few may earn more than the charge from well-chosen liquidity positions. This is not a concern for concentration, because those returns come from taking real risk and supplying markets that have genuine demand.
* **Price appreciation makes it harder for large holders to keep their share.** As the price rises, buying back the coins taken by the charge costs more. A small holder can top up easily, but a large holder needs ever-larger purchases. This is where the charge matters most: it stops large holders increasing their position indefinitely.
* **Rapid appreciation may call for a supply increase.** If simply holding the coin pays better than supplying liquidity, the coin becomes less useful for lending and exchange. A small, predictable increase in supply can slow appreciation, although the right amount is hard to judge. Until reliable tools exist, a network can accept some appreciation and use the holding charge to capture part of that unearned gain.
