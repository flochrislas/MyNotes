# GMO hacking — Onamae.com Desktop Cloud, October 2026

> [!info] Scope and status
> Updated through GMO's **27 October 2026, 19:10 JST** notice. This is an ongoing incident: company-confirmed findings, customer reports, attacker claims and technical interpretation are distinguished below. All timeline times are Japan Standard Time (UTC+9).

# Overview

In October 2026, **Onamae.com Desktop Cloud**, a Japanese cloud-desktop service used for automated foreign-exchange trading, suffered unauthorized access and customer-data theft. GMO identified **26,739 potentially affected server environments**; this is neither a confirmed count of compromised servers nor a count of customers who lost money. Customers reported unauthorized transactions through trading accounts used on those servers. The incident then developed into an extortion campaign involving threats to expose personal information and attack customers' own computers.[^first][^second][^fourth]

On **27 October at 12:30**, GMO confirmed that the apparent attacker had published material purportedly concerning the company and its customers. Its authenticity was still being checked. Crucially, **publication of data and execution of ransomware are separate events**: GMO's 13:55 update said that a ransomware attack had **not been confirmed** at that time.[^tenth]

# Who is involved?

| Entity | Role and important distinction |
| --- | --- |
| **GMO Internet Group, Inc.** | The Japanese corporate group coordinating the response. Its listed parent has securities code **9449**. The group's Internet-business history dates to 1995; it is not a single cloud service or brokerage. |
| **GMO Internet, Inc.** | The operating company providing the affected service, securities code **4784**. Its current business structure began on 1 January 2025. Similar names make it easy to confuse this subsidiary with the parent. |
| **Onamae.com Desktop Cloud** | The affected product, marketed as a VPS for automated FX trading. The Onamae.com brand also covers other services; this incident does not establish that every Onamae.com or GMO service was compromised. |
| **Masatoshi Kumagai** | GMO Internet Group's chairman and president, publicly defending the refusal to pay and requesting government assistance. His public statements are management's account, not an independent forensic report. |
| **Customers and their brokers** | Customers run trading software on cloud desktops, while financial accounts are held with their chosen FX or securities firms. A compromised trading terminal can expose an account without the broker's own infrastructure being breached. |
| **GMO's white-hat team and external security specialists** | Investigating servers and volunteered customer devices. GMO reported offers of assistance from **Trend Micro** and other security/AI companies; an offer of assistance is not proof of a completed investigation. |
| **Police and Japanese government bodies** | Receiving evidence, investigating the crime and considering GMO's request for state-led defensive measures. A request to activate a framework is not evidence that an operation has been authorized or executed. |
| **The attacker or attackers** | Responsible parties remain unidentified in the verified sources used here. No named ransomware gang, nationality or state sponsor is established. |

Sources: GMO's corporate overview and notices, and contemporaneous reporting.[^corporate][^fourth][^tenth][^twelfth][^sankei]

# How the service works — and why this mattered

**VPS** means *virtual private server*: a remotely hosted computing environment. Here, customers use a Windows desktop to keep trading software running without leaving their home computer switched on. **FX** means foreign exchange; leveraged FX trading can magnify both gains and losses.

The service supports **MetaTrader 4 and 5 (MT4/MT5)** and **Expert Advisors (EAs)**, programs that automate trading decisions. These are trading tools, not the cloud provider or the broker. Their presence in the incident does not, by itself, establish a vulnerability in MetaTrader.[^product]

The relevant trust relationships are:

```text
Customer's personal device
    ↕ remote-desktop connection
Cloud-hosted Windows desktop running MT4/MT5 and EAs
    ↕ authenticated trading connection
Customer's account at an FX broker
```

**Why server access could cause financial harm:** a compromised cloud desktop may contain credentials or an already authenticated trading session. Misuse could therefore lead to unauthorized orders, realized trading losses and fees—not necessarily a withdrawal to the attacker's bank account. GMO warned that **changing a password may leave existing broker sessions active**, making explicit session revocation essential.[^second][^product]

**Why customers' home PCs became a concern:** the attacker threatened devices that had connected to the cloud service. Remote-desktop sharing features, reused credentials or synchronized accounts can create additional exposure, but these are general risk pathways, **not a demonstrated attack chain in this case**. GMO was examining customer devices to determine whether malware, including ransomware, was actually present.[^tenth]

# Timeline

| Date, 2026 | Development |
| --- | --- |
| **19 October** | GMO began investigating following a customer inquiry. This is the disclosed start of the investigation, not necessarily the initial intrusion date.[^second] |
| **20 October** | Unauthorized programs were confirmed in some customer server environments. New registrations and the control panel were stopped.[^second] |
| **21 October, from 04:00** | GMO began shutting down servers across all plans and published its first notice. It listed 26,739 potentially affected servers. At that early stage, it had not confirmed personal-data leakage or misuse; subsequent disclosures changed that assessment.[^first] |
| **21 October** | An extortion message demanded approximately **US$50 million**, reported as roughly ¥8 billion. ITmedia later reported a 17:00 deadline that day, citing Kumagai.[^itmedia][^twelfth] |
| **22 October** | GMO consulted police. Its second notice described customer reports of unauthorized trading and possible theft and misuse of account credentials.[^second] |
| **24 October** | GMO confirmed data exfiltration and acknowledged a security problem in the service. It announced goodwill payments, compensation for eligible trading losses, an alternative service and a request for government intervention.[^fourth] |
| **24–25 October** | A further public demand sought **US$1 million** by **27 October at noon**, with threats to publish information and attack customer PCs. These were threats, not proof that every claimed capability existed.[^nikkei][^itmedia] |
| **25–26 October** | GMO requested customer devices for investigation and began analyzing collected PCs. Kumagai also acknowledged that internal white-hat staff had previously flagged security issues requiring attention.[^tenth][^sankei] |
| **27 October, morning** | GMO urged customers to scan and back up their devices, protect accounts, and disconnect and power down PCs before the threatened noon attack.[^eighth] |
| **27 October, 12:30; update at 13:55** | GMO confirmed publication of purported company/customer information. Verification was ongoing; ransomware execution had not been confirmed as of 13:55.[^tenth] |
| **27 October, afternoon–19:10** | GMO reiterated its refusal to pay, warned against circulating leaked material, announced additional payments for verified disclosures and a **US$1 million total information-reward programme**, scheduled to open on **28 October at noon**.[^twelfth] |

# What is established, and what remains uncertain?

## Confirmed by GMO

- **Unauthorized programs and data theft:** malicious programs were found in some server environments, and GMO subsequently confirmed that customer information had been taken outside the service.[^first][^fourth]
- **A provider-side security problem:** GMO acknowledged deficiencies in its system and decided against simply restarting the existing infrastructure unchanged.[^fourth]
- **Reports of unauthorized trading:** these were serious enough to prompt coordination with brokers and a compensation scheme. The notices do not provide a final audited victim count or aggregate loss.[^second][^fourth]
- **An extortion-linked publication:** GMO confirmed that purported customer/company information was published, while warning that some content might be false.[^tenth]

## Claims that should not be treated as established facts

- **“All 26,739 servers were hacked.”** The published figure describes possible exposure, not confirmed compromise of every environment.
- **“Victim No. 1” and daily noon disclosures.** The earlier version of this note repeated these claims from video/social-media coverage. The official sources checked confirm publication, but do not substantiate that label, the complete personal dossier described, or a recurring daily release schedule. No victim-identifying material is reproduced or linked here.
- **“Customers' PCs were encrypted.”** Ransomware was threatened; GMO had not confirmed its execution in the 13:55 update.
- **“Attackers enriched themselves through brokerage fees.”** Unauthorized trading and losses were reported, but the precise financial mechanism and beneficiary of any fees have not been established in the reviewed sources.
- **A specific exploit or attribution.** The exact entry point, initial access date, vulnerabilities, persistence mechanisms and attacker identity remain unresolved in the notices reviewed.

The first notice's cautious language and later confirmation of exfiltration should be read chronologically, rather than quoting the early notice as proof that no data was stolen.

# Extortion strategy and impact

This was more than a service outage. The pressure combined **financial harm**, **privacy threats** and **threatened disruption of personal devices**. Customers' losses and fear could, in turn, increase pressure on the provider to pay. This is an analytical description of the coercion pattern, not evidence of every attacker claim.

The distinction between **data extortion** and **ransomware** matters: stolen information can be used for blackmail without encrypting anything. Likewise, an attacker can threaten additional access they do not actually possess. Publication of genuine data would prove possession of that data, not every other capability advertised.

GMO's refusal rests on two stated arguments: payment would not guarantee deletion or prevent misuse, and it would fund further criminal activity. Nevertheless, refusal does not eliminate the harm to already exposed customers; containment, direct support and compensation remain separate responsibilities.[^twelfth]

# GMO's response and compensation

**Containment and rebuilding.** GMO stopped the affected servers and network connections, asked financial firms to block relevant access and terminate sessions, and announced a security-architecture overhaul. Existing customers wishing to continue would be offered an alternative service on an independent cloud platform, **free for six months**, with informed consent rather than automatic migration.[^fourth]

**Customer payments are not one blanket guarantee:**

| Measure | Announced scope |
| --- | --- |
| **¥5,000 goodwill payment** | For all current customers of the affected service, regardless of financial loss; separate from trading-loss compensation. |
| **Unauthorized-trading compensation** | Realized trading losses and fees that GMO determines resulted from this breach. Ordinary market losses, hypothetical profits and other indirect damages are excluded. Broker refunds are deducted to avoid double compensation. |
| **Additional disclosure-related payment** | The 27 October notice lists ¥10,000 for basic identity/contact information, ¥15,000 for financial/authentication information and ¥25,000 for highly private/sensitive information, subject to GMO confirming the disclosure. It also states a **¥3 million cap per disclosure**; that cap should not be read as an automatic ¥3 million entitlement. |

The category amounts do not by themselves explain how the ¥3 million maximum would be reached; the notice should be consulted for clarification or revisions rather than inventing a calculation. Additional support for disclosure-related harm is described separately.[^fourth][^twelfth]

GMO said it would explain the initial payment and alternative-service arrangements by **30 October, 23:59**, and the trading-loss application process by **6 November**. These are announced deadlines, not evidence that payments or migration have already occurred.[^fourth]

**Investigation reward, not ransom.** The new **GMO Cybercrime Bounty** has a **US$1 million aggregate ceiling across recipients** and is funded by the parent company. It seeks lawfully obtained, verifiable information that helps identify or apprehend those involved or solve the case. It explicitly excludes unauthorized intrusion, purchasing stolen data and vigilante retaliation. Its amount must not be confused with the separate US$1 million extortion demand.[^twelfth]

# Government involvement and broader significance

GMO asked Japan to treat the case as a first application of **Active Cyber Defense**: state-led measures to identify and neutralize serious cyberthreat infrastructure, going beyond each private company defending its own network. **The verified fact is GMO's request**, not confirmation that the government launched an operation against the attackers.[^fourth]

On 26 October, the Japanese government held a ministerial cybersecurity meeting amid a broader series of corporate attacks and concerns over financial damage. That context explains the public-policy significance, but does not establish that these separate incidents shared an attacker.[^japantimes]

The case illustrates three broader issues:

- **Concentrated infrastructure risk:** one provider incident can expose many customers whose cloud desktops have access to separate financial institutions.
- **Responsibility across systems:** provider remediation, broker-side session revocation and customer-device investigation address different parts of the problem; none substitutes for the others.
- **Governance as well as technology:** reports of prior internal warnings raise questions about remediation priorities and escalation. They do not, without a technical postmortem, establish exactly which ignored issue enabled the intrusion.[^sankei]

# Protective guidance issued to affected customers

These summarize GMO's incident-specific instructions as of the update above, not a universal response procedure for every cyberattack.[^second][^sixth][^eighth][^tenth]

1. **Use a separate, trusted device** to change trading and other potentially exposed passwords, including reused credentials. Explicitly revoke **all active sessions** through the broker or service provider; changing passwords alone may not disconnect an attacker.
2. **Review trades and balances**, report unfamiliar activity to the broker, and preserve transaction records and other evidence needed for investigation or compensation.
3. **Enable MFA where available**, inspect registered devices and linked applications, and remove unfamiliar forwarding rules or browser extensions. GMO advised against turning browser synchronization back on before checks were complete.
4. **Run full malware scans and back up important files while disconnected from the network.** GMO additionally instructed affected users to disconnect and power down PCs around the threatened attack. A clean scan alone is not proof that a device was never compromised.
5. **Avoid purported leak sites and recovery scams.** Do not spread victim data or links to it. Verify messages through official sites and use the [official support channel](https://help.onamae.com/contact/), not unsolicited links or callers.

# Learn more

- [GMO's detailed response notice](https://internet.gmo/news/article/258) — primary source for the latest response, disclosure-related support and the investigation reward; check its timestamp because the page may change.
- [Onamae.com incident-notice archive](https://www.onamae.com/news/list?c=information&s=DC) — follow the numbered updates to see how the findings evolved.
- [Onamae.com Desktop Cloud](https://www.onamae-desktop.com/) — explains the product, VPS usage and automated trading; useful technical context, but also the provider's marketing material.
- [Japan Forward / Sankei: GMO seeks government help](https://japan-forward.com/gmo-seeks-government-help-cyberattack-cloud-service/) — accessible English-language reporting on the government request and internal-warning controversy.

# References

Primary notices establish what GMO has acknowledged or promised, not an independent final forensic account. News reports add context; attacker claims remain claims. No leaked dataset or victim-identifying page is needed to understand this incident.

[^first]: [Onamae.com, first incident notice, 21 October 2026](https://www.onamae.com/news/article/11584).
[^second]: [Onamae.com, second notice, 22 October 2026](https://www.onamae.com/news/article/11593).
[^fourth]: [Onamae.com, fourth notice: compensation, replacement infrastructure and government request, 24 October 2026](https://www.onamae.com/news/article/11598).
[^sixth]: [Onamae.com, sixth notice: device checks, backups and account protection, 26 October 2026](https://www.onamae.com/news/article/11609).
[^eighth]: [Onamae.com, eighth notice: precautions before the threatened noon attack, 27 October 2026](https://www.onamae.com/news/article/11611).
[^tenth]: [Onamae.com, tenth notice: publication confirmed, ransomware unconfirmed as of 13:55, 27 October 2026](https://www.onamae.com/news/article/11613).
[^twelfth]: [GMO Internet, twelfth notice, updated 27 October 2026 at 19:10](https://internet.gmo/news/article/258).
[^corporate]: [GMO Internet corporate overview](https://internet.gmo/company/); [GMO Internet Group corporate site](https://group.gmo/).
[^product]: [Onamae.com Desktop Cloud product page and incident warning](https://www.onamae-desktop.com/), consulted 27 October 2026.
[^nikkei]: [Nikkei, threat against customer PCs and 27 October deadline, 25 October 2026](https://www.nikkei.com/article/DGXZQOUC250PP0V21C26A0000000/) — publicly accessible excerpt; full article paywalled.
[^itmedia]: [ITmedia NEWS via Yahoo Japan, customer-device investigation and successive ransom demands, 27 October 2026](https://news.yahoo.co.jp/articles/092acc56d6447f64fa9dbab2aff4f89401af169e).
[^sankei]: [The Sankei Shimbun / Japan Forward, “GMO Seeks Government Help After Cyberattack on Cloud Service”](https://japan-forward.com/gmo-seeks-government-help-cyberattack-cloud-service/).
[^japantimes]: [The Japan Times, Japanese government's cybersecurity response, 26 October 2026](https://www.japantimes.co.jp/news/2026/10/26/japan/japan-government-cybersecurity/) — accessible opening section.

Tags: #cybersecurity #data-breach #Japan