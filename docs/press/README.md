# OpenClear press kit

For reporters, analysts and directory editors. Everything here may be quoted or reprinted.
Figures are for version 1.35.0, released October 31, 2026.

## In one sentence

OpenClear is free, open-source positive pay software that lets a bank stop a forged check or
an unauthorized ACH debit before it is paid.

## Descriptions

**Short (10 words).** Open-source positive pay for banks: checks and ACH debits.

**Medium (50 words).** OpenClear is open-source positive pay software for banks and credit
unions. A business tells its bank which checks it wrote and who may debit its account.
OpenClear compares each payment against that list and sends what doesn't match to a person
to decide. There is no license fee.

**Long (100 words).** OpenClear is open-source positive pay software for banks and credit
unions. A business tells its bank which checks it wrote and which companies may debit its
account. OpenClear compares every check and ACH debit against that list. What doesn't match
goes to a person, who pays it or returns it before the deadline. One installation serves
many banks, and each bank serves many business customers. Every action is recorded in a
signed log that shows any later change. The bank runs the software on its own servers and
can read all of the code. It is licensed under the AGPL, and there is no license fee.

## What positive pay is

A thief steals a check from the mail, changes the name or the amount, and deposits it.
Without positive pay, the bank pays it. The business finds out when it reads its statement.

With positive pay, the business sends the bank a list of the checks it wrote. When a check
arrives, the bank looks it up. If the number, amount or payee is wrong, the bank holds the
check and asks the business. The business says pay or return. The same works for ACH: the
business names the companies allowed to debit its account, and the bank questions the rest.

## Why it matters

- Banks filed more than 680,000 suspicious activity reports for check fraud in 2022, nearly
  twice the number filed in 2021.
  ([FinCEN, February 27, 2023](https://www.fincen.gov/news/news-releases/fincen-alert-nationwide-surge-mail-theft-related-check-fraud-schemes-targeting))
- In 2024, 63 percent of organizations were hit by check fraud or an attempt at it, more
  than by any other kind of payment.
  ([Association for Financial Professionals, April 15, 2025](https://www.financialprofessionals.org/about/learn-more/press-releases/Details/survey-79-percent-of-organizations-were-victims-of-attempted-or-actual-payments-fraud-activity-in-2024))

## Facts

| | |
|---|---|
| **Name** | OpenClear. One word, capital O, capital C. Called PosPay until September 2026. |
| **What it is** | Positive pay software for banks and credit unions |
| **Payments covered** | Checks and ACH debits |
| **First code** | July 22, 2026 |
| **Current version** | 1.35.0, October 31, 2026 |
| **Price** | Free. No license fee. |
| **License** | GNU AGPL 3.0 or later. The client SDKs are Apache 2.0. |
| **Where it runs** | On the bank's own servers or cloud account, or a service provider's |
| **Database** | PostgreSQL. SQLite for a small installation. |
| **File formats** | NACHA files, X9.37 image cash letters, CSV lists of issued checks |
| **Sign-in** | Passwords with security keys or passkeys. Single sign-on by OIDC or SAML 2.0. |
| **For developers** | A JSON API, with SDKs for Python, TypeScript and .NET |
| **Automated tests** | More than 1,900 |
| **Source code** | [github.com/chaffed/OpenClear](https://github.com/chaffed/OpenClear) |
| **Website** | [openclear.org](https://openclear.org/) |
| **Free sandbox** | [demo.openclear.org](https://demo.openclear.org/ui/sandbox) |

## What it does

- **Checks.** Compares each presented check with the customer's list by number and amount,
  and by payee when the name can be read from the image. Reads X9.37 files and shows the
  check image to the person deciding.
- **ACH.** Lets a customer name who may debit its account. Holds the rest.
- **Reverse positive pay.** For a customer that sends no list: it reviews every check, and
  what it doesn't return by the cut-off is paid.
- **Decisions on a deadline.** The customer pays or returns each exception before the bank's
  cut-off. If nobody decides, the default the bank chose applies.
- **Checks cashed at a branch.** A teller system can ask OpenClear whether a check is good
  before handing over cash.
- **Fraud scoring.** A model scores each exception. It learns from the decisions people
  make, and the bank can test it against past files.
- **Online banking.** A bank can show OpenClear inside its own online banking pages.

## How it is secured

- **A log that shows tampering.** Every action is written to a log. Each entry is signed
  and tied to the entry before it. If someone alters or removes one, the check fails.
- **Banks kept apart by the database.** PostgreSQL itself refuses to show one bank's rows
  to another bank's session.
- **Two people for sensitive changes.** A bank can require a second person to approve
  decisions and settings changes.
- **Measured against a public standard.** OpenClear meets 215 of the 242 applicable
  requirements of OWASP ASVS 5.0. The [crosswalk](../compliance/asvs.md) lists each
  requirement with its evidence, including the ones not met.
- **A parts list with every release.** Each release carries a software bill of materials.
- **Scanned on every change.** CodeQL, Bandit, gitleaks, pip-audit and OWASP ZAP run before
  code is merged.

## For a bank's risk and audit staff

The [compliance pages](../compliance/README.md) map OpenClear to the guidance a bank is
examined against: the FFIEC IT Examination Handbook, the Nacha Operating Rules, the 2023
interagency guidance on third-party risk, SR 11-7 on model risk, NIST CSF 2.0 and New York
DFS Part 500. They include a due-diligence pack. They are not legal advice.

## Who made it

Stephen W. built OpenClear, after 20 years in bank systems, payments and check processing.
Stephen is not a programmer. The code was written with Claude Code, an AI coding tool
from Anthropic.

In Stephen's words:

> "This is the positive pay system I always wanted to run. It has security controls I have
> never seen in a commercial one."

> "Banking software has fallen behind. I built OpenClear to show what it could be."

## Try it

Go to [demo.openclear.org](https://demo.openclear.org/ui/sandbox) and start a sandbox bank.
It takes about a minute. The bank comes with sample checks, ACH payments and exceptions,
and an API client. Use made-up data only. Each sandbox is erased after 30 days.

## Logos and screenshots

| File | Use |
|---|---|
| [openclear-banner.svg](../brand/openclear-banner.svg) | The logo with the name |
| [openclear-badge.svg](../brand/openclear-badge.svg) | The mark alone, for small spaces |
| [dashboard.png](../screenshots/dashboard.png) | A bank's dashboard |
| [exceptions.png](../screenshots/exceptions.png) | The queue of items waiting for a decision |
| [exception_detail.png](../screenshots/exception_detail.png) | One exception under review |
| [issued_items.png](../screenshots/issued_items.png) | A customer's list of issued checks |
| [ach_transactions.png](../screenshots/ach_transactions.png) | ACH debits |
| [audit_log.png](../screenshots/audit_log.png) | The action log |

Every screenshot has a dark version with `_dark` in its name, in the
[screenshots folder](../screenshots/). The data in them is made up. The brand color is
`#4CC9F0`. You may use these images in coverage of OpenClear without asking.

## About OpenClear

OpenClear is open-source positive pay software for banks and credit unions. It checks every
check and ACH debit against what the bank's business customers expect, and it sends what
doesn't match to a person to decide. It was built by a banker with 20 years in payments
and check processing. The code is free under the AGPL at github.com/chaffed/OpenClear, and
anyone can try it at demo.openclear.org.

## Contact

Stephen W.
[press@openclear.org](mailto:press@openclear.org)

Security reports go through [SECURITY.md](../../SECURITY.md), not this address.
