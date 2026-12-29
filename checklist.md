# Cyber Resilience Act Checklist for Manufacturers

A working checklist for CRA compliance, with a reference for each item. The wording here is a summary, so check the [regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847) before you rely on it. This is not legal advice.

Back to [Awesome CRA Compliance Tools](README.md)

## 1. Scope

- [ ] List every product with digital elements you make available in the EU ([Article 2](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_2))
- [ ] Record any exclusion you rely on, and why
- [ ] Confirm your role for each product: manufacturer, importer or distributor
- [ ] Check each product against the important and critical categories ([Annex III](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_III), [Annex IV](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_IV))

## 2. Reporting (applies since 11 September 2026)

- [ ] Name who decides that a vulnerability is actively exploited, including out of hours
- [ ] Confirm access to the single reporting platform and your coordinating CSIRT ([Article 14](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_14), [Article 16](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_16))
- [ ] Fill in the [reporting runbook](templates/article-14-runbook.md) and rehearse the deadlines below
- [ ] Cover products already on the market ([Article 69](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_69))

| Event | Early warning | Notification | Final report |
|---|---|---|---|
| Actively exploited vulnerability | 24 hours | 72 hours | 14 days after a fix or mitigation is available |
| Severe incident affecting product security | 24 hours | 72 hours | One month after the notification |

The 24-hour and 72-hour clocks both start when you become aware.

## 3. Product requirements ([Annex I, Part I](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I))

- [ ] Cybersecurity risk assessment completed and documented
- [ ] No known exploitable vulnerabilities at release
- [ ] Secure default configuration, with a way to reset
- [ ] Security updates possible, automatic by default where applicable, with an opt-out
- [ ] Protection against unauthorized access
- [ ] Confidentiality and integrity of data protected
- [ ] Only necessary data processed
- [ ] Essential functions stay available, including under denial-of-service attack
- [ ] Limited impact on other devices and networks
- [ ] Reduced attack surface, including external interfaces
- [ ] Exploit mitigations that limit the effect of an incident
- [ ] Security-relevant activity recorded, with a user opt-out
- [ ] Users can securely delete their data and settings

## 4. Vulnerability handling ([Annex I, Part II](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I))

- [ ] SBOM in a common machine-readable format
- [ ] Vulnerabilities fixed without delay, with security updates kept separate from feature updates where feasible
- [ ] Regular security tests and reviews
- [ ] Fixed vulnerabilities disclosed publicly once an update is out
- [ ] Coordinated vulnerability disclosure policy in force ([template](templates/vulnerability-disclosure-policy.md))
- [ ] Contact address for vulnerability reports
- [ ] Secure update distribution
- [ ] Updates free of charge, with advisories. Tailor-made products for business users can agree otherwise
- [ ] Vulnerabilities found in third-party components reported to their maintainer ([Article 13(6)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_13))

## 5. Support period ([Article 13](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_13))

- [ ] Support period set and justified: at least five years, unless expected use is shorter
- [ ] End date, with month and year, shown at purchase
- [ ] Each security update kept available for at least 10 years, or the rest of the support period if longer

## 6. Documentation and conformity

- [ ] Technical documentation complete ([Annex VII](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_VII))
- [ ] User information complete ([Annex II](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_II))
- [ ] Conformity assessment route chosen ([Article 32](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_32), [Annex VIII](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_VIII))
- [ ] EU declaration of conformity signed and CE mark affixed
- [ ] Documentation kept for at least 10 years after market placement, or the support period if longer
