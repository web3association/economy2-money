---
description: "What a public payment service can deliver through existing accounts, and when people also need a direct digital claim on the central bank."
---

# Public payment infrastructure and central bank digital currencies

Alice sends Bob £20 through a publicly operated instant payment service. Bob sees £20 in his bank account. Next door, a customer sends £20 of digital central bank money using an app made by a private company.

In the first case Bob's bank owes him £20. In the second the central bank owes the recipient. Who runs the service and who owes the balance can be decided separately.

## Which part needs to be public?

A payment can involve several organisations. One supplies the wallet or card. Another finds the recipient and routes the instruction. Banks [settle what they owe one another](../money-creation-banking-and-credit/how-payments-between-banks-are-settled.md). Someone maintains the record that establishes the customer's claim.

| Design | What the customer holds | What a public institution provides |
| --- | --- | --- |
| Cash | A physical public unit | Issue and replacement, with distribution through others |
| Bank transfer settled in reserves | A deposit at a commercial bank | Final settlement between participating institutions |
| Public instant payment service connecting providers | A claim on the chosen provider | Shared rules and infrastructure, potentially including routing and settlement |
| Retail central bank digital currency (CBDC) | A direct digital claim on the central bank | The money itself, with service provided directly or through intermediaries |

Banks already hold electronic central bank balances. Giving more financial institutions access to wholesale settlement can improve competition between providers while leaving the public's claim unchanged. A retail CBDC extends the ability to hold central bank money digitally to households and businesses.

## What can shared infrastructure achieve?

Imagine six payment providers. If each needs a separate two-way connection to every other, there are 6 × 5 ÷ 2 = 15 pairs. A shared service needs six connections to it. A seventh provider adds one instead of six. Common message formats, a way to check the recipient and fair access can let a small firm compete without recruiting every shop itself.

This comparison counts connections. A common service may cost more per connection and become the place where one failure stops everyone. An open standard with several interoperable operators could obtain some benefits without making a single service indispensable. Compare the cost of testing route changes and resolving conflicting messages.

Brazil's Pix illustrates what can be achieved without giving every user a central bank account. [A BIS study of its launch](https://www.bis.org/publications/bulletin-52-central-banks-monetary-system-and-public-payment-infrastructures-lessons-brazils-pix) reported that 67% of adults had signed up a little over a year after November 2020. The authors identify participation by large banks and the central bank's role as operator and rule setter. Enrolment measures reach. It leaves frequency of use, displaced methods of payment and the contribution of each design feature to be investigated separately.

## What would a direct claim add?

If a customer's provider fails, a public liability could still be available through another provider. It might also give someone a way to hold public money remotely when cash is hard to obtain. Those benefits depend on the right to open an account, accessible service and a way to establish ownership independently of the failed provider.

Suppose every bank must immediately exchange customer deposits for public digital money at face value. Imagine five hundred customers each moving £200 from one bank into a CBDC in a morning. The bank loses £100,000 of deposits. Settling the conversion uses £100,000 of reserves. If it has £30,000 available, it must obtain another £70,000. Sound loans due over the next five years cannot be presented at the counter as cash. The central bank might lend against them, taking on a role in deciding the conditions on which the bank can continue.

A £100 holding limit per person, with all five hundred starting at zero, cuts the first movement into those balances to £50,000. It still leaves a £20,000 need. Suppose each spends the £100 with a retailer who converts it to a deposit at a different bank. The customers can each move another £100. The first bank has now lost the full £100,000. The cap limits how much each customer can hold at once. Where the money goes next determines how much funding the first bank can lose.

A holding limit can also stop a family receiving an emergency £500 unless excess money moves somewhere else. A lower return on large balances may discourage ordinary switching but matter little during a panic. [The Bank of England's funding scenario](https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money) considers how banks might replace lost deposits and what that could cost borrowers.

Change the conversion promise. [Kumhof and Noone](https://www.bankofengland.co.uk/working-paper/2018/central-bank-digital-currencies---design-principles-and-balance-sheet-implications) model a design with no guaranteed exchange from deposits on demand. The issuer supplies digital money against eligible securities, keeps it distinct from reserves and can vary its interest rate. Suppose Alice buys £200 of existing digital money from Bob for £200 in deposits. Alice's deposit falls, Bob's rises and banks together lose no deposit funding. The price or availability of conversion can now change when everyone wants to buy at once. The funding risk is smaller precisely because a depositor can no longer count on immediate escape at face value. Check how much of the intended protection survives.

Why would people switch in normal times? [An IMF study of the first year of Nigeria's eNaira](https://www.elibrary.imf.org/view/journals/001/2023/104/article-A001-en.xml) reported limited activity despite wallet downloads. People need other people willing to receive the money and a reason to change an established habit. Comparing Nigerian wallet activity with Brazilian sign-ups cannot identify the effect of a CBDC. The settings, starting systems and measures differ.

## What works when a connection fails?

A shop loses internet access for an afternoon. A deferred payment system records an instruction for later submission. The shop may discover at reconnection that the same balance has already been spent. A device storing value locally could instead transfer it at the counter. The system then has to limit losses from duplicated value, damaged devices and unreliable records. The [Bank of England's work on offline payments](https://www.bankofengland.co.uk/report/2025/offline-payments-design-note) examines both approaches.

Suppose a grocer accepts twenty £10 deferred purchases and two later fail. Someone must cover £20. A guarantee can put that risk on the provider. A £10 limit per purchase alone does little if one person can repeat the purchase in many shops. Lower total limits can also exclude families during a long outage.

Cash can pass between people without a functioning network or charged device. It requires stocks of suitable denominations, safe handling, places to withdraw and deposit and shops able to give change. Test a power cut after the last local cash machine closes. Keep a way to pay in person, offer accessible devices and assisted service, and let someone authorise a carer to make limited purchases without surrendering control of the whole account.

## Who can see or stop a payment?

A common service can help recover a misdirected transfer. It can also let an operator reconstruct someone's movements or block donations to an opponent. Splitting data between a public operator and private wallets helps only if records cannot routinely be combined. A private platform with exclusive access to customers can exercise similar power.

Digital public money also faces a direct tension between **privacy** and **anti-money-laundering (AML)** rules. Full anonymity across unlimited sums invites tax evasion and illicit finance, while routine identity checks on every coffee purchase eliminate cash-like privacy. Tiered designs—allowing small-value, offline or cryptographically private holdings alongside verified accounts for large transfers—seek a middle ground, though each limit requires enforcement.

A related fear is **programmability**. Distinguish [programmable payments from programmable money](network-coins-tokens-and-programmable-money.md#what-should-a-payment-be-allowed-to-do): letting a user schedule an automatic rent transfer differs sharply from letting an issuer attach expiry dates or spending restrictions to the currency itself. Central banks that propose retail CBDCs typically commit not to restrict how recipients spend money, yet technical capability and future political pressure remain distinct questions.

Specify which data each participant needs, how long they can keep it, who can order disclosure or a freeze and when it expires. Give people independent review, an emergency route for essential purchases and a way to change provider. Test whether several providers depend on the same identity service. A separate cash option can remain useful even when digital privacy is well designed.

## When is the additional system worth building?

If the problem is slow transfers, expensive merchant access or incompatible apps, try shared settlement and fair provider access first. If people cannot safely hold public money digitally and existing protections repeatedly fail, test a direct claim alongside cash and protected deposits. Measure successful payments among those currently excluded, recovery from provider failure, operating costs, privacy breaches and the funding needed in a run.

Expand only where the direct claim improves outcomes beyond a well-run payment service, the fallback works in practice and the additional powers can be constrained. The choice can be made independently of [whether private banks may create deposits](full-reserve-banking-and-sovereign-money.md).
