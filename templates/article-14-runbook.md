# CRA Article 14 Reporting Runbook

A fill-in template for reporting under [Article 14](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_14) of the Cyber Resilience Act. Copy it, fill in the blanks and rehearse it before you need it. It summarizes the regulation and is not legal advice.

Back to [Awesome CRA Compliance Tools](../README.md)

## 1. Set up before an event

| Item | Your answer |
|---|---|
| Person who decides an event is reportable | |
| Deputy, for nights, weekends and holidays | |
| Person who submits the report | |
| Reporting platform access confirmed on | |
| Coordinating CSIRT | |
| EU countries where each product is sold (link) | |
| SBOM location for every released version (link) | |
| Legal contact | |
| Customer communication contact | |

## 2. Is it reportable?

**Actively exploited vulnerability.** Is there reliable evidence that someone malicious has exploited a vulnerability in your product without the owner's permission?

**Severe incident.** Did an incident:

- harm, or could it harm, the product's ability to protect the availability, authenticity, integrity or confidentiality of sensitive or important data or functions? or
- lead, or could it lead, to malicious code being introduced or run in the product or in a user's systems?

If either answer is yes, or you are unsure, call the decision maker now. Write down the time you became aware, because both early deadlines run from it.

**Became aware at (date, time, time zone):** ____________________

## 3. Deadlines

| Report | Exploited vulnerability | Severe incident |
|---|---|---|
| Early warning | 24 hours after becoming aware | 24 hours after becoming aware |
| Notification | 72 hours after becoming aware | 72 hours after becoming aware |
| Final report | 14 days after a fix or mitigation is available | One month after the 72-hour notification |

## 4. Early warning (24 hours)

- Product and versions:
- Type: exploited vulnerability / severe incident
- EU countries where the product is available, as far as you know:
- Incidents only: do you suspect unlawful or malicious acts? yes / no

Send what you know. Do not hold the early warning back to finish the investigation.

## 5. Notification (72 hours)

**Exploited vulnerability**

- General information about the product:
- General nature of the vulnerability and the exploit:
- Corrective or mitigating measures you have taken:
- Measures users can take:
- How sensitive you consider this information:

**Severe incident**

- General nature of the incident:
- Initial assessment:
- Corrective or mitigating measures you have taken:
- Measures users can take:
- How sensitive you consider this information:

## 6. Final report

**Exploited vulnerability** (14 days after a fix or mitigation is available)

- Description, severity and impact:
- Malicious actor, if known:
- Security update or other corrective measure:

**Severe incident** (one month after the notification)

- Detailed description, severity and impact:
- Type of threat or likely root cause:
- Mitigation applied and still in progress:

## 7. Tell users

You must also inform affected users, and where appropriate all users, including what they can do to reduce the risk. A machine-readable advisory helps: see [Secvisogram](https://github.com/secvisogram/secvisogram).

- Advisory link:
- Sent on:

## 8. Rehearse

Run this twice a year. Pick a component from a real SBOM, start the clock, and see how long it takes to answer three questions:

1. Which products and versions contain it?
2. In which EU countries are they sold?
3. Who is allowed to press submit?

If the answers take longer than a few hours, fix that first.
