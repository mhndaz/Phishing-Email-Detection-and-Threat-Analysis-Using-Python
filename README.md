# Phishing-Email-Detection-and-Threat-Analysis-Using-Python



# 🛡️ PhishGuard – Email Threat Analysis Platform

A Python-based cybersecurity web application for detecting, analyzing, and investigating phishing emails using email forensics, threat intelligence, and risk-based analysis.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Flask](https://img.shields.io/badge/Framework-Flask-black.svg)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-red.svg)
![Database](https://img.shields.io/badge/Database-SQLite-blue.svg)
![Testing](https://img.shields.io/badge/Testing-Pytest-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## 📌 Project Overview

PhishGuard is a Flask-based email threat analysis platform designed to identify suspicious email characteristics and potential phishing attempts.

The application allows users to upload `.eml` email files and automatically analyze their contents, including email headers, sender information, IP addresses, URLs, attachments, and email authentication results.

It combines local email analysis with optional external threat intelligence services to generate a risk score and security verdict.

PhishGuard is designed as a local cybersecurity laboratory application for educational purposes, security research, and phishing investigation demonstrations.

## 🎯 Project Objectives

- Detect potentially malicious and phishing emails.
- Extract and analyze email headers and metadata.
- Identify suspicious URLs and domains.
- Investigate sender IP addresses and domain reputation.
- Examine SPF, DKIM, and DMARC authentication results.
- Calculate an email risk score based on suspicious indicators.
- Maintain a history of previous email analyses.
- Generate downloadable JSON investigation reports.
- Integrate free and optional threat intelligence services.

## ✨ Key Features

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
| VirusTotal | IP, domain, URL, and file-hash reputation | Optional API |
| DNS | A, MX, TXT, and NS records | Automatic |
| WHOIS | Domain registration information | Automatic |
| MXToolbox | DNS and blacklist investigation | Manual |
| URLScan.io | URL investigation | Manual |
| ANY.RUN | Malware sandbox investigation | Manual |
| Hybrid Analysis | Malware analysis | Manual |

External lookups can be enabled or disabled through environment configuration.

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

## 🖥️ Application Preview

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

## 🏗️ Project Architecture

```text
PhishGuard/
│
├── app.py
├── analyzer.py
├── integrations.py
├── requirements.txt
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
│   └── test_email.eml
│
├── reports/
│
└── tests/
    └── test_analyzer.py
