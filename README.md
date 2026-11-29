# Week 4 | Web Application Penetration Testing Lab

**Networkwalks Cybersecurity Internship — Batch B084**

| Project Information | Details |
|---|---|
| Intern | Tishayna McFarlane |
| Lab | Mediroza |
| Level | Beginner |
| Assessment Type | Black-box Web Application Assessment |
| Date | November 2026 |

## Table of Contents

- [Lab Overview](#lab-overview)
- [Lab Objectives](#lab-objectives)
- [Tools Used](#tools-used)
- [Practical Lab Activities](#practical-lab-activities)
- [Challenges Encountered](#challenges-encountered)
- [Learning Outcomes](#learning-outcomes)
- [Penetration Testing Report](#penetration-testing-report)

## Lab Overview

For Week 4 of the Networkwalks Cybersecurity Internship, I participated in a practical web application security assessment involving the Mediroza simulated healthcare environment.

The exercise provided an opportunity to apply cybersecurity concepts in a controlled environment, examine application security mechanisms and develop practical experience in documenting security observations.

The project also required the preparation of a professional penetration testing report based on the assessment.

## Lab Objectives

- Apply black-box security assessment concepts.
- Gain practical experience with reconnaissance tools.
- Understand web application authentication and access controls.
- Examine sensitive document protection mechanisms.
- Collect and document assessment evidence.
- Prepare a professional penetration testing report.

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| WHOIS | Domain information research |
| Maltego | Information gathering and visualization |
| theHarvester | Open-source intelligence |
| cURL | HTTP response analysis |
| Browser Developer Tools | Web application inspection |
| SQLMap | Database security assessment |
| Wireshark | Network traffic analysis |

## Practical Lab Activities

### Phase 1 — Information Gathering and Reconnaissance

I began by researching the application and examining publicly available information associated with the practice environment.

This phase involved experimenting with different reconnaissance tools to understand the type of information each could provide.

Some tools returned limited information, which helped me appreciate the importance of using multiple sources during an assessment.

### Phase 2 — Web Application Inspection

I examined the application's responses using browser developer tools and HTTP analysis.

During this phase, I gained practical experience interpreting HTTP status codes, identifying session management indicators and observing how the application responded to different requests.

### Phase 3 — Authentication and Access Control

I examined authentication behavior and application access restrictions.

The assessment revealed differences in authentication responses and demonstrated that certain resources were protected against unauthorized access.

![Restricted access observation](screenshots/12-reports-access-denied.png)

*Figure 1 — Evidence of application access restrictions.*

This activity helped me understand the importance of authentication, authorization and consistent error handling.

### Phase 4 — Database Security Assessment

I explored database security assessment concepts and experimented with automated assessment tools.

Some requests encountered restrictions, which limited the results available for analysis.

This phase highlighted the importance of understanding tool output, recognizing testing limitations and avoiding unsupported conclusions.

### Phase 5 — Document Security Assessment

The lab also involved examining the protection mechanisms associated with sensitive documents.

I observed document handling behavior and encountered password-protected files during the exercise.

![Document handling evidence](screenshots/24-download-completion.png)

*Figure 2 — Document handling observation.*

![PDF protection prompt](screenshots/25-pdf-password-prompt.png)

*Figure 3 — Password protection prompt encountered during document review.*

![Additional document protection prompt](screenshots/46-file3-unlock-prompt.png)

*Figure 4 — Additional evidence of document-level protection.*

This phase provided practical insight into document security, confidentiality and the importance of protecting sensitive information.

### Phase 6 — Evidence Collection and Documentation

Throughout the assessment, I collected supporting evidence to document my observations and assist with the preparation of the final report.

The evidence collection process reinforced the importance of maintaining organized assessment records, protecting sensitive information and accurately representing testing outcomes.

## Challenges Encountered

- Limited results from certain reconnaissance tools.
- Restrictions encountered during automated assessment.
- Interpreting unfamiliar application responses.
- Understanding document protection mechanisms.
- Determining the significance of observed security behavior.
- Distinguishing confirmed findings from observations requiring further investigation.

These challenges provided valuable opportunities for independent research, troubleshooting and practical learning.

## Learning Outcomes

By completing this lab, I developed a greater understanding of:

- Black-box web application security assessment.
- Information gathering and reconnaissance.
- HTTP requests and response codes.
- Authentication and authorization controls.
- Application error handling.
- Sensitive document security.
- Evidence management.
- Professional penetration testing report preparation.

## Penetration Testing Report

Following the practical assessment, I prepared a client-style penetration testing report documenting the assessment methodology, security observations, potential risks and remediation recommendations.

### [View the Full Penetration Testing Report](documentation/WK4_Client_Report_v1.1_README.md)

Additional supporting evidence is available in the [screenshots directory](screenshots/).

## Conclusion

Week 4 provided an opportunity to move beyond theoretical cybersecurity concepts and gain practical experience assessing web application security.

The exercise strengthened my understanding of application security, improved my confidence in working with unfamiliar cybersecurity tools and reinforced the importance of accurate technical documentation.

## Authorization

This project was conducted within a designated educational practice environment as part of the Networkwalks Cybersecurity Internship.

---

**Tishayna McFarlane**

Networkwalks Cybersecurity Internship | Batch B084 | Week 4
