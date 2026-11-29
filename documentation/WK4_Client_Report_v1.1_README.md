# Penetration Testing Report

## Mediroza Healthcare Application Security Assessment

| Report Information | Details |
|---|---|
| Client | Mediroza Practice Lab |
| Prepared by | Tishayna McFarlane |
| Program | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Project | Week 4 |
| Assessment Period | November 2026 |
| Assessment Type | Black-box Web Application Penetration Test |
| Report Version | 1.2 |
| Classification | Sanitized Assessment Report |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Assessment Objectives](#2-assessment-objectives)
3. [Scope and Authorization](#3-scope-and-authorization)
4. [Assessment Methodology](#4-assessment-methodology)
5. [Risk Classification](#5-risk-classification)
6. [Summary of Findings](#6-summary-of-findings)
7. [Detailed Security Findings](#7-detailed-security-findings)
8. [Existing Security Controls](#8-existing-security-controls)
9. [Remediation Roadmap](#9-remediation-roadmap)
10. [Assessment Limitations](#10-assessment-limitations)
11. [Conclusion](#11-conclusion)

---

## 1. Executive Summary

A black-box web application security assessment was conducted against the Mediroza simulated healthcare environment as part of the Networkwalks Cybersecurity Internship.

The assessment evaluated the application's authentication mechanisms, access controls, information disclosure, sensitive document protection and data management practices.

The engagement identified several security concerns that could affect the confidentiality and security of information maintained within the application.

Particular attention was given to authentication behavior, application error handling, document security and the protection of backup information.

Existing security controls were also observed, including restricted access to protected resources and password-protected documents.

The findings demonstrate the importance of implementing consistent security controls throughout the application and regularly evaluating their effectiveness.

## 2. Assessment Objectives

The objectives of the assessment were to:

- Evaluate the application's external security posture.
- Examine authentication and authorization mechanisms.
- Identify potential information disclosure weaknesses.
- Assess the protection of sensitive documents.
- Evaluate the security of stored and backup information.
- Document security findings and supporting evidence.
- Provide actionable remediation recommendations.

## 3. Scope and Authorization

### 3.1 Assessment Scope

The assessment covered the designated Mediroza healthcare training environment.

The following security areas were considered:

- Web application security.
- Authentication and session management.
- Access control.
- Application error handling.
- Sensitive document protection.
- Information disclosure.
- Backup data protection.

### 3.2 Authorization

The assessment was conducted within a designated educational practice environment as part of the Networkwalks Cybersecurity Internship.

### 3.3 Confidentiality

Sensitive assessment evidence is maintained within the confidential engagement records.

## 4. Assessment Methodology

The assessment followed a black-box methodology, using externally observable application behavior to evaluate security controls.

| Assessment Phase | Description |
|---|---|
| Reconnaissance | Examination of publicly available application information |
| Application Inspection | Review of application behavior and HTTP responses |
| Authentication Assessment | Evaluation of authentication security controls |
| Access Control Assessment | Review of resource access restrictions |
| Document Security | Evaluation of document protection mechanisms |
| Data Protection | Review of sensitive information management |
| Reporting | Documentation of findings, risks and recommendations |

### 4.1 Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| WHOIS | Domain information research |
| Nmap | Network and service discovery |
| Maltego | Information gathering and visualization |
| theHarvester | Open-source intelligence |
| cURL | HTTP response inspection |
| Browser Developer Tools | Application inspection |
| SQLMap | Database security assessment |
| Wireshark | Network traffic examination |

## 5. Risk Classification

The findings were classified according to their potential impact on information confidentiality, integrity and availability.

| Severity | Description |
|---|---|
| Critical | Potential for severe compromise of sensitive information or essential systems |
| High | Significant weakness affecting authentication or sensitive information protection |
| Medium | Security weakness requiring remediation to reduce exposure |
| Low | Limited direct impact or opportunity for security hardening |
| Informational | Observation relevant to the overall security posture |

Severity ratings represent qualitative assessments and are subject to further technical validation where applicable.

## 6. Summary of Findings

| ID | Finding | Indicative Severity | Status |
|---|---|---|---|
| F-01 | Authentication control weakness | High | Observed |
| F-02 | Inconsistent authentication responses | Medium | Observed |
| F-03 | Database error information disclosure | Medium | Observed |
| F-04 | Sensitive document protection concerns | High | Observed |
| F-05 | Backup data protection concerns | High | Observed |
| F-06 | Application technology disclosure | Low | Observed |
| F-07 | Resource access control consistency | Medium | Further validation required |

The underlying technical causes of certain observations require confirmation through authorized application and configuration reviews.

---

## 7. Detailed Security Findings

### F-01 — Authentication Control Weakness

| Classification | Details |
|---|---|
| Severity | High |
| Category | Authentication |
| Security Impact | Confidentiality and integrity |
| Status | Observed |

#### Description

An unexpected authentication outcome was observed during manual testing of the application.

The observation indicates a potential weakness in the application's authentication controls. The precise underlying authentication mechanism was not conclusively established during the assessment.

#### Potential Impact

Weak authentication mechanisms could expose protected application functionality and sensitive information to unauthorized individuals.

In a healthcare environment, this could affect the confidentiality of patient records and other protected information.

#### Recommendation

- Review server-side authentication logic.
- Implement secure input handling.
- Ensure authentication decisions are consistently enforced.
- Review session creation and management.
- Implement appropriate authentication monitoring.
- Perform controlled security testing following remediation.

---

### F-02 — Inconsistent Authentication Responses

| Classification | Details |
|---|---|
| Severity | Medium |
| Category | Information Disclosure |
| Security Impact | Confidentiality |
| Status | Observed |

#### Description

The application returned inconsistent responses during unsuccessful authentication attempts.

Differences in authentication messages may disclose unnecessary information regarding account validity or authentication behavior.

#### Potential Impact

Excessive information within authentication responses may increase the application's exposure to account enumeration and other authentication-related threats.

#### Recommendation

- Implement consistent authentication failure messages.
- Introduce appropriate authentication rate limiting.
- Monitor repeated unsuccessful authentication attempts.
- Record detailed authentication errors within restricted application logs.

---

### F-03 — Database Error Information Disclosure

| Classification | Details |
|---|---|
| Severity | Medium |
| Category | Error Handling |
| Security Impact | Confidentiality |
| Status | Observed |

#### Description

Database-related error information was observed during application testing.

The disclosure of internal technical errors indicates that application error handling requires review.

Automated database security assessment attempts encountered request restrictions, limiting further technical validation.

#### Potential Impact

Detailed database errors may expose information regarding application logic, database interactions and underlying implementation details.

#### Recommendation

- Implement centralized application error handling.
- Disable detailed error output in production environments.
- Store technical errors in restricted server-side logs.
- Use parameterized database queries.
- Review database permissions and application input handling.

---

### F-04 — Sensitive Document Protection Concerns

| Classification | Details |
|---|---|
| Severity | High |
| Category | Sensitive Data Protection |
| Security Impact | Confidentiality |
| Status | Observed |

#### Description

Sensitive document protection mechanisms were examined during the assessment.

Password-protected documents were encountered, demonstrating the presence of document-level security controls.

The assessment identified concerns regarding the overall effectiveness of sensitive information protection and the need for stronger document security management.

#### Supporting Evidence

![Password-protected document](../screenshots/25-pdf-password-prompt.png)

*Figure 1 — Document-level password protection observed during the assessment.*

#### Potential Impact

Insufficient document protection could result in unauthorized disclosure of confidential information.

For healthcare applications, this may include medical records, laboratory results and personally identifiable information.

#### Recommendation

- Enforce document-level authorization.
- Implement strong encryption and credential management.
- Review document access permissions.
- Secure sensitive document storage.
- Maintain document access audit logs.
- Periodically evaluate document security controls.

---

### F-05 — Backup Data Protection Concerns

| Classification | Details |
|---|---|
| Severity | High |
| Category | Data Protection |
| Security Impact | Confidentiality and integrity |
| Status | Observed |

#### Description

The assessment identified concerns relating to the protection and management of application backup information.

Backup files may contain historical application records, database information and other sensitive organizational data.

The security of backup information should receive the same consideration as active production data.

#### Potential Impact

Insufficiently protected backups could expose confidential records and internal application information.

Unauthorized modification or removal of backup data could also affect organizational recovery capabilities.

#### Recommendation

- Store backups within restricted environments.
- Implement encryption for sensitive backup information.
- Enforce least-privilege access permissions.
- Review backup retention policies.
- Monitor access to backup resources.
- Conduct periodic backup security and recovery assessments.

---

### F-06 — Application Technology Disclosure

| Classification | Details |
|---|---|
| Severity | Low |
| Category | Information Disclosure |
| Security Impact | Confidentiality |
| Status | Observed |

#### Description

Application responses disclosed information regarding underlying web technologies and server configuration.

Although technology disclosure alone does not establish an exploitable vulnerability, unnecessary disclosure may increase the information available to unauthorized parties.

#### Recommendation

- Minimize unnecessary server and application disclosure.
- Review HTTP response header configurations.
- Maintain supported software versions.
- Apply relevant security updates.
- Review application hardening configurations.

---

### F-07 — Resource Access Control Consistency

| Classification | Details |
|---|---|
| Severity | Medium |
| Category | Authorization |
| Security Impact | Confidentiality |
| Status | Further validation required |

#### Description

The assessment identified application resources that responded with access restrictions.

These responses demonstrated the presence of access control mechanisms within the application.

Additional validation is required to determine whether authorization controls are consistently applied across all sensitive resources.

#### Supporting Evidence

![Restricted resource access](../screenshots/12-reports-access-denied.png)

*Figure 2 — Application response demonstrating restricted resource access.*

#### Potential Impact

Inconsistent authorization controls may allow unauthorized access to protected application functionality or confidential information.

#### Recommendation

- Enforce server-side authorization across protected resources.
- Apply least-privilege access controls.
- Review role-based access permissions.
- Implement centralized access control policies.
- Conduct periodic authorization testing.

---

## 8. Existing Security Controls

The assessment identified several existing protective mechanisms.

| Security Control | Observation |
|---|---|
| Authentication | Selected application functionality required authentication |
| Resource restrictions | Certain resources returned access-denied responses |
| Request filtering | Automated assessment requests encountered restrictions |
| Document protection | Password-protected documents were observed |

The organization should retain these controls and evaluate their implementation, coverage and effectiveness as part of its ongoing security management process.

## 9. Remediation Roadmap

### Immediate Priority

| Action | Related Finding |
|---|---|
| Review authentication implementation | F-01 |
| Strengthen sensitive document security | F-04 |
| Secure backup storage and access permissions | F-05 |
| Review authorization enforcement | F-07 |

### Short-Term Priority

| Action | Related Finding |
|---|---|
| Standardize authentication error messages | F-02 |
| Implement secure application error handling | F-03 |
| Review database input handling | F-03 |
| Strengthen security logging and monitoring | F-01, F-02, F-05 |

### Ongoing Security Improvements

| Action | Related Finding |
|---|---|
| Minimize unnecessary technology disclosure | F-06 |
| Conduct periodic vulnerability assessments | All findings |
| Review application security configurations | All findings |
| Perform remediation validation | All findings |

## 10. Assessment Limitations

The assessment was subject to the following limitations:

- Black-box testing conditions.
- Limited visibility into application source code.
- Restricted access to internal system configurations.
- Request restrictions encountered during automated assessment.
- Limited independent validation of certain technical observations.
- Defined internship assessment period.

These limitations were considered when assigning risk classifications and documenting findings.

## 11. Conclusion

The Mediroza security assessment identified concerns relating to authentication, application error handling, information disclosure, sensitive document security and backup data protection.

The assessment also demonstrated the presence of existing protective mechanisms, including application access restrictions and document-level security controls.

The identified findings highlight the importance of implementing consistent security controls throughout the application and maintaining appropriate protection for sensitive information.

Priority should be given to reviewing authentication controls, securing sensitive documents and backup information, and ensuring consistent authorization enforcement.

Following remediation, a controlled reassessment should be conducted to evaluate the effectiveness of the implemented improvements.

---

## Project Navigation

- [Return to Week 4 Lab Overview](../README.md)

---

**Prepared by:** Tishayna McFarlane

**Networkwalks Cybersecurity Internship — Batch B084**

**Week 4 | November 2026**

---

*End of Report*
