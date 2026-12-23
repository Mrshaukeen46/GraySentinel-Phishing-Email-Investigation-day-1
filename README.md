# GraySentinel-Phishing-Email-Investigation-day-1
# Phishing Email Investigation – Day 1

**Project:** Phishing Email Analysis and Investigation  
**Role:** Cybersecurity Analyst / SOC Analyst  
**Platform:** Kali Linux  
**Investigation Type:** Email Threat Analysis

## 1. Objective

Investigate a suspicious phishing email to identify potential malicious indicators, understand the attack techniques, and assess the email's legitimacy.

## 2. Tools Used

- Kali Linux
- Thunderbird / Email Parser
- `grep`
- `cat`
- `whois`
- `nslookup`
- VirusTotal
- MXToolbox
- CyberChef

## 3. Investigation Steps

### Step 1: Collect the Email Sample

Collected a suspicious email sample in `.eml` format.

**Evidence:** `sample-1.eml`

### Step 2: Extract Email Headers

Analyzed the following email header fields:

- From
- To
- Subject
- Return-Path
- Received
- Message-ID
- Reply-To
- Authentication-Results

### Step 3: Analyze Email Authentication

Investigated:

- SPF (Sender Policy Framework)
- DKIM (DomainKeys Identified Mail)
- DMARC (Domain-based Message Authentication, Reporting and Conformance)

### Step 4: Identify Suspicious Indicators

Checked for:

- Sender address spoofing
- Suspicious domains
- Mismatched reply-to addresses
- Suspicious URLs
- Unexpected attachments
- Social engineering techniques

### Step 5: Domain Investigation

Performed domain intelligence checks using:

```bash
whois suspicious-domain.com
```

DNS lookup:

```bash
nslookup suspicious-domain.com
```

### Step 6: Document Findings

Recorded suspicious indicators and investigation evidence for further analysis.

## 4. Indicators of Compromise (IOC)

| Indicator | Finding |
|---|---|
| Sender Email | To be documented |
| Sender Domain | To be documented |
| Source IP | To be documented |
| Suspicious URL | To be documented |
| Attachment | To be documented |
| SPF | To be documented |
| DKIM | To be documented |
| DMARC | To be documented |

## 5. Investigation Conclusion

The suspicious email was examined through header analysis, authentication checks, domain investigation, and IOC identification.

The final classification should be based on the collected evidence:

- Phishing
- Suspicious
- Legitimate
- Inconclusive

## 6. Repository Structure

```text
Phishing-Email-Investigation-Day-1/
│
├── README.md
├── evidence/
│   ├── sample-1.eml
│   ├── email_headers.txt
│   └── whois_results.txt
│
├── screenshots/
│   ├── header_analysis.png
│   ├── domain_analysis.png
│   └── investigation_results.png
│
└── report/
    └── investigation_report.pdf
```

## 7. Skills Demonstrated

- Email Header Analysis
- Phishing Detection
- OSINT Investigation
- DNS Analysis
- IOC Identification
- Threat Intelligence
- SOC Investigation and Reporting

**Author:** Robith Abraham  
**Project:** Cybersecurity – Phishing Email Investigation  
**Environment:** Kali Linux
