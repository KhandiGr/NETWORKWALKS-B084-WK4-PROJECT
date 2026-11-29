# Web Application Penetration Testing Report

**Prepared for:** Mediroza General Hospital  
**Assessment type:** External black-box penetration test  
**Evidence period:** 26–28 November 2026  
**Report date:** 28 November 2026  
**Version:** 1.1  
**Classification:** Sanitized portfolio copy — restricted evidence omitted

---

## 01. Executive Summary

An external black-box security assessment of Mediroza General Hospital's web application identified weaknesses in the protection of confidential information, application configuration and authentication-related responses. The assessment focused on whether an external user could discover sensitive resources, access protected documents and obtain confidential organizational information.

**Overall risk rating: HIGH.** Five confirmed findings were identified: two High, two Medium and one Low. A sixth finding, suspected authentication bypass with demonstrated portal access, is provisionally rated High and remains subject to validation. It is reported separately from the confirmed finding count.

The most significant finding was the exposure of a historical database backup containing staff and shareholder information. The evidence shows successful retrieval of the backup and inspection of records, including personal identifiers, contact details, salary information and ownership information. Manual testing of multiple username inputs resulted in access to the patient portal, as reported by the assessor. The subsequent portal and download screenshots corroborate the access outcome, but do not establish whether a valid credential pair was used. Three password-protected patient reports were downloaded and subsequently opened following password recovery. These outcomes indicate that document-level protection was insufficient against the tested recovery methods.

The demonstrated impact is primarily a loss of confidentiality. In a production healthcare environment, equivalent exposure could create privacy, fraud, reputational and regulatory risks. No live database compromise, data modification, service disruption or full infrastructure compromise was established by the evidence.

Management should prioritize removal of exposed backups, investigation of report-access authorization, and replacement of weak document protections. Detailed remediation and verification criteria are provided in Section 05.

## 02. Scope and Methodology

### 2.1 Assessment scope

| Item | Scope |
|---|---|
| Target | medirozahospital.com (Mediroza assessment environment) |
| Assessment perspective | External, black-box |
| Areas assessed | Public web resources, service exposure, patient and staff interfaces, document protection, legacy resources |
| Primary objective | Assess confidentiality and access-control weaknesses using externally observable evidence |
| Evidence basis | Supplied 33-page assessment record, containing 61 screenshots |

### 2.2 Methodology

The assessment progressed through external reconnaissance and service identification; review of HTTP responses and application configuration; manual authentication input testing using multiple username variations and access-control observations; assessment of downloaded document protection; and evaluation of legacy data exposure. Findings were classified according to demonstrated outcomes rather than automated scanner indications alone.

| Tools | Purpose |
|---|---|
| Kali Linux, WHOIS, Nmap | Environment preparation and external reconnaissance |
| cURL, web browser | HTTP response and application behavior assessment |
| sqlmap | Automated database-injection assessment |
| Networkwalks hash and dictionary tools, Johnny, John the Ripper, qpdf | Document protection assessment |
| wget and terminal inspection utilities | Backup retrieval and evidence inspection |

### 2.3 Limitations

- The engagement is documented as an authorized training environment; a signed rules-of-engagement document was not supplied for this report. No additional live testing was undertaken in preparing it.
- The assessment was black-box; source code, server configuration, authentication logs and user-role assignments were unavailable.
- Manual username input testing resulted in portal access according to the assessor. The successful credential pair, session state and account authorization were not independently verified.
- Automated injection assessments did not validate SQL injection. Rejected requests and inconsistent responses limited interpretation; the manual access outcome does not establish an injection mechanism.
- The original downloaded PDFs and database backup were not supplied for independent integrity or completeness verification. Findings rely on the recorded screenshots.
- No comprehensive assessment of infrastructure, internal systems or all application roles was established. Absence of a finding is not assurance that a control is secure.

## 03. Findings and Proof of Exploitation

### PT-01 — Public exposure of confidential database backup

**Severity:** High | **Status:** Confirmed | **Milestone:** 3 — Attack / cracking

**Affected asset:** Publicly accessible legacy web resources and historical database backup.

**Description:** A legacy SQL backup was accessible through the web application without evidence of an authentication requirement. The backup identified itself as an internal database export dated 2019 and contained staff and shareholder data.

**Proof and observed outcome:** The evidence shows the legacy directory listing, an HTTP 200 response and completed backup retrieval, followed by inspection of database definitions and populated records. Staff salary and personal information, as well as shareholder names and ownership fields, were displayed. This demonstrates actual disclosure, not merely discovery of a filename.

**Business impact:** Exposure could enable targeted phishing, identity misuse, disclosure of remuneration and ownership information, and unauthorized profiling of employees and shareholders. Historical records remain potentially sensitive even if outdated.

**Evidence:**

- E-54 — Legacy browser index (restricted client evidence)

![E-55 — Redacted evidence excerpt](screenshots/redacted/55-evidence-excerpt.png)

*E-55: Cropped evidence; full original restricted to client.*

- E-56 — Backup terminal review (restricted client evidence)

- E-57 — Backup record review (restricted client evidence)

- E-58 — Backup summary review (restricted client evidence)

- E-59 — Backup field review (restricted client evidence)

- E-60 — Shareholder schema review (restricted client evidence)

- E-61 — Final backup review (restricted client evidence)

### PT-02 — Inadequate password protection of patient reports

**Severity:** High | **Status:** Confirmed | **Milestone:** 2 — Data extraction

**Affected asset:** Three password-protected patient PDF reports.

**Description:** Document passwords were recoverable using the assessment's password-security tools. The first two recovery results were documented using a dictionary-based assessment. The third initially resisted the built-in list but was later recovered using a separate assessment tool. All three reports were subsequently displayed.

**Proof and observed outcome:** Screenshots establish password prompts, recovery results and opened pathology reports. The initial unsuccessful recovery attempts for the third document do not invalidate the subsequent successful result. Exact passwords, hashes and patient contents are not reproduced in the narrative.

**Business impact:** Once obtained, the documents could be read outside the application's authentication boundary. In a production environment, this could disclose sensitive medical information even when files are nominally encrypted.

**Evidence:**

![E-25 — Pdf password prompt](screenshots/milestone-2/25-pdf-password-prompt.png)

- E-31 — File1 recovery result (restricted client evidence)

- E-33 — File1 opened report (restricted client evidence)

- E-35 — File2 recovery result (restricted client evidence)

- E-36 — File2 opened report (restricted client evidence)

- E-38 — File3 dictionary no match (restricted client evidence)

![E-46 — File3 unlock prompt](screenshots/milestone-2/46-file3-unlock-prompt.png)

![E-47 — Redacted evidence excerpt](screenshots/redacted/47-evidence-excerpt.png)

*E-47: Cropped evidence; full original restricted to client.*

- E-48 — File3 opened report (restricted client evidence)

### PT-03 — Public directory indexing

**Severity:** Medium | **Status:** Confirmed | **Milestones:** 1 and 3

**Affected asset:** Patient, staff and legacy web directories.

**Description:** The server returned automatically generated directory indexes that disclosed application files and metadata. This exposed internal application structure and facilitated identification of legacy resources.

**Proof and observed outcome:** HTTP 200 responses containing directory indexes were recorded in Milestone 1 and corroborated by browser listings in Milestone 3. The listing itself does not establish that every listed resource is readable; direct requests to a report directory were denied.

**Business impact:** Unnecessary disclosure of resource names and application structure reduces the effort required to locate sensitive files and increases the application's exposure. The actual backup disclosure is rated separately under PT-01.

**Evidence:**

- E-06 — Patient directory index (restricted client evidence)

- E-07 — Staff directory index (restricted client evidence)

![E-12 — Reports access denied](screenshots/milestone-1/12-reports-access-denied.png)

- E-52 — Patient browser index (restricted client evidence)

- E-53 — Staff browser index (restricted client evidence)

- E-54 — Legacy browser index (restricted client evidence)

### PT-04 — Database error information disclosure

**Severity:** Medium | **Status:** Confirmed disclosure; injection not confirmed | **Milestone:** 1 — Initial access

**Affected asset:** Patient authentication interface.

**Description:** A login test caused the application to display a database-related error to the user. This revealed internal query-processing details that should be restricted to server-side diagnostic logs.

**Proof and observed outcome:** The authentication screenshot contains a database error. Two automated assessments subsequently classified preliminary indications as false positives or unexploitable; they recorded six and 173 HTTP 400 responses respectively. The evidence therefore confirms error disclosure, not SQL injection exploitation.

**Business impact:** Internal error information can assist further vulnerability discovery and indicates inadequate production error handling. Database compromise or manipulation was not demonstrated.

**Evidence:**

- E-18 — Login test3 error (restricted client evidence)

- E-19 — Automated scan initial (restricted client evidence)

- E-20 — Automated scan followup part1 (restricted client evidence)

- E-21 — Automated scan followup part2 (restricted client evidence)

### PT-05 — Distinguishable authentication failure responses

**Severity:** Low | **Status:** Confirmed behavior | **Milestone:** 1 — Initial access

**Affected asset:** Patient authentication interface.

**Description:** Failed login attempts returned different messages: “Username not found” and “Incorrect password”. The distinction may allow an external user to infer whether a submitted account exists.

**Proof and observed outcome:** Both responses were recorded in the assessment. Neither of these individual failed attempts established successful authentication. Systematic account enumeration was not independently demonstrated.

**Business impact:** The responses could facilitate account discovery and targeted credential attacks. The messages alone do not provide account access.

**Evidence:**

- E-14 — Login test1 result (restricted client evidence)

- E-16 — Login test2 result (restricted client evidence)

### PT-06 — Suspected authentication bypass with demonstrated portal access

**Severity:** High (provisional) | **Status:** Portal access demonstrated; authentication bypass pending validation | **Milestone:** 1 — Initial access

**Affected asset:** Patient authentication interface, report portal and associated document access controls.

**Description:** The assessor manually submitted multiple username variations until the application granted access to the patient portal. Earlier attempts generated distinct authentication failure messages and a database-related error. This raises concern about the effectiveness of the authentication controls. The exact cause of the successful access has not been established.

**Proof and observed outcome:** Initial unauthenticated requests were redirected to the login page or denied access to the report directory. Following the manual login attempts, the assessor reported successful portal access. Screenshots show three report listings and three completed PDF downloads. Subsequent document password recovery and report display are documented under PT-02. The evidence confirms the access outcome, but does not independently establish that the successful attempt used invalid credentials, that the reports belonged to an unauthorized account, or that SQL injection caused access. Automated injection testing was inconclusive.

**Business impact:** If authentication or report authorization can be bypassed, external users could obtain confidential medical information without appropriate permission. Such exposure could lead to privacy violations, regulatory consequences and reputational harm. The provisional High rating reflects the sensitivity of the accessible records and the need for urgent validation.

**Evidence:**

- E-11 — Portal redirect (restricted client evidence)

![E-12 — Reports access denied](screenshots/milestone-1/12-reports-access-denied.png)

- E-22 — Portal preceding error (restricted client evidence)

- E-23 — Portal report list (restricted client evidence)

![E-24 — Download completion](screenshots/milestone-1/24-download-completion.png)

## 04. Risk Rating

### 4.1 Severity criteria

Ratings are qualitative, based on demonstrated impact, prerequisites, exposure and likelihood of exploitation. They are not calculated CVSS scores.

| Rating | Criteria |
|---|---|
| Critical | Demonstrated or strongly substantiated catastrophic compromise, with minimal barriers and severe organizational impact |
| High | Demonstrated significant confidential-data exposure or compromise of a major security control |
| Medium | Material security weakness that facilitates further exploitation or discloses internal information, with limited direct impact demonstrated |
| Low | Limited direct impact; primarily assists reconnaissance or creates a secondary security risk |

### 4.2 Findings register

| ID | Finding | Rating | Rating justification |
|---|---|---|---|
| PT-01 | Public database backup exposure | High | Retrieval and inspection of populated confidential records demonstrated; scope of wider compromise unknown. |
| PT-02 | Weak PDF password protection | High | All three protected reports were opened after password recovery; confidential medical information was displayed. |
| PT-03 | Public directory indexing | Medium | Multiple directories reveal internal resource metadata; indexing alone does not establish access to protected files. |
| PT-04 | Database error disclosure | Medium | Internal error details exposed; injection and database compromise not confirmed. |
| PT-05 | Distinct login failure messages | Low | Potential account enumeration aid; no direct access established through these failed attempts. |
| PT-06 | Suspected authentication bypass | High (provisional) | Portal access and downloads followed manual username testing; credential validity, authorization and root cause remain unverified. |

**Confirmed findings:** Critical 0 · High 2 · Medium 2 · Low 1.  
**Provisional findings:** High 1 (PT-06).  
**Total reported findings:** 6 (3 High including 1 provisional, 2 Medium, 1 Low).  
**Overall rating:** High, driven by the demonstrated exposure of confidential staff, shareholder and patient information. The evidence does not establish the broader conditions necessary to justify a Critical rating.

## 05. Recommendations and Remediation

Proposed timeframes begin when the client accepts the report; owners and deadlines should be confirmed by management.

| Finding | Priority / suggested timeframe | Remediation | Suggested owner |
|---|---|---|---|
| PT-01 | Immediate / 24–48 hours | Remove backup files from publicly served locations; store backups in restricted encrypted repositories; audit legacy resources and review historical access logs. Assess whether incident response or notification obligations apply. | Infrastructure / security |
| PT-06 | Immediate / 24–48 hours | Investigate the successful login using authentication and session logs; verify credential validation and session issuance; enforce server-side authorization and report ownership checks on every listing and download request. Review query handling and apply rate limits. | Application security / development |
| PT-02 | High / within 7 days | Replace predictable passwords with strong unique secrets where PDFs must be used; prefer authenticated document delivery with appropriate encryption and controlled access. Reissue affected documents where appropriate. | Application development / data protection |
| PT-03 | Medium / within 30 days | Disable directory browsing where unnecessary; enforce server-side access restrictions; remove obsolete resources and review deployment configurations. | Infrastructure |
| PT-04 | Medium / within 30 days | Disable detailed client-facing database errors; retain restricted server-side logs; review authentication query construction and use parameterized queries. | Application development |
| PT-05 | Low / within 30 days | Standardize login failure messages, apply appropriate rate limits and monitor suspicious authentication activity. | Identity / application development |

### 5.1 Remediation verification and retest

| Finding | Acceptance criteria |
|---|---|
| PT-01 | Previously exposed backups are inaccessible to unauthorized requests; storage and access logs reviewed. |
| PT-06 | Invalid credentials cannot establish an authenticated session; authenticated role and ownership tests demonstrate that users can access only permitted documents; the original access outcome is investigated and documented. |
| PT-02 | Replacement document protections meet the client's security policy and resist the original class of password recovery tests. |
| PT-03 | Unnecessary directory listings no longer disclose resource names or metadata. |
| PT-04 | Invalid inputs return generic errors; restricted logs retain diagnostics; query handling is reviewed and tested. |
| PT-05 | Invalid-account and invalid-password responses are indistinguishable to external users. |

A focused retest is recommended following remediation. Findings should remain open until corrective controls have been independently verified. This assessment is point-in-time and does not constitute a certification of the application's security.

---

*Evidence handling: Selected screenshots and cropped excerpts are included for portfolio use. Original evidence containing sensitive records, credentials, hashes or detailed access information is restricted. The assessed environment was an authorized training exercise, not a representation of a commissioned production engagement.*
