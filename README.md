
#  Email Threat Analysis Platform

A Python-based cybersecurity web application for detecting, analyzing, and investigating phishing emails using email forensics, threat intelligence, and risk-based analysis.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Flask](https://img.shields.io/badge/Framework-Flask-black.svg)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-red.svg)

---

##  Project Overview

MHNDaz-Phish is a Flask-based email threat analysis platform designed to identify suspicious email characteristics and potential phishing attempts.

The application allows users to upload `.eml` email files and automatically analyze their contents, including email headers, sender information, IP addresses, URLs, attachments, and email authentication results.

It combines local email analysis with optional external threat intelligence services to generate a risk score and security verdict.

MHNDaz-Phish is designed as a local cybersecurity laboratory application for educational purposes, security research, and phishing investigation demonstrations.

##  Project Objectives

- Detect potentially malicious and phishing emails.
- Extract and analyze email headers and metadata.
- Identify suspicious URLs and domains.
- Investigate sender IP addresses and domain reputation.
- Examine SPF, DKIM, and DMARC authentication results.
- Calculate an email risk score based on suspicious indicators.
- Maintain a history of previous email analyses.
- Generate downloadable JSON investigation reports.
- Integrate free and optional threat intelligence services like VirusTotal.

##  Key Features

### 1. Email Parsing and Header Analysis

- Upload and parse `.eml` files.
- Extract sender, recipient, subject, and email body.
- Analyze email headers.
- Extract publicly routable sender IP addresses from Received headers.
- Calculate SHA-256 hashes of attachments.

### 2. URL Inspection

- Automatically extract URLs from email content.
- Identify URL shorteners.
- Detect IP addresses used as URL hosts.
- Identify URLs containing embedded user information.
- Examine HTTPS usage.
- Extract associated domains for further investigation.

### 3. Email Authentication Analysis

Analyze available authentication results for:

- **SPF:** Sender Policy Framework
- **DKIM:** DomainKeys Identified Mail
- **DMARC:** Domain-based Message Authentication, Reporting and Conformance

The current implementation reads authentication results from email headers and retrieves SPF and DMARC-related DNS records when external lookups are enabled.

> **Note:** Header parsing is not equivalent to independent cryptographic DKIM verification or complete SPF/DMARC validation.

### 4. Attachment Analysis

- Extract attachment filenames.
- Identify file extensions.
- Calculate SHA-256 hashes.
- Flag potentially dangerous file extensions.
- Support optional file-hash reputation lookups through VirusTotal.

Attachments are never executed by the application.

### 5. Threat Intelligence Integration

| Service | Purpose | Integration |
|---|---|---|
| VirusTotal | IP, domain, URL, and file-hash reputation | API |
| DNS | A, MX, TXT, and NS records | Automatic |
| WHOIS | Domain registration information | Automatic |



### 6. Risk Scoring and Threat Classification

PhishGuard evaluates suspicious indicators and assigns a risk score between **0 and 100**.

The scoring system considers:

- Suspicious email wording.
- URL shorteners.
- IP-based URL hosts.
- Embedded URL credentials.
- Potentially dangerous attachment extensions.
- Failed email authentication results.
- Available VirusTotal reputation findings.

The application generates a verdict based on the calculated score.

#### Risk Classification

| Risk Score | Classification |
|---|---|
| 0–9 | No Strong Indicators |
| 10–24 | Review Required |
| 25–49 | Suspicious |
| 50–100 | High Risk |

> **Important:** These classifications are heuristic indicators, not definitive proof that an email is legitimate or malicious.

### 7. Analysis History and JSON Reports

- Store previous analysis results in SQLite.
- Display recent email investigations.
- Review previous risk scores and verdicts.
- Download individual investigation reports in JSON format.

##  Application Preview

The application provides a web-based dashboard with email upload functionality, investigation history, and detailed analysis results.

### Main Dashboard

- Upload email files.
- Start email analysis.
- View recent investigation history.

### Analysis Results

- Email metadata.
- Sender IP addresses.
- URL inspection.
- Attachment analysis.
- Authentication results.
- External threat intelligence.
- Risk score and final verdict.

##  Project Architecture

```text
MHNDaz-Guard/
│
├── app.py
├── analyzer.py
├── integrations.py
├── .env
├── .gitignore
│
├── templates/
│   ├── base.html
│   ├── index.html
│   └── result.html
│
├── static/
│   └── style.css
│    
├── samples/
│   ├── low_risk.eml
│   ├── medium_risk.eml
│   └── high_risk.eml
│
├── reports/
│
└── tests/
    └── test_analyzer.py

```

## Now I'm going to create 3 samples Email to demonstrate 3 cases   

## Case 01 – Legitimate Email

**Risk Score:** `0/100 – No Strong Indicators`

**Scenario:** A normal business email with no suspicious indicators.

<img width="550" height="850" alt="dgr" src="assets/images/Low_Risk.png" />

## Case 02 – Suspicious Email

**Risk Score:** `45/100 – Suspicious`

**Scenario:** An email claiming to be from an account support team, asking the recipient to review an account notification.

<img width="550" height="850" alt="dgr" src="assets/images/MEDIUM_Risk.png" />


### Analysis Results

- HTTP URL instead of HTTPS.
- Generic account-related wording.
- Sender domain is not independently verified as a trusted organization.
- No attachment.

**Verdict:** Suspicious.

---

## Case 03 – High-Risk Phishing Email

**Risk Score:** `75/100 – High Risk`

**Scenario:** An email pretending to be an urgent security notification, containing suspicious links and an attachment.



<img width="550" height="850" alt="dgr" src="assets/images/critical_risk1.png" />

---

<img width="550" height="850" alt="dgr" src="assets/images/critical_risk2.png" />

---

<img width="550" height="850" alt="dgr" src="assets/images/critical_risk2.png" />


### Analysis Results

- Urgent and threatening language.
- IP address used directly in URL.
- HTTP instead of HTTPS.
- Failed authentication indicators.
- Suspicious `.exe` attachment.
- Multiple phishing indicators.

**Verdict:** High Risk.

---

## Final Presentation Summary

| Case | Email Type | Risk Score | Verdict |
|---|---|---|---|
| Case 01 | Legitimate | 0/100 | No Strong Indicators |
| Case 02 | Suspicious | 45/100 | Suspicious |
| Case 03 | Phishing | 75/100 | High Risk |

---


## Important Notes

- HTTP URL instead of HTTPS.
- Generic account-related wording.
- Sender domain is not independently verified as a trusted organization.
- No attachment.


- The application calculates risk scores based on its implemented detection rules. These samples represent the three intended scenarios, but the exact scores depend on the implementation and enabled integrations.
- Risk scores are generated using the application's implemented detection rules.
- Results may vary depending on enabled integrations and available threat intelligence data.
- Email authentication results read from headers are not equivalent to independent cryptographic verification.







