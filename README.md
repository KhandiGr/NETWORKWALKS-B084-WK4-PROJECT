# Penetration Testing Report — Mediroza Practice Lab

## 1. Project Information

| Item | Details |
|---|---|
| Pentester | Tishayna McFarlane |
| Program | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Project | Week 4 — Mediroza Practice Lab |
| Assessment Period | November 25–28, 2026 |
| Assessment Type | Black-box Web Application Security Assessment |
| Environment | Authorized Training Laboratory |

## 2. Executive Summary

The Week 4 project focused on assessing the security of a simulated healthcare web application within the Mediroza practice environment.

The assessment examined the application's publicly accessible components, authentication controls, access restrictions, error handling and sensitive document protection.

Testing identified security concerns relating to authentication consistency, information disclosure and access control. The assessment also identified existing protective controls that restricted certain requests.

The engagement provided practical experience in web application security assessment, evidence collection, security risk evaluation and professional reporting.

## 3. Assessment Objectives

- Conduct a structured black-box security assessment.
- Examine publicly accessible web application components.
- Evaluate authentication and authorization controls.
- Identify potential information disclosure vulnerabilities.
- Assess sensitive document protection.
- Document testing observations and limitations.
- Provide practical remediation recommendations.

## 4. Scope and Authorization

The assessment was conducted within the designated Mediroza training environment as part of the Networkwalks Cybersecurity Internship.

The authorized assessment focused on the simulated healthcare application and its associated security controls.

Sensitive evidence and confidential document contents are retained within the private assessment records.

## 5. Assessment Methodology

The assessment was divided into the following phases:

1. Information gathering and reconnaissance.
2. Web application inspection.
3. Authentication security assessment.
4. Access control evaluation.
5. Sensitive document protection assessment.
6. Findings analysis and reporting.

## 6. Tools and Technologies

| Tool | Application |
|---|---|
| Kali Linux | Security testing environment |
| WHOIS | Domain registration research |
| Maltego | Relationship visualization |
| theHarvester | Open-source intelligence collection |
| cURL | HTTP response inspection |
| Browser Developer Tools | Application and network inspection |
| Wireshark | Network traffic analysis |
| SQLMap | Assessment of potential database security weaknesses |

## 7. Assessment Activities

### 7.1 Information Gathering and Reconnaissance

The initial assessment focused on understanding the application's publicly available infrastructure and identifying relevant components within the authorized environment.

Domain research and open-source intelligence tools were used to examine available information and relationships.

Some reconnaissance tools produced limited results, demonstrating that publicly available information can vary considerably depending on the application and its configuration.

### 7.2 Web Application Inspection

The application was examined using browser developer tools and HTTP response inspection.

The assessment considered:

- Application response behavior.
- HTTP status codes.
- Session management indicators.
- Server-generated error messages.
- Application technology disclosure.
- Access restrictions.

The inspection provided insight into how web applications communicate with clients and enforce access restrictions.

### 7.3 Authentication Security Assessment

Authentication behavior was assessed to determine whether the application consistently handled invalid login requests.

Differences were observed in the application's authentication responses.

An unexpected authentication outcome was also observed during manual testing. The underlying technical mechanism was not independently confirmed through automated testing.

This observation was documented as a potential authentication control weakness requiring further investigation.

### 7.4 Database Security Assessment

Database-related security testing was undertaken to evaluate potential input-handling weaknesses.

An application response disclosed database-related error information, indicating that internal technical details could become visible to users.

Automated assessment attempts encountered request restrictions, limiting further validation.

The precise underlying vulnerability and its full impact therefore require additional controlled investigation.

### 7.5 Access Control Assessment

Application access restrictions were examined to evaluate how protected resources handled unauthenticated requests.

Several requests were restricted or redirected, indicating that access control mechanisms were present.

The assessment highlighted the importance of consistently enforcing authorization across application resources, particularly those associated with sensitive healthcare information.

### 7.6 Network Traffic Analysis

Wireshark was used to explore network traffic analysis as part of the assessment.

The exercise provided practical exposure to network capture concepts and the limitations associated with collecting and interpreting encrypted application traffic.

### 7.7 Sensitive Document Protection

The assessment included an examination of document protection mechanisms within the simulated healthcare environment.

Document-level security controls were observed, demonstrating the importance of protecting sensitive information throughout its lifecycle.

The effectiveness of the complete document protection framework could not be conclusively established within the assessment period.

## 8. Security Findings

| ID | Finding | Status |
|---|---|---|
| F-01 | Inconsistent authentication responses | Observed |
| F-02 | Database error information disclosure | Observed |
| F-03 | Potential authentication control weakness | Requires further validation |
| F-04 | Application technology disclosure | Observed |
| F-05 | Sensitive document protection concerns | Requires further validation |

### F-01 — Inconsistent Authentication Responses

**Description**

The application returned different responses during unsuccessful authentication attempts.

**Potential Impact**

Inconsistent authentication responses may disclose information about account validity and increase the information available to unauthorized users.

**Recommendations**

- Implement consistent authentication failure messages.
- Apply appropriate authentication rate limiting.
- Monitor repeated unsuccessful authentication attempts.
- Review authentication response handling.

### F-02 — Database Error Information Disclosure

**Description**

Database-related error information was displayed through an application response.

**Potential Impact**

Internal error messages may reveal technical information about the application's implementation and database interactions.

**Recommendations**

- Disable detailed error messages in production environments.
- Implement centralized application error handling.
- Record technical errors within restricted server-side logs.
- Use parameterized database queries and secure input handling.

### F-03 — Potential Authentication Control Weakness

**Description**

Manual authentication testing produced an unexpected access outcome. Further technical validation is required to establish the underlying cause.

**Potential Impact**

Weak authentication controls could allow unauthorized access to protected application functionality or sensitive information.

**Recommendations**

- Review authentication logic.
- Enforce server-side identity verification.
- Conduct a secure code review.
- Implement automated authentication security tests.
- Review session creation and authorization enforcement.

### F-04 — Application Technology Disclosure

**Description**

The application disclosed information concerning its underlying technologies through publicly accessible responses.

**Potential Impact**

Technology disclosure may increase the information available to individuals assessing the application's security posture.

**Recommendations**

- Minimize unnecessary technology disclosure.
- Review HTTP response header configurations.
- Maintain supported software versions.
- Apply security updates and configuration hardening.

### F-05 — Sensitive Document Protection Concerns

**Description**

The assessment examined document protection within the simulated healthcare application.

The complete effectiveness of document access restrictions and protection mechanisms could not be conclusively determined.

**Potential Impact**

Insufficient document security could result in unauthorized access to confidential healthcare information.

**Recommendations**

- Enforce document-level authorization.
- Apply appropriate encryption controls.
- Implement secure document storage.
- Maintain document access audit logs.
- Regularly review access permissions.

## 9. Existing Security Controls

The assessment also identified protective behaviors within the application, including:

- Restrictions on access to protected resources.
- Authentication requirements for selected application functionality.
- Request filtering during automated assessment attempts.
- Document-level protection mechanisms.

These controls contribute to the application's security posture and should be evaluated regularly for consistency and effectiveness.

## 10. Assessment Limitations

- The assessment was conducted using a black-box methodology.
- Internal application source code was unavailable.
- Automated assessment attempts encountered request restrictions.
- Certain observations could not be independently validated.
- The assessment was limited to the designated internship project period.

These limitations were considered when documenting findings and assessing their confirmation status.

## 11. Remediation Summary

| Priority | Recommended Action |
|---|---|
| High | Review authentication and authorization logic |
| High | Strengthen sensitive information access controls |
| High | Review database input handling |
| Medium | Implement consistent authentication responses |
| Medium | Suppress internal application error messages |
| Medium | Strengthen logging and security monitoring |
| Low | Minimize unnecessary technology disclosure |

## 12. Project Evidence and Documentation

Supporting assessment records are available in the following repository sections:

- [Assessment Documentation](./documentation/)
- [Supporting Evidence](./screenshots/)

Public evidence is presented in redacted form to protect confidential information and sensitive assessment details.

## 13. Key Learning Outcomes

Throughout this project, practical experience was gained in:

- Black-box web application security assessment.
- Open-source intelligence gathering.
- HTTP response interpretation.
- Authentication security evaluation.
- Access control assessment.
- Application error analysis.
- Network traffic inspection.
- Security evidence collection.
- Vulnerability reporting and remediation planning.

The project also reinforced the importance of distinguishing observed security behavior from technically validated vulnerabilities.

## 14. Conclusion

The Mediroza Practice Lab provided practical exposure to web application security assessment within a simulated healthcare environment.

The engagement identified security concerns involving authentication responses, error handling, technology disclosure and sensitive information protection.

The assessment demonstrated the importance of systematic testing, accurate documentation, secure application development and effective access controls.

The findings and recommendations provide a foundation for further security review and remediation.

---

**Prepared by Tishayna McFarlane**

Networkwalks Cybersecurity Internship — Batch B084

Week 4 | November 2026
