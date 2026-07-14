# Crypto Custody Due Diligence Questionnaire and Review Skill

An open-source methodology from [Executive Risk Services](https://executiveriskservices.com) for evaluating the security of crypto custody, wallet, and key management vendors. Built by practitioners who have run this diligence against real vendors, and who have seen what happens when it is skipped.

The problem this solves: custody vendor DDQ answers are usually written by marketing and reviewed by legal. "Bank-grade security," a certification with an unstated scope, and a policy that nobody enforces will all read as passing answers to a generic questionnaire. This methodology is built to find what is actually implemented, what is aspirational, and what is being hidden.

## What is in this repository

**`template/ERS-Crypto-Custody-DDQ-Template-v2.1.xlsx`** - A 68-control questionnaire sent to the vendor. Every control cites its framework source: NIST 800-63B, NIST SP 800-52/57/61/88, NIST CSF 2.0, NIST SSDF, NIST SP 800-53, DoD 8500, ISO 27001/27002, ISO 31030, ISO 22361, CIS Controls, CCSS, WebTrust, the BMA Custody Code, DORA, ANSI/ASIS EP.1, UK NPSA guidance, and FATF Recommendation 16. Includes vendor instructions, an example answer showing the expected specificity, and the scoring rubric so vendors know how they will be graded.

**`skill/`** - A Claude skill (`ers-custody-ddq-review.skill`) that scores completed questionnaires. Drop a vendor's completed DDQ into Claude with the skill installed and it produces a full review workbook: weighted 0-5 scoring per control, marketing-language detection with the offending phrases quoted, red flags, kill criteria, an approve / conditional / do-not-proceed recommendation, and a vendor-ready follow-up letter demanding numbers, named mechanisms, documents, exception lists, or scenario walkthroughs.

## The control set

| Section | Controls | Covers |
|---|---|---|
| A-I | 1-32 | Access control, identity, key management, system security, monitoring, SDLC, BCP/DR, physical security, training, third-party access |
| J | 33-37 | Transaction authorization: insider collusion threshold, whitelisting governance, human-readable signing verification (no blind signing), value tiers, policy engine change control |
| K | 38-40 | MPC specifics: protocol provenance, share isolation and refresh, key materialization |
| L-M | 41-44 | Key ceremony governance, hardware supply chain, build integrity, CI/CD secrets |
| N | 45-48 | Asset segregation and bankruptcy remoteness, insurance, proof of reserves, regulatory standing |
| O | 49-50 | Duress controls, client holdings confidentiality |
| P | 51-52 | Deposit finality, smart contract and upgrade keys |
| Q | 53-64 | Standards-sourced additions: key compromise policy, rotation and cryptoperiods, key inventory, TLS, environment segregation, change management, offboarding and keyholder revocation, EDR, IR testing, governance, cloud concentration and exit strategy, sanctions and Travel Rule |
| R | 65-68 | Physical security of personnel with asset movement authority: keyholder exposure management, travel risk management (ISO 31030), kidnap/extortion crisis response (ISO 22361), secure areas and two-person integrity |

Section R exists because the threat is real: individuals who can move digital assets are targets for physical coercion, kidnap, and extortion. A custody program that stops at the firewall has not finished the threat model.

## How reviews are scored

Every answer gets an anchored 0-5 score. 0: refused. 1: marketing. 2: policy claimed without enforcement. 3: implementation described with gaps. 4: implementation with evidence. 5: independently verified. Scores are weighted by inherent risk (High 3, Medium 2, Low 1). Certifications are scored on demonstrated scope, never on the name of the standard. Some findings are kill criteria regardless of the total, including an insider collusion threshold of one in any operational mode and third-party access to signing-capable key material without compensating quorum.

The single most important question in custody diligence is control 33: the minimum number of people who must conspire to move funds, in normal operations and in disaster recovery. If a review does not surface a clear answer to that, the review is not done.

## Using the skill

1. Download `skill/ers-custody-ddq-review.skill`.
2. In Claude (Pro, Max, Team, or Enterprise with code execution enabled): Customize > Skills > upload the file. Team/Enterprise owners can provision it organization-wide from Organization settings > Skills.
3. Send the template to your vendor. When their completed workbook comes back, attach it in a chat and ask Claude to run the custody DDQ review.
4. Output is a scored review workbook with an executive summary, per-control detail, red flags, coverage gaps, and a follow-up letter you can send as-is.

Review the skill contents before enabling, as you should with any skill from any source.

## License and attribution

- The questionnaire, control set, scoring rubric, and template are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You may use, adapt, and redistribute them, including commercially, provided you give attribution to Executive Risk Services. See `LICENSE-CC-BY-4.0.md`.
- The Claude skill (instructions and bundled files) is licensed under **Apache License 2.0**. See `LICENSE-APACHE-2.0.txt`.
- The Executive Risk Services name, wordmark, and woven-sphere emblem are trademarks of Executive Risk Services and are **not** licensed. Derivatives must not use them or imply ERS endorsement. See `NOTICE.txt`.

Suggested attribution: "Based on the Executive Risk Services Crypto Custody DDQ methodology (executiveriskservices.com), CC BY 4.0."

## Disclaimer

This material is a security assessment methodology, not legal, financial, or insurance advice. Scores and recommendations produced with it are inputs to your own risk decision, made on your own responsibility. No warranty of any kind is provided; see the license texts.

## About

Executive Risk Services is a security and risk advisory firm serving executives and principals in digital assets, finance, and technology. Contact: info@executiveriskservices.com
