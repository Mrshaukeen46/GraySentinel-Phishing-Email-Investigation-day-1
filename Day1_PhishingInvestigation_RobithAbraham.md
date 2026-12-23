### Step 5: VirusTotal Domain Investigation

**Investigated Domain:** blog1seguimentmydomaine2bra.me

**VirusTotal Results:**
- Security vendors flagged: 0/92
- DNS A Record: 15.197.212.58
- Nameservers: dns1.name-services.com through dns5.name-services.com
- Certificate Issuer: GoDaddy
- Certificate Subject: www.mrsz.io
- Certificate validity: 06 August 2024 – 06 August 2025

**Analysis:**

VirusTotal showed zero security vendors flagging the domain as malicious at the time of inspection.

However, a zero-detection result does not establish that the domain is legitimate.

The certificate subject differs from the investigated domain. This is an unusual association that requires further investigation.

**Assessment:** Suspicious context; domain reputation remains inconclusive.


### Step 6: Sender IP Reputation Investigation

**Investigated IP:** 137.184.34.4

**Tool:** AbuseIPDB

**Results:**
- Abuse Confidence Score: 0%
- Total Reports: 13
- Distinct Reporters: 9
- Latest Report: 7 months ago
- Reports in Last 60 Days: None
- ISP: DigitalOcean, LLC
- Usage Type: Data Center/Web Hosting/Transit
- ASN: AS14061
- Country: United States
- City: Santa Clara, California
- Hostname: 1627707.cloudwaysapps.com

**Analysis:**

The investigated IP address is associated with DigitalOcean hosting infrastructure.

AbuseIPDB displayed 13 historical reports from 9 distinct reporters. However, the current abuse confidence score was 0%, with no reports during the preceding 60 days.

**Assessment:** Historical abuse activity identified. Current malicious reputation not established.
### Step 7: DNS and WHOIS Investigation

**Target Domain:** blog1seguimentmydomaine2bra.me

**Tools:** Kali Linux, dig, WHOIS

**Observed Findings:**

- NS lookup: NXDOMAIN
- MX lookup: NXDOMAIN
- WHOIS lookup: Domain not found
- DNS authority: a0.nic.me
- DNS administrator: hostmaster.donuts.email

**Analysis:**

The current DNS queries returned NXDOMAIN for NS and MX records, indicating that the domain was not found in the DNS responses.

The WHOIS lookup also returned Domain not found.

These findings describe the domain's current lookup status and do not establish its historical DNS or registration status at the time the phishing email was received.

**Assessment:** Domain currently unresolved; historical status inconclusive.
