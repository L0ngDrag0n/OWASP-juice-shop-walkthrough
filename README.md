# OWASP Juice Shop Walkthrough

A university Complex Computing Problem (CCP) project examining web application security in an authorized local OWASP Juice Shop lab. The assessment maps observed weaknesses to the OWASP Top 10 (2021) and proposes practical network and application defenses.

![Juice Shop lab storefront](screenshots/01-storefront.png)

## Project overview

- Docker-based local lab and manual browser testing
- Vulnerability identification, evidence collection and risk assessment
- SQL injection, administrator access, DOM XSS, exposed files and file-filter bypass
- Network security policy, proposed secure architecture, incident response and recovery
- Academic CCP report, security assessment report and presentation

## Quick start

Install Docker with Docker Compose, clone or download this repository, then run from the repository directory:

```bash
docker compose up -d
```

Open <http://localhost:3000>. The supplied Compose configuration binds the vulnerable application to the local loopback interface only. Do not expose it to the Internet or use real credentials. The original assessment documents report v20.4.0-SNAPSHOT; the Compose file uses the upstream `latest` tag for convenience, so the version and challenge inventory may differ.

To stop the lab:

```bash
docker compose down
```

## Evidence and findings

| Finding | OWASP 2021 | Evidence |
| --- | --- | --- |
| SQL injection login bypass | A03 Injection | [Login input](screenshots/02-login-input.png), [Admin login](screenshots/03-admin-login.png) |
| Administrative section reached | A01 Broken Access Control (related) | [Administration](screenshots/04-administration.png) |
| Exposed FTP directory listing | A05 Security Misconfiguration | [Directory](screenshots/05-ftp-directory.png) |
| DOM XSS | A03 Injection | [Challenge result](screenshots/06-dom-xss.png) |
| Forgotten developer backup and Poison Null Byte | A01/A05 (related) | [Score Board](screenshots/07-scoreboard.png) |

The supplied scoreboard shows six of 192 challenges solved, not ten independently verified OWASP categories. The administrative screenshot follows administrator login; it does not independently demonstrate that a normal user can access that area. Other risks discussed in the original documents require additional verification. The proposed network defenses are designs, not completed or independently tested deployments.

See [the walkthrough](docs/WALKTHROUGH.md) and [CCP report](reports/OWASP_JuiceShop_CCP_Report.pdf) for the analysis and recommendations.

## Project files

| Folder | Contents |
| --- | --- |
| `reports/` | Final CCP report (PDF and DOCX) and original assessment (DOCX) |
| `presentation/` | Original PowerPoint presentation |
| `screenshots/` | Seven original lab screenshots |
| `diagrams/` | Actual lab and proposed security diagrams, including editable Graphviz sources |
| `docs/` | Walkthrough, scope and remediation notes |
| `compose.yaml` | Local-only Juice Shop deployment configuration |

## Team

- Farhan Saifullah
- M. Ameer Hamza

Network Security semester project, Faculty of Computing, Riphah International University.

## Ethical use and attribution

For educational use in authorized, isolated labs only. OWASP Juice Shop is an upstream open-source project maintained by its contributors; this repository contains assessment documentation and a deployment configuration, not a fork or original implementation of Juice Shop. No new license is asserted for the student materials.

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Top 10 (2021)](https://owasp.org/Top10/2021/)
- [Official Juice Shop guide](https://pwning.owasp-juice.shop/)
