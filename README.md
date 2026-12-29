# Awesome CRA Compliance Tools

CRA compliance tools help manufacturers meet the EU Cyber Resilience Act, Regulation (EU) 2024/2847. This list is organized by obligation: find the duty you need to meet, then the tools and templates that help with it. Reporting has applied since **11 September 2026**. The main obligations apply from **11 December 2027**.

> **Who maintains this:** Isaac ([@webbedgem](https://github.com/webbedgem)), who works in marketing at [Finite State](https://finitestate.io), a vendor of commercial product security software. Finite State sells a product in this space, so its links are marked † and held to the same [inclusion rules](CONTRIBUTING.md) as everyone else's. Competitors are listed. Corrections and additions are welcome by pull request.
>
> This is not legal advice, and no tool makes a product compliant by itself. The [regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847) is the only authoritative text.

**Use now:** [Compliance checklist](checklist.md) · [Article 14 reporting runbook](templates/article-14-runbook.md) · [Vulnerability disclosure policy template](templates/vulnerability-disclosure-policy.md)

## Contents

- [Which tool for which obligation?](#which-tool-for-which-obligation)
- [Risk assessment and threat modeling](#risk-assessment-and-threat-modeling)
- [SBOM tools for the CRA](#sbom-tools-for-the-cra)
- [Finding vulnerabilities](#finding-vulnerabilities)
- [Security testing](#security-testing)
- [Secure updates](#secure-updates)
- [Disclosure and advisories](#disclosure-and-advisories)
- [Article 14 reporting](#article-14-reporting)
- [Commercial CRA compliance software](#commercial-cra-compliance-software)
- [Official sources and guides](#official-sources-and-guides)
- [Dates and penalties](#dates-and-penalties)
- [FAQ](#faq)

## Which tool for which obligation?

| Obligation | Where it is in the CRA | Start with |
|---|---|---|
| Assess cybersecurity risk | [Article 13](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_13) | Threat Dragon, pytm |
| Draw up an SBOM | [Annex I, Part II(1)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | Your build system's SBOM output, Syft, sbomqs |
| Release without known exploitable vulnerabilities | [Annex I, Part I(2)(a)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | OSV-Scanner, Grype, vexctl |
| Fix vulnerabilities through the support period | [Annex I, Part II(2)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | Dependency-Track |
| Test security regularly | [Annex I, Part II(3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | EMBA, OWASP ISTG |
| Publish fixed vulnerabilities | [Annex I, Part II(4)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | Secvisogram |
| Run a disclosure policy with a contact address | [Annex I, Part II(5) and (6)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | security.txt, the [policy template](templates/vulnerability-disclosure-policy.md) |
| Distribute updates securely | [Annex I, Part II(7)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#anx_I) | RAUC, SWUpdate, Mender |
| Report exploited vulnerabilities and severe incidents | [Article 14](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_14) | The [reporting runbook](templates/article-14-runbook.md) |

## Risk assessment and threat modeling

- [OWASP Threat Dragon](https://github.com/OWASP/threat-dragon) - Diagram-based threat modeling for desktop and web.
- [pytm](https://github.com/izar/pytm) - Threat models written in Python, easy to keep with the code.
- [Threagile](https://github.com/Threagile/threagile) - Threat models written in YAML.

## SBOM tools for the CRA

- [Syft](https://github.com/anchore/syft) - SBOMs from container images and filesystems.
- [cdxgen](https://github.com/CycloneDX/cdxgen) - SBOMs from application source in many languages.
- [meta-cyclonedx](https://github.com/iris-GmbH/meta-cyclonedx) - SBOM and VEX output for Yocto builds.
- [esp-idf-sbom](https://github.com/espressif/esp-idf-sbom) - SBOMs for ESP-IDF projects.
- [sbomqs](https://github.com/interlynk-io/sbomqs) - Checks SBOMs against BSI TR-03183-2, the German guideline written with the CRA in mind.
- [NTIA Conformance Checker](https://github.com/spdx/ntia-conformance-checker) - Checks SPDX files, including against BSI TR-03183-2.

For what the law asks of an SBOM, see the [CRA SBOM guide](https://finitestate.io/blog/eu-cra-sbom-technical-documentation-guide) †. For more tools and tested commands, see [Awesome SBOM Tools](https://github.com/webbedgem/awesome-sbom-tools).

## Finding vulnerabilities

- [Dependency-Track](https://github.com/DependencyTrack/dependency-track) - Re-checks the SBOMs of shipped products as new vulnerabilities appear.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Matches dependencies and SBOMs against the OSV database.
- [Grype](https://github.com/anchore/grype) - Scans SBOMs, images and filesystems.
- [dep-scan](https://github.com/owasp-dep-scan/dep-scan) - Shows which known vulnerabilities your code reaches.
- [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Known exploited vulnerabilities. A useful early signal for Article 14, though not the legal test.

## Security testing

- [EMBA](https://github.com/e-m-b-a/emba) - Automated firmware security analysis with a report.
- [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) - Test cases for connected devices.
- [OWASP ISVS](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) - Verification requirements for IoT products, currently a release candidate.

## Secure updates

- [RAUC](https://github.com/rauc/rauc) - Update controller for embedded Linux.
- [SWUpdate](https://github.com/sbabic/swupdate) - Software update framework for embedded Linux.
- [Mender](https://github.com/mendersoftware/mender) - Over-the-air update manager with a client and server.
- [Eclipse hawkBit](https://github.com/eclipse-hawkbit/hawkbit) - Back end for rolling out updates to device fleets.
- [MCUboot](https://github.com/mcu-tools/mcuboot) - Secure bootloader for 32-bit microcontrollers.
- [python-tuf](https://github.com/theupdateframework/python-tuf) - Reference implementation of The Update Framework.

## Disclosure and advisories

- [security.txt](https://github.com/securitytxt/security-txt) - Standard file for publishing a security contact.
- [dioterms](https://github.com/disclose/dioterms) - Open source vulnerability disclosure policy terms.
- [Secvisogram](https://github.com/secvisogram/secvisogram) - Editor for CSAF security advisories.
- [CSAF validator service](https://github.com/secvisogram/csaf-validator-service) - Validates CSAF documents.
- [CSAF tools](https://github.com/gocsaf/csaf) - Publish, download and check CSAF advisories.
- [vexctl](https://github.com/openvex/vexctl) - States whether a vulnerability affects your product.
- [Vulnerability-Lookup](https://github.com/vulnerability-lookup/vulnerability-lookup) - Correlates vulnerabilities across sources and supports publishing your own.

## Article 14 reporting

Reports go through the single reporting platform run by ENISA, to the coordinating CSIRT and ENISA at the same time.

- [Reporting runbook](templates/article-14-runbook.md) - Roles, clocks and fill-in forms for each notification. In this repo.
- [PSIRT obligations checklist](https://github.com/ossf/wg-globalcyberpolicy/blob/main/documents/CRA/checklists/PSIRT_Obligations_Checklist.md) - OpenSSF checklist for manufacturer security teams.
- [CRA reporting readiness checklist](https://finitestate.io/blog/cra-reporting-readiness-checklist) † - Preparing people and process.

## Commercial CRA compliance software

Listed alphabetically. Inclusion is not an endorsement. Confirm current features and pricing with each vendor.

| Platform | Focus |
|---|---|
| [Black Duck](https://www.blackduck.com) | Software composition analysis and application security testing |
| [CRACI](https://craci.com) | Build-time SBOMs and vulnerability tracking |
| [Cybellum](https://cybellum.com) | Product security for device and vehicle manufacturers |
| [Finite State](https://finitestate.io/cra) † | SBOM, vulnerability and compliance evidence for connected products and firmware |
| [FOSSA](https://fossa.com) | License compliance and SBOM management |
| [ONEKEY](https://www.onekey.com) | Firmware analysis and product compliance |
| [Snyk](https://snyk.io) | Developer-focused dependency security with SBOM export |

**Questions to ask any vendor:** Can it analyze what you ship, and not only your source? Does it keep an SBOM per released version? Can it tell you within hours which products contain a component? Can you export the evidence if you leave?

## Official sources and guides

- [Regulation (EU) 2024/2847](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847) - Full legal text.
- [CRA implementation page](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation) - European Commission tracker for guidance and standards.
- [BSI TR-03183](https://www.bsi.bund.de/dok/TR-03183-en) - German guideline on general requirements, SBOMs and vulnerability reports.
- [Awesome CRA Compliance](https://github.com/cra-compliance-lab/awesome-cra-compliance) - The most complete list for legislation, standards and conformity assessment. Start there for anything that is not a tool.
- [CRA Hub](https://github.com/orcwg/cra-hub) - FAQ for open source projects and the companies that use them.
- [ENISA Secure by Design playbooks](https://github.com/enisaeu/enisa-sbd-playbook) - Short playbooks for smaller companies.
- [EU CRA guide](https://finitestate.io/eu-cyber-resilience-act-guide) † - Overview for connected-device manufacturers.

## Dates and penalties

| Date | What applies |
|---|---|
| 10 December 2024 | The CRA enters into force |
| 11 June 2026 | Rules on conformity assessment bodies |
| 11 September 2026 | Reporting under Article 14, including for products already on the market |
| 11 December 2027 | Everything else |

Fines reach €15 million or 2.5% of worldwide annual turnover, whichever is higher, for breaches of the essential requirements or of Articles 13 and 14 ([Article 64](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_64)).

## FAQ

**What are CRA compliance tools?**
Software that helps produce the evidence the CRA asks for: risk assessments, SBOMs, vulnerability records, test reports, advisories and updates. Most manufacturers need several, because no single tool covers design, build, shipping and reporting.

**Can I comply using only open source tools?**
Much of the technical work, yes. You still need people to assess risk, decide what to fix, write the technical documentation and handle reports. Budget for that time.

**Do I need a tool if my product has no source code from suppliers?**
You need a way to look inside what they deliver. You are expected to exercise due diligence on third-party components ([Article 13(5)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202402847#art_13)), and binary analysis is one way to check a supplier's claims.

## More lists

- [Awesome SBOM Tools](https://github.com/webbedgem/awesome-sbom-tools) - Generate, check, merge and monitor SBOMs.
- [Awesome Firmware Security and Analysis Tools](https://github.com/webbedgem/awesome-firmware-security-tools) - Unpack, analyze, emulate and harden firmware.
- [Awesome Reachability Analysis Tools](https://github.com/webbedgem/awesome-reachability-analysis-tools) - Work out which vulnerabilities your code can hit.

## Contributing

Read the [contribution rules](CONTRIBUTING.md), then open a pull request.

## License

Released under [CC0 1.0](LICENSE). GitHub links and project activity last checked on 29 December 2026.
