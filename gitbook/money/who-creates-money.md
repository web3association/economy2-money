---
description: >-
  How commercial banks create most modern money, whether a holding charge
  reaches bank deposits or unbacked claims and how sovereign money fits.
---

# Who creates money, and does the charge reach it?

Most money in modern fiat economies does not exist as physical notes and coins. It exists as electronic deposits recorded within the banking system, and commercial banks create most of those deposits when they make loans.

That raises a direct question for any holding charge. If a charge applies to currency on a ledger while banks or wallet providers issue their own uncharged claims on top of it, most of the money in circulation can sit outside the charge's reach.

<br>

## What most money is today

In the United Kingdom in 2014, commercial bank deposits accounted for 97 per cent of broad money, according to the [Bank of England](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy). Rather than simply lending out existing savings, a commercial bank creates new deposit money whenever it approves a loan.

If a bank approves a loan of £1,000, it credits the borrower's account with a new deposit of £1,000. The act of lending creates:

* a £1,000 asset for the bank, representing the borrower's obligation to repay; and
* a £1,000 deposit liability, representing money the borrower can spend immediately.

When the borrower repays the principal, that deposit money is removed from circulation, while interest and fees remain with the lender.

Banks do not create money without limits. Lending is constrained by capital requirements, liquidity rules, credit risk, profitability, borrower demand and central-bank interest rates. Even within those limits, private bank lending is the main channel through which the money supply expands and contracts—and over the twentieth century, mortgages roughly doubled as a share of bank lending across 17 advanced economies ([Jordà, Schularick and Taylor, 2014](https://www.nber.org/papers/w20501)), directing much newly created money into existing land and housing rather than new productive capacity.

<br>

## Where a holding charge lands

Whether a holding charge reaches a balance depends on the form that money takes:

| Kind of money | Does a ledger holding charge reach it? |
| --- | --- |
| Token money or a network coin on a shared ledger | Yes, automatically on every balance |
| Physical notes and coins | Only through stamps, expiry dates or a similar mechanism |
| Commercial bank deposits | Only if law applies the charge directly to deposits, or banks pass on charges on their reserves |
| Private claims issued against charged money | Only as far as they are backed by the underlying charged units |

<br>

## Why unbacked claims break a ledger charge

Suppose a bank, custodian or wallet provider holds 100 units of charged token money in reserve and issues 1,000 units of deposit claims against it to its customers.

At an annual holding charge of 5 per cent, the ledger collects 5 units from the provider's 100-unit reserve. Charging all 1,000 units circulating as customer claims would collect 50 units. Ninety per cent of the circulating claims escape the charge.

The [risks and challenges](../web3-network-coins/risks-and-challenges.md) page notes that wrapping charged coins in a smart contract cannot avoid a ledger charge—but that holds only when the wrapper is backed one-for-one. As soon as an intermediary issues more claims than the charged money it holds, it can offer customers near-uncharged balances while shrinking the base the charge collects from.

<br>

## One-for-one backing and transition

To keep a holding charge intact, the cleanest long-term rule is **one-for-one backing with no fractional-reserve banking in the charged currency**: every balance a bank, exchange or app promises to its customers is held in full on the ledger, where the holding charge applies automatically.

The rule covers balances that customers can spend or withdraw at any time. Someone who lends gives up the money until it is repaid, so a claim on a loan or lending pool is not a deposit and should not be offered as one. The holding charge [follows the coins to whoever holds them](../web3-network-coins/recommended-demurrage-implementation.md#how-lent-coins-are-charged), so lending does not let them escape it.

Without that rule, intermediaries can keep a thin reserve of charged money on the ledger and let most customer balances circulate off-ledger without paying the charge. One-for-one backing works whoever issues the underlying currency—whether a central bank, a national token issuer or a permissionless Web3 network—and matches how on-ledger single-asset lending already transfers existing units rather than creating new ones.

The trade-off is that banks can no longer expand credit elastically by creating new deposit money on demand, which can tighten lending during rapid shifts unless savers and lending pools fill the gap. For a nation moving away from a conventional banking system, full one-for-one backing may therefore not be practical in the initial stages. During a transition, fractional-reserve bank deposits can remain permitted temporarily provided law applies the same holding charge directly to those customer deposit balances.

<br>

## The sovereign money proposal

A separate reform—often called sovereign money or full-reserve banking—tackles money creation directly. Proposed in various forms by Irving Fisher (*100% Money*), the Chicago Plan and modern groups such as [Positive Money](https://positivemoney.org/uk/archive/sovereign-money-common-critiques/) and the [International Movement for Monetary Reform](https://monreform.org/), it would confine money creation to a public monetary authority and require banks to lend only money that already exists.

<br>

**The case for sovereign money**

Supporters argue that ending private bank money creation would curb credit-fuelled housing bubbles, reduce household and private debt, make bank runs on payment accounts impossible and direct the gains from creating new money to the public budget rather than commercial lenders. An IMF working paper ([Benes and Kumhof, 2012](https://www.imf.org/en/publications/wp/issues/2016/12/31/the-chicago-plan-revisited-26178)) modelled substantial reductions in US public and private debt and output volatility under a full-reserve transition, though it represents one macroeconomic model rather than official IMF policy.

<br>

**The case against sovereign money**

Critics warn that cutting off elastic bank credit creation could starve productive businesses of finance, concentrate excessive power in a public committee deciding how much new money to issue and push credit creation into less regulated shadow-banking institutions. Public scepticism is also high: in a June 2018 referendum, [75.72 per cent of Swiss voters](https://www.electionguide.org/elections/id/3089) rejected a sovereign-money (*Vollgeld*) initiative.

<br>

## How the two reforms fit

Sovereign money and a holding charge answer two different questions, so neither replaces the other:

| Question | Reform |
| --- | --- |
| Who creates money, and who captures the gain from creating it? | Sovereign money (public issuance) |
| What does it cost to hold money idle once it exists? | A holding charge (demurrage) |

Sovereign money alone leaves issued balances free to sit idle and does nothing to fund a shared Web3 network. A holding charge without one-for-one backing—or an equivalent direct charge on fractional-reserve deposits during a transition—leaves banks free to create off-ledger deposit balances that bypass the charge and fuel credit cycles.

One-for-one backing settles part of the first question. Once it applies in full, banks can no longer create deposits in the charged currency, and lenders pass on existing units, as single-asset lending does in [collateral, liquidity and public-services deposits](../web3-tokens/collateral-liquidity-and-public-services-deposits.md). Each nation still has to choose who issues new units, how much they issue, who receives the gain and how long the transition lasts.

<br>

## Where productive credit comes from

Where lenders pass on existing money rather than creating new deposits, productive investment can draw on several sources: on-chain lending pools funded by savers seeking to avoid the full idle holding charge, capped-return and revenue-linked finance explored in [Contributionism](https://docs.contributionism.io), and public investment banks (such as regional public-capital funds proposed by David Schweickart) that allocate long-term credit to local priorities. Public banks can widen access where private finance falls short, though they carry a persistent risk of political favouritism and poorly screened loans; Contributionism examines organisational financing in full.

<br>

## What remains open

Two large practical questions remain untested at national scale. First, how a country transitions existing mortgages, loans and commercial bank deposits onto a fully backed token ledger without disrupting credit or triggering sharp price changes. Second, whether lending funded strictly from existing balances would supply enough flexible working capital during rapid economic shifts, or whether credit would migrate into unregulated near-money substitutes outside the backing rule.
