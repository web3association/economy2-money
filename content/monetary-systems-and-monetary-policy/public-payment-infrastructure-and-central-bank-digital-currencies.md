---
description: "What a public payment service can deliver through existing accounts, and when people also need a direct digital claim on the central bank."
---

# Public payment infrastructure and central bank digital currencies

A public payment service can move £20 that Bob's bank owes him. A privately operated app can transfer £20 that the central bank owes him. One choice concerns who runs the service. The other concerns who owes the money.

## Which part needs to be public?

Different organisations can supply the wallet, route instructions, record claims and help banks [settle what they owe one another](../money-creation-banking-and-credit/how-payments-between-banks-are-settled.md).

| Design | What the customer holds | What a public institution provides |
| --- | --- | --- |
| Cash | A physical public unit | Issue and replacement, with distribution through others |
| Bank transfer settled in reserves | A deposit at a commercial bank | Final settlement between participating institutions |
| Public instant payment service connecting providers | A claim on the chosen provider | Shared rules and infrastructure, potentially including routing and settlement |
| Retail central bank digital currency (CBDC) | A direct digital claim on the central bank | The money itself, with service provided directly or through intermediaries |

Banks already hold electronic central bank balances. Giving more financial institutions access to wholesale settlement can improve competition between providers while leaving the public's claim unchanged. A retail CBDC extends the ability to hold central bank money digitally to households and businesses.

## What can shared infrastructure achieve?

Six providers need 6 × 5 ÷ 2 = 15 direct connections or six connections to a shared service. A seventh adds one instead of six. Common standards can ease entry. Compare costs per connection and the risk that one failure stops everyone.

Brazil's Pix illustrates what can be achieved without giving every user a central bank account. [A BIS study of its launch](https://www.bis.org/publications/bulletin-52-central-banks-monetary-system-and-public-payment-infrastructures-lessons-brazils-pix) reported that 67% of adults had signed up a little over a year after November 2020. The authors identify participation by large banks and the central bank's role as operator and rule setter. Enrolment measures reach. It leaves frequency of use, displaced methods of payment and the contribution of each design feature to be investigated separately.

## What would a direct claim add?

Customers could keep a CBDC balance when a wallet provider fails, provided they can reach it elsewhere. The conversion promise matters to their old bank too.

Assume 500 customers each want to convert £200 at face value, start with no CBDC and use the same bank. It holds £30,000 of available reserves.

| Rule | First withdrawals | Extra funding needed |
| --- | --- | --- |
| Immediate conversion | £100,000 | £70,000 |
| £100 holding limit | £50,000 | £20,000 |

If customers spend the £100 with a retailer banking elsewhere, each can convert another £100. The bank still loses £100,000. A cap limits holdings at one time and can obstruct an emergency payment. [The Bank of England's funding scenario](https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money) examines replacement funding and the cost to borrowers.

[Kumhof and Noone](https://www.bankofengland.co.uk/working-paper/2018/central-bank-digital-currencies---design-principles-and-balance-sheet-implications) model issue against eligible securities without guaranteed conversion of deposits. When Alice buys existing CBDC from Bob, deposits move between them and banks retain the funding in aggregate. During a rush, Alice may struggle to convert at face value.

Why would people switch in normal times? [An IMF study of the first year of Nigeria's eNaira](https://www.elibrary.imf.org/view/journals/001/2023/104/article-A001-en.xml) reported limited activity despite wallet downloads. People need other people willing to receive the money and a reason to change an established habit. Comparing Nigerian wallet activity with Brazilian sign-ups cannot identify the effect of a CBDC. The settings, starting systems and measures differ.

## What works when a connection fails?

A shop loses internet access for an afternoon. A deferred payment system records an instruction for later submission. The shop may discover at reconnection that the same balance has already been spent. A device storing value locally could instead transfer it at the counter. The system then has to limit losses from duplicated value, damaged devices and unreliable records. The [Bank of England's work on offline payments](https://www.bankofengland.co.uk/report/2025/offline-payments-design-note) examines both approaches.

Two failed £10 purchases leave a grocer or guarantor £20 short. Per-purchase limits allow repeated purchases elsewhere. Tight total limits can exclude families in a long outage. Cash works without power but needs local stocks and willing recipients.

## Who can see or stop a payment?

A common record can help recover misdirected money and reveal private purchases. Consider smaller offline balances alongside verified accounts for large transfers. Specify what information providers need, retention periods, disclosure powers, limits on freezes and independent review.

Distinguish [programmable payments from programmable money](network-coins-tokens-and-programmable-money.md#what-should-a-payment-be-allowed-to-do). A customer scheduling rent and an issuer restricting purchases exercise different powers. Check what future operators could change. Provide emergency access and a route independent of the usual identity service.

## When is the additional system worth building?

If the problem is slow transfers, expensive merchant access or incompatible apps, try shared settlement and fair provider access first. If people cannot safely hold public money digitally and existing protections repeatedly fail, test a direct claim alongside cash and protected deposits. Measure successful payments among those currently excluded, recovery from provider failure, operating costs, privacy breaches and the funding needed in a run.

Expand only where the direct claim improves outcomes beyond a well-run payment service, the fallback works in practice and the additional powers can be constrained. The choice can be made independently of [whether private banks may create deposits](full-reserve-banking-and-sovereign-money.md).
