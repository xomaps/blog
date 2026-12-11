---
title: "Four Feasibility Layers of a Barter Matching System: Technical Implementation, Funding Model, Regulatory Boundaries, and Qualification Thresholds"
date: 2026-12-11T09:00:00+08:00
description: "A system that can place orders, accept payment, and cash out shows only its most visible layer in the client app. This article examines four feasibility layers — technical implementation, funding model, regulatory boundaries, and qualification thresholds — and argues that what such a system truly cannot bypass is its clearing and settlement path, the boundary between licences and actual functions, and its mechanism for recovering bad debt. It closes with a reusable checklist for judging feasibility from code and public evidence."
categories:
  - Architecture and Security
tags:
  - Feasibility Review
  - Multi-Tenancy
  - Payment Compliance
  - Qualification Boundaries
  - Barter Systems
toc: true
---

> This is an explanation of a feasibility-review method, not an investigation into any specific product. Its subject is the generic form of one class of system: a barter matching platform priced in virtual credit, supporting discounted conversion of that credit into cash, with a mini program as its client. All entity names, domains, organisation sizes, and absolute amounts have been omitted. What is discussed is how to judge whether such a system can hold together, not a verdict on any one product.

The conclusion comes first: **the client is the easiest segment of the whole chain to copy; what determines whether the system can endure are three invisible layers — whether funds can be cleared and settled lawfully, whether licences and qualifications cover what the system actually does, and what mechanism absorbs bad debt.** Three judgements up front. 1) Technical feasibility is almost no barrier at all: white-label multi-tenant systems put a mini program that can place orders online within days; the difficulty has never been the code. 2) Commercial feasibility depends on turnover count, not margin: a model that covers discounted cash-out losses with cash commissions must rely on growing deposits and fresh credit the moment credit turnover stalls. 3) Regulation and qualifications are the hard boundary: payments, stored-value cards, credit reporting, and lending each carry an independent licence, and what a client is built to do does not equal what its operator is licensed to do.

## 1. Technical Feasibility: The Client Is Not the Hard Part

### 1.1 The visible layer and the invisible layer

From a user's view, a barter mini program is four actions — product list, order, payment, and withdrawal — with nothing technically new. That judgement is correct but covers only a small stretch of the chain. Taken apart, the gap between the visible and invisible layers is as follows.

| Layer | Visibility | Typical capability | Copying difficulty |
|---|---|---|---|
| Client | High | Products, ordering, payment initiation, withdrawal request, profile | Low; white-label templates produced in bulk |
| Business backend | Medium | Products and orders, credit ledger, commission calculation, state machine | Medium; API inventory inferable from the client |
| Funds plane | Low | Acquiring gateway, merchant onboarding, clearing and settlement, reconciliation | High; involves licensed institutions |
| Risk control and evidence | Very low | Identity verification, e-signature, CA certificate, on-chain evidence, arbitration evidence | High; involves external qualified entities |

The first rule of thumb for judging technical feasibility: **what can be reconstructed from the client is only API call sites and field semantics; business logic and fund paths live on the server.** The client can prove "what the system claims to do", not "how the money actually moves". A technical review's conclusion must therefore be confined to "whether the structure is self-consistent" and must not be extrapolated into "whether the funds are handled lawfully".

### 1.2 Multi-tenancy pushes the barrier lower still

Such systems typically run multi-tenant: one backend serves multiple operators, each given a tenant ID and a credential pair, while the client is a compiled artifact with a different brand name. Credentials are isolated per tenant, and cross-tenant calls return a parameter-validation error. Tenant IDs often use a timestamp format, so the provisioning date can be read straight from the number.

There is a practical clue here for tracing provenance: **when an old credential left in the client appears more often than the current one, the package was compiled from another tenant's project with the IDs swapped.** A rebrand changes the name, colour scheme, and sales pitch; nobody goes through every conditional branch clearing out old tenant IDs. Such residue can trace a package's true origin, but it proves shared source only, not any relationship between operators.

### 1.3 External dependencies are the real technical constraint

Few actions can be completed by the client alone. Identity verification, business-licence OCR, CA certificates, e-signature, payment acquiring, merchant onboarding, and map services are almost all done through external APIs. These dependencies split into two classes that must be kept distinct.

1)**Called through the vendor's master account**: identity verification, CA certificates, e-signature links, and the acquiring gateway. One backend serves many tenants, so it is impossible for each tenant to open its own account; the system provider integrates these capabilities under a master account, and the operator receives only the interface and the result.

2)**The operator must handle in its own name**: mini-program entity and filing, value-added telecom licences, payment onboarding, and settlement accounts. These are legal acts requiring a corporate entity to appear in person and cannot be held on the operator's behalf by a software vendor.

<u>Where a personal-information handler entrusts another party to process personal information, it shall agree with the trustee on the purpose, duration, method, categories of information, protective measures, and the rights and obligations of both parties, and shall supervise the trustee's processing activities</u><sup>[8]</sup>. This means that even if the operator does not actually hold ID images or facial data, it retains a supervisory duty as the entrusting party — the boundary where capability can be outsourced but responsibility cannot first appears.

## 2. Commercial Feasibility: Turnover Count Decides Survival

### 2.1 Five parallel stores of value

Such systems usually run five lines at once, mutually convertible but with different rules. Separating them clearly is a precondition for judging the commercial model.

| Store of value | Entry | Exit | Convertible to cash |
|---|---|---|---|
| Virtual credit | Granted at registration, earned from sales, purchased on credit | Buying goods, paying commissions | Yes, at a fixed discount |
| Trading position (shown in the UI as points) | Transferred in via credit application | Applied to return to credit | Indirectly |
| Merchant consumption cards | Issued by merchants themselves | Cross-store spending | No redemption path |
| Multiple cash pools | Deposits, package fees, prepaid commissions, cash repayment | Withdrawal or commission-only payment | Partly withdrawable |
| Credit and liability | Platform-internal credit score | Sets credit-purchase ceiling and credit freeze | Not transferable |

Of the five, the one to watch most closely is the exchange between credit and cash. When a system turns "credit for cash" into a product feature at a fixed discount, virtual credit has in effect acquired quasi-monetary properties — in direct conflict with any agreement clause stating that "credit cannot be exchanged for RMB". Such a mismatch between text and implementation becomes evidence against the drafting party in a dispute.

### 2.2 Break-even depends on turnover, not the per-transaction rate

The platform's main cash income is the transaction commission, charged only on the cash portion; its main cash outlay is discounted cash-out of credit. Let the discount loss rate be A, the cash commission rate be B, and a single unit of credit turn over n times within the circle. The break-even condition is n ≥ A ÷ B. Three things follow.

1)**Below the critical turnover count, the platform loses money every round.** Credit granted free at registration and then cashed out is a net outflow; only when credit circulates repeatedly among merchants, generating a cash commission each time, can the discount cost be covered.

2)**If the rate is an attribute of package tiers rather than a global constant, the platform has an incentive to push merchants into higher tiers.** Once the rate is sold as a product, the sales pitch tilts toward "buy a tier, lower your rate, raise turnover efficiency" — which explains why invitation counts and merchant counts become core operational metrics.

3)**Growth-phase and mature-phase cash-flow structures differ.** Growth can keep the books balanced with new deposits and fresh credit; once new intake slows, insufficient turnover surfaces immediately. Judging this model's feasibility means looking at the real distribution of turnover count, not registration numbers or listed-product counts.

### 2.3 Three mismatches are the structural source of long-term risk

| Mismatch | Manifestation | Consequence |
|---|---|---|
| Responsibility versus capability | System, data, identity checks, and evidence are supplied by the vendor; recruitment, commission collection, and credit granting are borne by the operator | The operator bears all fund-business consequences with limited capital |
| Assets versus claims | Lease expires and the system stops, but inter-merchant debts and card balances do not disappear | The contractual party's repayment obligation does not end with the system |
| Identity versus recovery | The client has no collection language; recovery goes through e-signature and on-chain evidence straight to arbitration | Risk-control capability depends entirely on an external evidence chain; in-house capability is zero |

The second is most often overlooked: **the system can be rented, but the claims are your own.** When a service contract ends, the system stops and links go dead, yet every credit-purchase debt, card balance, and credit claim already formed survives — and the entity that signed those contracts is the operator itself. That is the single most important question to ask when assessing long-term feasibility.

### 2.4 Two distinct subjects: the software provider and the operator

Earlier sections spoke of "the platform" as a single subject. In fact it is at least two roles: the software provider that sells the system, and the operator that runs the business on it. Their capabilities, qualifications, and responsibilities differ entirely; mixing them together turns "the system has this function" into the misreading "I hold this qualification". Separated, the boundary is as follows.

| Dimension | Software provider (white-label SaaS vendor) | Operator (tenant) |
|---|---|---|
| Provides | Multi-tenant backend, compiled client, master-account integration of external capabilities, APIs and evidence chain | Brand, merchant recruitment, merchants and users, contract signing |
| Revenue | System lease and package fees from the operator | Transaction commissions, deposits |
| Holds capability | Integration access to identity verification, CA, e-signature, and acquiring gateway (master account) | Mini-program entity, value-added telecom licences, payment onboarding, settlement account |
| Bears responsibility | System availability and interface stability | Consequences of fund business, contractual repayment, bad-debt recovery |
| On exit | System stops, interfaces withdrawn | Claims and card balances survive; the contractual party remains itself |

1) **The software provider sells capability, not qualification.** Identity verification, face matching, e-signature, and acquiring interfaces are integrated under its master account; the operator receives call results, not its own account or licence. If the operator treats "the system has this function" as "I hold this qualification", it has misread outsourced capability as outsourced responsibility.

2) **The operator is the sole responsible party for the fund business.** Recruitment, commission collection, credit granting, and contract signing are all done in the operator's name; money enters the operator's settlement account, and the contractual Party A is the operator. The software provider appears in neither the fund chain nor the contract chain, and therefore bears no bad-debt or redemption responsibility. The previous section's "the system can be rented, but the claims are your own" describes exactly this boundary.

3) **An entrustment relationship does not transfer statutory duties.** The entrustment-and-supervision duty under Article 21 of the Personal Information Protection Law<sup>[8]</sup> falls on the operator as entrusting party, and the reliable-electronic-signature requirements of Articles 13 and 14 of the Electronic Signature Law<sup>[6]</sup> are not waived merely because an interface is supplied by a third party. Separating these two roles in a review is what makes it possible to answer "who is responsible when something goes wrong" — the operator, not the provider of the system.

## 3. Regulatory Boundaries: Four Lines, Each Independent

### 3.1 Payment: from "no operation without approval" to "operation only with a licence"

The Measures for the Administration of Payment Services by Non-Financial Institutions require non-financial institutions to obtain a payment business licence to provide payment services, and prohibit engaging in or disguisedly engaging in payment business without approval from the People's Bank of China<sup>[1]</sup>. The Regulations on the Supervision and Administration of Non-Bank Payment Institutions, effective May 2024, further divide payment business into stored-value account operation and payment transaction processing, and explicitly state that single-purpose prepaid card business is not payment business under those regulations<sup>[3]</sup>.

This division yields a clear line of judgement: **is the system transferring funds for the two sides of a transaction, or only redeeming prepaid value inside its own closed loop?** The former falls within the payment business licence; the latter within prepaid-card administration. Neither is exempt merely for "running on a mini program". The regulations also set the establishment threshold at a minimum registered capital of RMB 100 million, fully paid in cash<sup>[3]</sup> — a magnitude that by itself shows no single operator could incidentally obtain a payment licence on the side.

### 3.2 Prepaid cards: separating issuer from redeemer triggers filing

The Interim Measures for the Administration of Single-Purpose Commercial Prepaid Cards require the issuing enterprise to file within a set period from starting business, submit the prescribed materials, and place funds under custody<sup>[2]</sup>. The measures set explicit constraints on the ratio of prepaid balance to operating revenue and on the proportion of funds held in custody<sup>[2]</sup>.

The line of judgement: **when a consumption card is issued by one entity but cross-store clearing and redemption are completed by the platform, issuer and redeemer diverge.** This is no longer a single-purpose card relationship that merchants can file on their own; it is closer to platform-led fund pooling and clearing. A mismatch between the filing entity and the actual clearing entity is a common compliance gap in such systems.

### 3.3 Credit reporting and granting: an internal score published enters regulatory view

The Regulations on the Administration of Credit Reporting define credit reporting as collecting, organising, storing, processing, and providing credit information to information users, and prohibit operating individual credit reporting business without approval<sup>[4]</sup>.

When a platform computes a credit score from eight internal data points and uses it to set a credit limit, that score — though generated internally rather than by an external credit bureau — already has the substance of "providing a credit evaluation externally". More sensitive still is credit granted at registration: if the credit can be cashed out or used to purchase on credit, it is not a marketing perk but an extension of credit to unspecified parties. The line of judgement: **whether the credit can become cash and be used to overdraw, not whether it is called credit or points.**

### 3.4 E-signature and personal information: a valid evidence chain does not mean a compliant entity

Electronic contracts are not a prohibited zone in themselves. The Electronic Signature Law establishes that a reliable electronic signature has the same legal effect as a handwritten one, and that where third-party certification is required, it shall be provided by a lawfully established electronic certification service provider<sup>[6]</sup>. The problems lie in two places.

1)**Who is the contractual party?** If the party (Party A) to the loan and credit-purchase contracts is an operator with no lending qualification and no credit-reporting licence, then the more complete the e-signature evidence chain, the more firmly it fixes a fact still awaiting characterisation.

2)**Who holds the evidence chain?** Facial data, signing terminal, and geographic location are all put on-chain, with evidence stored on the electronic certification provider's side. After the service contract ends, whether the operator can still obtain that evidence is a practical question. The entrustment-and-supervision duty under Article 21 of the Personal Information Protection Law, cited earlier, applies again here.

### 3.5 Hit status across four regulatory lines

| Regulatory line | Main basis | Trigger condition | Common status |
|---|---|---|---|
| Payment business | Payment Measures, Non-Bank Payment Institutions Regulations<sup>[1]</sup><sup>[3]</sup> | Transferring monetary funds for payers and payees | Operator holds no payment licence |
| Prepaid cards | Single-Purpose Card Measures<sup>[2]</sup> | Prepaid funds, cross-entity redemption | Issuer and redeemer differ |
| Credit reporting | Credit Reporting Regulations<sup>[4]</sup> | Collecting and processing credit information and providing it externally | No individual credit-reporting licence |
| Pyramid-selling boundary | Prohibition of Pyramid Selling Regulations<sup>[5]</sup> | Headhunting, entry fee, three-tier team compensation | Referral rebates exist; tiers require separate proof |

The pyramid-selling item calls for particular restraint. The three behaviours listed in the regulations correspond respectively to compensation based on the number of people recruited, obtaining entry qualification through payment, and forming an upper–lower hierarchy with compensation based on downline performance<sup>[5]</sup>. The presence of referral rebates shows only one of these characteristics; whether a violation exists depends on hierarchy depth and compensation structure, **and a referral code in the client cannot be used to derive a pyramid-selling conclusion directly**.

## 4. Qualification Review: One Checklist for Judging Feasibility

### 4.1 The qualification list: three layers of licences, filings, and compliance duties

The qualifications to be obtained are not a flat list but three layers of different nature: licences and permits require approval and issuance, and no operation is allowed without them; filings require reporting to the competent authority, and failure to file is unlawful; compliance duties are baseline obligations every network operator must fulfil. Mixing them together makes it easy to confuse an "ICP filing" with an "ICP licence", or to treat "the platform has encryption" as "it has passed classified protection".

**Layer one: licences and permits (no operation without a licence)**

| Qualification | Common name | Function that triggers it | Basis |
|---|---|---|---|
| Value-added telecom licence (B21 online data processing and transaction processing) | **EDI licence** | Platform matching merchants with consumers online and processing transaction data | Telecom Business Classification Catalogue (2015)<sup>[7]</sup> |
| Value-added telecom licence (B25 information services) | **ICP licence** | Commercial internet information services | Telecom Business Classification Catalogue (2015)<sup>[7]</sup> |
| Payment business licence | Payment licence | Transferring monetary funds, acquiring, issuing prepaid cards | Non-Bank Payment Institutions Regulations<sup>[3]</sup> |
| Individual credit reporting business licence | Credit-reporting licence | Collecting and processing credit information and providing credit evaluations externally | Credit Reporting Regulations<sup>[4]</sup> |
| Lending qualification | Microloan licence | Granting cashable credit at registration, credit-purchase granting | Principle that lending business requires a special licence |
| Electronic certification service licence | CA licence | The entity itself issuing electronic signature certification certificates | Electronic Signature Law, Articles 16 and 17<sup>[6]</sup> |

EDI (Electronic Data Interchange) is the most commonly overlooked item. It governs "providing online data processing and transaction processing to users over the internet"; any scenario where a platform intervenes to match parties and takes on transaction-data processing falls under B21, rather than counting as mere information services because a product list exists. The test is whether the platform is a party to transaction processing, not merely to information display.

Lending and CA need to be distinguished by how they are held: if credit granting and certificate issuance are completed by licensed institutions and the entity only refers traffic or integrates technically, the entity need not hold the licences itself, but it must be able to prove the licensed status of the funding and certificate-issuing parties; if the entity grants credit or issues certificates in its own name, it must hold the licences itself.

**Layer two: filings (reporting to the competent authority)**

| Filing | Function that triggers it | Basis |
|---|---|---|
| ICP filing | Prerequisite for launching any domestic website or mini program | Cybersecurity Law, Internet Information Service Administration Measures |
| Single-purpose commercial prepaid card filing | Merchants issuing consumption cards, platform clearing and redeeming across stores | Single-Purpose Card Measures<sup>[2]</sup> |
| Blockchain information service filing | Contracts and evidence put on-chain and offered for public query | Blockchain Information Service Administrative Provisions<sup>[9]</sup> |
| Mini-program entity filing | Entity verification for mini-program launch | Platform filing rules |

The blockchain filing item is triggered by on-chain evidence functions. The provisions require blockchain information service providers to file service information through the filing system within a set period from providing the service, and to display the filing number in a prominent place<sup>[9]</sup>. If a system's evidence chain is used only for internal forensics and does not provide information services to the public, whether it falls under these provisions requires separate judgement — this is a boundary item and cannot be generalised.

**Layer three: compliance duties (no separate licence, but mandatory)**

| Duty | Function that triggers it | Basis |
|---|---|---|
| Cybersecurity classified protection | All network operators; level 2 or 3 by system classification | Cybersecurity Law, Article 21<sup>[10]</sup> |
| Entrustment agreement and supervision for personal-information processing | Identity checks, facial data, and OCR entrusted to external providers | Personal Information Protection Law, Article 21<sup>[8]</sup> |
| Reliable electronic signature and evidence preservation | Electronic contracts, on-chain evidence, direct arbitration | Electronic Signature Law, Articles 13 and 14<sup>[6]</sup> |

Classified protection is not optional. The Cybersecurity Law requires network operators to fulfil security-protection duties, including establishing internal rules, retaining network logs for no less than a prescribed period, and classifying, backing up, and encrypting data<sup>[10]</sup>. A mini program processing ID cards, faces, contracts, and fund flows will normally not be classified at the lowest level.

Note one: writing an item into the registered business scope does not equal actually holding the licence. The "licensed projects" shown in public corporate records are only the scope that may be applied for; whether a licence is held must be judged from the licence number and the issuing authority's public listing.

Note two: beyond the three layers there is a common form — capability supplied by a licensed party, with the entity only integrating. This form is compliant, but responsibility allocation changes: the entrusting party still bears a supervisory duty over personal-information processing<sup>[8]</sup>, and the contractual party's repayment obligation does not transfer merely because capability was outsourced.

### 4.2 A reusable feasibility-review checklist

Faced with a system claiming to "place orders, convert to cash, and withdraw", asking the following in order is more effective than reading a feature list.

1)**Fund-path question**: where does cash come from and go to, which entities does it pass through, and on what basis does each hold that segment of funds.

2)**Licence-mapping question**: which licence corresponds to each listed function, and whether the licensed entity is the contracting entity.

3)**Conversion-definition question**: what exactly is being converted to cash, who sets the discount rule, and from which account the converted funds are paid out.

4)**Bad-debt question**: what procedure follows a credit-purchase default, who generates and holds the evidence, and whether the evidence remains usable after the service ends.

5)**Text-consistency question**: how the user agreement describes the nature of credit, and whether the product implements capabilities the agreement denies.

6)**Entity-consistency question**: whether the operator, contracting party, payee, and licensed party are the same entity; and if not, how responsibility is allocated.

### 4.3 Boundaries and restraint

This method can judge "whether the structure holds and whether compliance gaps exist"; it cannot replace legal advice. Three kinds of conclusion require restraint: first, hierarchy depth — the client cannot see the server-side relationship chain, so team-compensation tiers cannot be inferred from it; second, the contractual party — the contract text requires an authenticated session and, before it is obtained, can only be listed as pending verification; third, actual licence coverage — business scope is not a licence, and a second-hand page is not the issuing authority's public listing.

## Closing

The most commonly underestimated thing about such systems is conflating "building it" with "its holding up". Building it needs only a client and a white-label backend; holding up needs lawful clearing and settlement, licences covering the actual business, and an enforceable recovery chain for bad debt. Technical feasibility is the starting point, commercial feasibility depends on turnover count, and regulatory qualifications are the boundary that, if crossed, voids everything else. The correct order of assessment is to ask first how the money moves, then who is qualified to make it move that way, and only finally whether the code is finished.

## References

1. Measures for the Administration of Payment Services by Non-Financial Institutions (Order of the People's Bank of China [2010] No. 2, 2010). https://www.gov.cn/zhengce/2010-06/18/content_5712733.htm
2. Interim Measures for the Administration of Single-Purpose Commercial Prepaid Cards (Order of the Ministry of Commerce No. 9 of 2012, 2012). https://www.mofcom.gov.cn/zfxxgk/gkml/art/2012/art_d2d7a4a3390a4737ba519479d509acfa.html
3. Regulations on the Supervision and Administration of Non-Bank Payment Institutions (Order of the State Council No. 768, effective 1 May 2024). https://www.gov.cn/zhengce/content/202312/content_6920724.htm
4. Regulations on the Administration of Credit Reporting (Order of the State Council No. 631, 2013). https://www.gov.cn/zwgk/2013-01/29/content_2322231.htm
5. Regulations on the Prohibition of Pyramid Selling (Order of the State Council No. 444, 2005). https://www.gov.cn/zhengce/zhengceku/2008-03/28/content_4237.htm
6. Electronic Signature Law of the People's Republic of China (amended 2019). http://www.npc.gov.cn/zgrdw/npc/xinwen/2019-05/07/content_2086835.htm
7. Telecom Business Classification Catalogue (2015 edition), B21 online data processing and transaction processing, B25 information services. https://www.cinn.cn/p/47610.html
8. Personal Information Protection Law of the People's Republic of China (2021), Article 21 on entrusted processing. https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm
9. Administrative Provisions on Blockchain Information Services (Order of the Cyberspace Administration of China No. 3, effective 15 February 2019), Article 11 on filing and Article 13 on displaying the filing number. https://www.gov.cn/zhengce/2019-01/10/content_5728948.htm
10. Cybersecurity Law of the People's Republic of China (2016), Article 21 on the classified protection system and security-protection duties. https://www.cac.gov.cn/2016-11/07/c_1119867116_2.htm
