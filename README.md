# 🔐 Mediroza General Hospital – Web Application Penetration Testing

![Security Assessment](https://img.shields.io/badge/Assessment-Penetration%20Testing-red)
![Engagement](https://img.shields.io/badge/Type-Black--Box-blue)
![Networkwalks](https://img.shields.io/badge/Training-Networkwalks-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

A black-box penetration testing assessment of Mediroza General Hospital's public-facing web application, focusing on identifying security vulnerabilities, evaluating potential attack paths, and assessing the exposure of sensitive information within its Patient Portal.

**Pentester:** Ojediran Timothy Temidayo  
**Training:** Networkwalks | Batch B083 | Week 4  
**Engagement Date:** November 26, 2026  
**Duration:** 5 Days

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Scope of Assessment](#-scope-of-assessment)
- [Methodology](#-methodology)
- [Tools and Technologies](#️-tools-and-technologies)
- [Key Findings](#-key-findings)
- [Technical Findings](#-technical-findings)
- [Risk Assessment](#-risk-assessment)
- [Conclusion](#-conclusion)
- [Evidence and Documentation](#-evidence-and-documentation)
- [Disclaimer](#️-disclaimer)

---

## 📖 Project Overview

This project involved a five-day black-box penetration testing engagement against the public-facing web infrastructure of Mediroza General Hospital.

The assessment focused on the hospital's Patient Portal, with the primary objective of determining whether an unauthenticated attacker could gain access to confidential patient records and identifying the extent of potential information exposure.

During the engagement, multiple vulnerabilities were identified, including SQL Injection, weak document passwords, sensitive metadata disclosure, and an exposed database backup directory.

Further investigation revealed that the exposed database backup contained sensitive employee information, payroll records, and confidential shareholder ownership details.

The assessment demonstrated how an initial web application vulnerability could create a chain of compromise, ultimately exposing sensitive information across different areas of an organisation.

## 🎯 Objectives

The primary objectives of this assessment were to:

- Evaluate the security of the hospital's public-facing web application.
- Identify vulnerabilities within the Patient Portal authentication mechanism.
- Determine whether unauthorised access to patient records was possible.
- Examine the security of retrieved patient documents.
- Identify sensitive information disclosed through document metadata.
- Investigate publicly accessible directories and exposed database backups.
- Assess the potential impact of identified vulnerabilities.
- Provide actionable recommendations to improve the organisation's security posture.

## 🎯 Scope of Assessment

| Parameter | Description |
|---|---|
| Target Organisation | Mediroza General Hospital |
| Target Domain | https://medirozahospital.com |
| Application | Patient Portal |
| Engagement Type | Black-Box Penetration Testing |
| Duration | 5 Days |
| Authorisation | Written authorisation provided |
| Testing Environment | Networkwalks Training Engagement |

**Out of Scope:**

- Social engineering.
- Denial-of-service attacks.
- Testing against systems outside the authorised target domain.

## 🔍 Methodology

The assessment followed a structured black-box penetration testing approach, simulating an external attacker without prior knowledge of or access to the target environment.

The testing process consisted of five major phases:

**1. Reconnaissance**

Gathered information about the target infrastructure through DNS enumeration, WHOIS lookups, HTTP header inspection, technology fingerprinting, and network service scanning.

**2. Application Testing**

Performed manual testing of the Patient Portal login form, focusing on user input handling, boundary testing, and special-character injection.

**3. Exploitation**

Investigated and exploited a SQL Injection vulnerability in the authentication mechanism, resulting in unauthorised access to patient records.

**4. Post-Exploitation Analysis**

Conducted password recovery on retrieved PDF documents and examined document metadata. This investigation revealed an internal backup directory that exposed a database backup.

**5. Documentation and Reporting**

Captured supporting evidence, assessed the severity and potential impact of each vulnerability, and documented remediation recommendations.

## 🛠️ Tools and Technologies

The following tools were used during the engagement:

| Tool | Purpose |
|---|---|
| WHOIS | Domain information gathering |
| WhatWeb | Web technology fingerprinting |
| Nslookup | DNS enumeration |
| cURL | HTTP header inspection |
| WAFW00F | Web Application Firewall detection |
| DNSRecon | DNS reconnaissance |
| Nmap | Network scanning and service enumeration |
| Web Browser | Manual web application testing |
| John the Ripper | Password recovery |
| Johnny GUI | Graphical interface for John the Ripper |
| pdf2john | PDF password hash extraction |
| Networkwalks Hash Calculator | Hash extraction and analysis |
| Networkwalks Password Cracker | Password recovery |
| ExifTool | Document metadata analysis |

## 🚨 Key Findings

The assessment identified six major security findings.

| # | Vulnerability | Severity |
|---|---|---|
| 01 | SQL Injection – Authentication Bypass | 🔴 Critical |
| 02 | Weak Passwords on Patient Documents | 🟠 High |
| 03 | Sensitive Information Disclosure via PDF Metadata | 🟠 High |
| 04 | Exposed Directory Listing with Database Backup | 🔴 Critical |
| 05 | Exposure of Employee Personal and Payroll Data | 🔴 Critical |
| 06 | Exposure of Shareholder and Ownership Data | 🟠 High |

**Overall Risk Rating: CRITICAL**

## 🔬 Technical Findings

### 1. SQL Injection – Authentication Bypass

**Severity:** Critical  
**Affected Endpoint:** `/patient/login.php`

<img width="497" height="559" alt="sqli2" src="https://github.com/user-attachments/assets/e0c93016-1b01-44bf-9c21-9d4c6ea3851b" />
<img width="632" height="561" alt="sqli1" src="https://github.com/user-attachments/assets/2ed88a3a-ae08-4975-93b3-a2b3f6dc1310" />
<img width="531" height="460" alt="sqli" src="https://github.com/user-attachments/assets/9292be4d-eda6-4d1d-98e1-6b62ed368360" />


The Patient Portal login form was vulnerable to SQL Injection because user input was directly concatenated into a MySQL query without proper parameterisation or sanitisation.

**Discovery:**

A single quotation mark entered into the username field triggered a raw MySQL syntax error, indicating that user input was reaching the database query without appropriate validation.

<img width="1406" height="430" alt="patients-lab-reports" src="https://github.com/user-attachments/assets/2cfc422a-1d3b-47bf-9173-0999c2b12dc9" />

**Exploitation:**

Further testing confirmed that the vulnerability could be exploited to bypass the login authentication mechanism and gain unauthorised access to the Patient Portal.

**Impact:**

- Authentication bypass.
- Unauthorised access to patient records.
- Compromise of confidential medical information.

### 2. Weak Passwords on Patient Documents

**Severity:** High

The three retrieved patient pathology reports were password-protected but used weak, easily guessable passwords.

**Discovery:**

PDF password hashes were extracted using pdf2john and subjected to dictionary-based and rule-based recovery techniques using John the Ripper and Networkwalks password recovery tools.

All three passwords were successfully recovered in well under one minute each.
<img width="1922" height="858" alt="patient_1-pdf_pw_result" src="https://github.com/user-attachments/assets/866192f0-96c7-4b01-82f0-ea803dc1a7c0" />

<img width="1922" height="858" alt="patient_2-pdf_pw_result" src="https://github.com/user-attachments/assets/f36972e7-3e2e-4cba-ad88-2b105c9edc25" />

<img width="793" height="602" alt="patient_3-pdf_pw_result" src="https://github.com/user-attachments/assets/d774e0f1-2ff3-4959-ba2f-b6a58c377567" />

**Impact:**

- Exposure of confidential medical records.
- Ineffective document-level password protection.
- Increased risk of unauthorised access to patient information.<img width="743" height="353" alt="patient_3-metadata_report" src="https://github.com/user-attachments/assets/cfca766a-ac7d-4900-bc26-79c119396baf" />


<img width="1922" height="858" alt="patient_1-pdf_result" src="https://github.com/user-attachments/assets/16609bbf-5540-48d5-b1c0-b5e418b70248" />

<img width="1922" height="858" alt="patient_2-pdf_result" src="https://github.com/user-attachments/assets/a3b5e78a-be6f-4bd1-b900-7d07acc66195" />

<img width="849" height="538" alt="patient_3-pdf_result" src="https://github.com/user-attachments/assets/6b9727cb-3b6d-4758-b21c-791f55fb4690" />

### 3. Sensitive Information Disclosure via PDF Metadata

**Severity:** High

Metadata analysis of one recovered PDF document using ExifTool revealed an internal staff comment referencing an undocumented server-side backup location.

<img width="743" height="353" alt="patient_3-metadata_report" src="https://github.com/user-attachments/assets/d0778c66-e378-4092-bece-e9f20e652f9b" />

**Impact:**

- Disclosure of internal operational information.
- Exposure of server directory information.
- Assistance to further reconnaissance and exploitation.

This discovery provided the lead that enabled the identification of the exposed database backup directory.

### 4. Exposed Directory Listing with Database Backup

**Severity:** Critical

Further investigation of the directory referenced in the PDF metadata revealed a publicly accessible directory with directory listing enabled.

The directory contained a complete SQL database backup that could be downloaded without authentication.
<img width="1342" height="284" alt="old-listing-browser" src="https://github.com/user-attachments/assets/e4f3a1d5-37c0-43ae-ba09-af28f8f20c59" />

**Impact:**

- Unauthorised access to the hospital's database backup.
- Exposure of internal application data.
- Potential compromise of sensitive organisational information.

### 5. Exposure of Employee Personal and Payroll Data

**Severity:** Critical

Analysis of the exposed database backup revealed a staff table containing 30 employee records.

The exposed information included:

- Employee names.
- Job titles and departments.
- Email addresses and phone numbers.
- National identification numbers.
- Monthly salary information (ZAR).

<img width="1059" height="566" alt="old-listing-staff-details" src="https://github.com/user-attachments/assets/f282eb3a-eece-4fe2-90f7-67762576c580" />

**Impact:**

- Employee privacy violations.
- Potential identity theft.
- Targeted social engineering.
- Potential payroll-related fraud.
- Exposure of internal salary structures.

### 6. Exposure of Shareholder and Ownership Data

**Severity:** High

The exposed database also contained a shareholders table with 10 records.

The information included:

- Shareholder names.
- Shareholding percentages.
- Number of shares held.
- Share classes.
- Individual and corporate ownership details.

<img width="730" height="350" alt="old-listing-shareholders-details" src="https://github.com/user-attachments/assets/ce116471-e2bf-4a0f-8756-eefe84193523" />

**Impact:**

- Disclosure of confidential corporate ownership information.
- Potential competitive disadvantage.
- Reputational damage.
- Exposure of information intended for authorised corporate stakeholders.

## 📊 Risk Assessment

The overall assessment identified three Critical findings and three High findings.

The most significant concern was the relationship between the vulnerabilities: the initial authentication bypass enabled access to patient documents, while subsequent document analysis revealed information that led to the exposed database backup.

This ultimately resulted in the exposure of sensitive patient, employee, payroll, and shareholder information.

## 🛡️ Recommendations and Remediation

The following security improvements were recommended:

| # | Recommendation | Priority |
|---|---|---|
| 01 | Implement parameterised SQL queries and prepared statements. | Critical |
| 02 | Disable detailed database error messages in production. | High |
| 03 | Enforce strong, unique passwords for patient documents. | High |
| 04 | Remove sensitive internal metadata from patient-facing documents. | High |
| 05 | Remove or secure publicly accessible backup directories. | Critical |
| 06 | Encrypt database backups and store them outside the public web root. | Critical |
| 07 | Apply the principle of least privilege to backup and staging data. | High |
| 08 | Conduct regular server configuration and content audits. | High |
| 09 | Implement a Web Application Firewall and login rate limiting. | High |

**Immediate Remediation Priorities:**

1. Fix the SQL Injection vulnerability in the Patient Portal authentication mechanism.
2. Secure or remove the exposed database backup directory.
3. Review and restrict access to sensitive employee, patient, and shareholder information.

## 📝 Conclusion

The Mediroza General Hospital penetration testing engagement demonstrated how a single vulnerability in a web application authentication mechanism could escalate into a broader security compromise.

The assessment uncovered multiple weaknesses affecting authentication, document security, metadata handling, server configuration, and sensitive data storage.

The findings reinforced the importance of secure coding practices, effective access control, proper backup management, and continuous security assessments.

This project provided practical experience in reconnaissance, web application security testing, vulnerability exploitation, password auditing, metadata analysis, post-exploitation investigation, risk assessment, and security reporting.

## 📂 Evidence and Documentation

Supporting screenshots and evidence from the engagement are organised in the repository's `Evidence/` directory.

The full penetration testing report is available in the `Report/` directory.

### Repository Structure

```text
Mediroza-Web-Penetration-Testing/
│
├── README.md
│
├── Evidence/
│   ├── figure-01-sql-error.png
│   ├── figure-02-authentication-bypass.png
│   ├── figure-03-patient-reports.png
│   ├── figure-04-password-recovery.png
│   ├── figure-05-password-recovery.png
│   ├── figure-06-john-the-ripper.png
│   ├── figure-07-pdf-metadata.png
│   ├── figure-08-exposed-directory.png
│   ├── figure-09-employee-data.png
│   └── figure-10-shareholder-data.png
│
└── Report/
    └── Mediroza_Pentest_Report.pdf
```

### Areas of Practical Experience

- Network Reconnaissance
- DNS Enumeration
- Web Application Penetration Testing
- SQL Injection
- Authentication Bypass
- Password Security Assessment
- PDF Metadata Analysis
- Information Disclosure
- Post-Exploitation Investigation
- Vulnerability Assessment and Risk Rating
- Security Documentation and Reporting

## ⚠️ Disclaimer

This project was conducted as part of an authorised Networkwalks training engagement. Written authorisation was provided for the assessment, and all testing activities were restricted to the agreed scope.

The findings and evidence presented are intended for educational and professional portfolio purposes.

Sensitive personal information, credentials, and confidential records should be redacted before any public distribution.

---

**Author:** Ojediran Timothy Temidayo  
**Training Organisation:** Networkwalks  
**Project:** Batch B083 – Week 4 Penetration Testing Assessment
