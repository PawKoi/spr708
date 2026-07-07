# Lab Instructions: Blue Team - Detect & Correlate

## What to Do and Where

---

## PART 1: WINDOWS LOG COLLECTION

### 1.1 Configure Windows Event Forwarding (WEF)

**Where: Domain Controller**

**What to do:**
- Set up the Windows Event Collector service
- Create a subscription for collecting Security events from all domain-joined machines
- Configure the subscription to filter out noisy events (especially EventID 4624 with LogonType 3)
- Create separate subscriptions for domain controllers vs workstations
- Test that events are being received from a test workstation

**Where: Workstations and Servers**

**What to do:**
- Configure Windows Remote Management (WinRM) to accept WEF subscriptions
- Verify local audit policies are enabled (use Microsoft Security Compliance Toolkit)
- Ensure the Windows Event Log service is running
- Test that events are being forwarded to the collector

---

### 1.2 Deploy Sysmon

**Where: All Windows Machines**

**What to do:**
- Download Sysmon from Microsoft Sysinternals
- Download a configuration file (use Olaf Hartong's modular config)
- Install Sysmon as a service with the configuration file
- Verify Sysmon is running (check services.msc or Event Viewer)
- Test by generating a process creation event and verify it appears in Event Viewer

**Where: Domain Controller (Central Management)**

**What to do:**
- Create a GPO to deploy Sysmon to all workstations
- Place the Sysmon configuration file on a network share
- Create a scheduled task that pulls the latest config hourly
- Test deployment on a test workstation before full rollout

---

## PART 2: LINUX LOG COLLECTION

### 2.1 Configure Auditd

**Where: Linux Servers (Web Server)**

**What to do:**
- Install the auditd package
- Create audit rules for sensitive files (/etc/passwd, /etc/shadow, /var/log/auth.log)
- Configure rules to monitor process execution
- Set up auditing for failed authentication attempts
- Start and enable auditd service
- Verify logs are being written to /var/log/audit/audit.log

### 2.2 Configure Linux Log Forwarding

**Where: Linux Servers**

**What to do:**
- Configure rsyslog or syslog-ng to forward logs to central collector
- Include auth.log, syslog, and audit logs
- Test log forwarding by generating a test log entry
- Verify logs appear on the central collector

---

## PART 3: NETWORK DETECTION

### 3.1 Deploy Suricata IDS

**Where: IDS Server**

**What to do:**
- Install Suricata
- Configure HOME_NET variable with your internal IP ranges
- Enable eve.json output format
- Enable protocol parsers: HTTP, DNS, TLS
- Enable JA3 fingerprinting
- Download and enable Emerging Threats rules
- Test with a simple ping to verify alerts are generated

### 3.2 Deploy Zeek (Optional)

**Where: IDS Server**

**What to do:**
- Install Zeek
- Enable connection logging, DNS logging, HTTP logging
- Configure to generate logs in JSON format
- Test by generating network traffic and checking logs

### 3.3 Configure Network Monitoring

**Where: Firewall/Switch**

**What to do:**
- Configure port mirroring/SPAN port on switch
- Mirror traffic from critical segments (DMZ, server VLAN)
- Send mirrored traffic to IDS server
- Verify traffic is reaching Suricata

---

## PART 4: FIREWALL LOGGING

### 4.1 Configure Firewall Log Collection

**Where: Firewall (pfSense/OPNsense)**

**What to do:**
- Enable logging for ALLOWED outbound connections
- Enable logging for DENIED internal zone traffic
- Disable logging for inbound internet noise
- Configure firewall to send logs to central collector via syslog
- Set log format to JSON or CSV

### 4.2 Firewall Log Filtering

**Where: Log Collector**

**What to do:**
- Create a filter to drop inbound internet noise before SIEM ingestion
- Enrich firewall logs with threat intelligence (IOC matching)
- Only send enriched/matched events to SIEM
- Store remaining logs in a log lake for forensic purposes

---

## PART 5: WEB AND PROXY LOGS

### 5.1 Configure Web Server Logging

**Where: Web Server**

**What to do:**
- Enable detailed access logging (including response codes, User-Agent, referer)
- Configure logs in JSON format
- Include response time, bytes sent, and error logs
- Send logs to central collector

### 5.2 Configure Web Application Firewall (WAF)

**Where: WAF/Web Server**

**What to do:**
- Enable WAF logging
- Configure to detect common attacks (SQL injection, XSS)
- Set up rules for 401/403/404/500 status code monitoring
- Forward WAF logs to central collector

---

## PART 6: SIEM CONFIGURATION

### 6.1 SIEM Setup and Ingestion

**Where: SIEM Server (Splunk/ELK)**

**What to do:**
- Install SIEM solution
- Create data inputs for all log sources:
  - Windows Event Logs
  - Sysmon logs
  - Linux auditd logs
  - Suricata alerts (eve.json)
  - Firewall logs
  - Web server access logs
- Apply data models/normalization (CIM for Splunk, ECS for Elastic)
- Validate data is being ingested

### 6.2 Create Detection Queries

**Where: SIEM Search Interface**

**What to do:**

**Query 1: Lateral Movement Detection**
- Create a query that finds authentication events
- Group by source and destination hosts
- Filter out local authentications
- Count unique destinations per source
- Set threshold (e.g., >4 destinations in 24 hours)
- Schedule query to run every 15 minutes

**Query 2: Persistence Detection**
- Query antivirus logs for blocked threats
- Group by threat name and source IP
- Count distinct days each threat appears
- Alert when same threat appears on >3 days

**Query 3: Web Attack Detection**
- Query web logs for 403/404/500 status codes
- Count occurrences per source IP
- Alert on >50 errors from single IP in 24 hours

**Query 4: Brute Force Detection**
- Query authentication logs
- Count failed logins per user per source IP
- Alert on >10 failures in 15 minutes

---

## PART 7: THREAT INTELLIGENCE

### 7.1 Deploy MISP

**Where: Threat Intel Server**

**What to do:**
- Install MISP instance
- Create user accounts and API keys
- Connect to public MISP feeds (CIRCL, OTX)
- Configure automatic feed updates
- Tag indicators with trust/quality levels

### 7.2 Create IOC Enrichment Pipeline

**Where: Log Collector**

**What to do:**
- Set up a cache database (Redis/Memcached) for IOC lookup
- Create an enrichment script that:
  - Checks each event IP/domain/hash against MISP
  - Caches results for 1 hour
  - Adds threat intelligence fields to events
- Test enrichment on a sample log

### 7.3 Implement Attack Prediction

**Where: Threat Intel Server**

**What to do:**
- Set up dnstwist to monitor domain typosquatting
- Configure certificate transparency monitoring
- Monitor paste sites for company data leaks
- Implement AIL framework for darknet monitoring

---

## PART 8: DECEPTIVE TECHNOLOGY

### 8.1 Deploy OpenCanary Honeypot

**Where: Honeypot Server**

**What to do:**
- Install OpenCanary
- Configure fake services: HTTP, SSH, FTP, SMB, RDP, MySQL
- Set IP whitelist for internal IPs
- Enable logging to JSON file
- Forward logs to SIEM as alerts
- Place honeypot in DMZ and internal network

### 8.2 Create Active Directory Honey Tokens

**Where: Domain Controller**

**What to do:**
- Create fake user accounts (e.g., svc_backup_admin)
- Create fake computer objects (e.g., SQL-BACKUP-01)
- Set realistic descriptions for all fake objects
- Disable logon hours (but keep account enabled)
- Create fake groups with sensitive names
- Apply auditing on all honey tokens

### 8.3 Create Honeyfiles

**Where: File Servers**

**What to do:**
- Create fake files on network shares:
  - passwords.xlsx
  - backup-sensitive.sql
  - financial-data.csv
  - employee-salary.xlsx
- Enable object access auditing on these files
- Configure file permissions to allow read access
- Forward audit events to SIEM

### 8.4 Configure DNS Honey Tokens

**Where: DNS Server**

**What to do:**
- Create DNS A records for fake computer names
- Point them to honeypot IP addresses
- Monitor DNS queries to these records

---

## PART 9: VULNERABILITY SCANNING

### 9.1 Deploy Vulnerability Scanner

**Where: Scanner Server**

**What to do:**
- Install OpenVAS or Nessus
- Configure credentials for authenticated scanning
- Set up scanning schedules (weekly for servers, quarterly for workstations)
- Define scan targets (all internal IP ranges)
- Configure to exclude DoS tests

### 9.2 Vulnerability Management

**Where: SIEM/Reporting**

**What to do:**
- Parse vulnerability scan reports for CVEs
- Extract CVE IDs into dedicated fields
- Correlate vulnerability findings with IDS alerts
- Create cross-correlation rule:
  - IF vulnerability scan detected CVE-XXXX-YYYY on host
  - AND IDS detected exploitation attempt of same CVE
  - THEN generate high priority alert

---

## PART 10: SIEM CORRELATION RULES

### 10.1 Create Cross-Correlation Rules

**Where: SIEM Server**

**What to do:**

**Rule 1: Vulnerability Exploitation Attempt**
- Create rule that links vulnerability scanner results with IDS alerts
- Match on CVE ID
- Alert when both exist within 7 days

**Rule 2: Impossible Travel**
- Query authentication logs
- Get GeoIP enrichment for source IPs
- Calculate distance between consecutive logins for same user
- Alert if distance exceeds 1000km in 1 hour

**Rule 3: Data Exfiltration**
- Query firewall logs for outbound connections
- Sum bytes per source IP per hour
- Alert if bytes exceed 100MB in 1 hour

**Rule 4: Malware Beaconing**
- Query firewall/proxy logs
- Count connections to same external IP per source
- Alert if >50 connections to same IP in 1 hour

### 10.2 Create Dashboards

**Where: SIEM Interface**

**What to do:**
- Create SOC dashboard showing:
  - Active alerts count
  - Alerts by severity
  - Alerts by MITRE tactic
  - Top attacking IPs
  - Top affected hosts

- Create threat hunting dashboard:
  - Lateral movement detection results
  - Persistence detection results
  - Web attack patterns

- Create compliance dashboard:
  - Log collection coverage (%)
  - Vulnerability status
  - Patch compliance

---

## PART 11: TESTING AND VALIDATION

### 11.1 Functional Test Cases

**Where: Test Environment**

**What to do:**

**Test 1: Log Collection**
- Login to a domain workstation
- Verify Windows Security Event 4624 appears in SIEM
- Check that EventID 4624 with LogonType 3 is filtered out

**Test 2: Sysmon Detection**
- Run a suspicious command (e.g., powershell -c "whoami")
- Verify Sysmon EventID 1 appears in SIEM

**Test 3: IDS Alert**
- Run nmap scan against honeypot
- Verify Suricata generates alert in eve.json
- Verify alert appears in SIEM

**Test 4: Lateral Movement Detection**
- Run PSExec from workstation to file server
- Verify Splunk query triggers alert
- Check alert is enriched with source/destination info

**Test 5: Honey Token Alert**
- Query AD for fake user object
- Verify EventID 4662 appears in SIEM
- Check ObjectGUID is resolved to object name

**Test 6: Web Attack Detection**
- Send 100 malformed requests to web server
- Verify Splunk query shows >50 error status codes
- Check alert is generated

### 11.2 Performance Testing

**What to do:**
- Measure log volume per day after filtering
- Verify volume is under 10GB/day for Windows logs
- Check SIEM CPU/memory usage during peak hours
- Test IDS performance under full traffic load
- Verify enrichment pipeline doesn't cause delays

---

## PART 12: DOCUMENTATION

### 12.1 Create Configuration Documentation

**What to document:**
- All log sources and their configuration
- WEF subscription configurations
- Sysmon installation and config
- Suricata configuration files
- SIEM query definitions
- Alert thresholds and rules

### 12.2 Create Playbooks

**What to create:**
- Incident response playbook for each alert type:
  - Lateral movement detected
  - Persistence mechanism found
  - Web attack detected
  - Honey token accessed
  - Brute force attack detected

### 12.3 Create Dashboard Reports

**What to document:**
- Weekly SOC report template
- Monthly security metrics report
- Quarterly capability maturity report

---

## PART 13: VIDEO DEMONSTRATION

### 13.1 Infrastructure Overview

**What to show:**
- All running VMs with network diagram
- All services running and connected
- Log collection working (show logs flowing)

### 13.2 Detection Demonstrations

**What to show:**

**Lateral Movement:**
1. Run PSExec from workstation
2. Show Splunk query results with alert
3. Show enriched event with threat intel

**Persistence Detection:**
1. Schedule recurring malicious process
2. Show antivirus blocked events over 4 days
3. Show Splunk query displaying persistence pattern

**Web Attack Detection:**
1. Run directory brute force against web server
2. Show web logs with 403/404 errors
3. Show Splunk query alerting on >50 errors

**Honey Token:**
1. Query fake AD user with BloodHound
2. Show Event 4662 generated
3. Show SIEM alert with enriched object name

### 13.3 Reporting Demonstration

**What to show:**
- SIEM dashboard with active alerts
- Threat hunting reports
- Compliance metrics

---

## DELIVERABLE CHECKLIST

**Report (Springer Template):**
- [ ] Process and procedure documentation with all tables/figures
- [ ] Security enhancement explanation
- [ ] Business requirements with unique IDs
- [ ] Functional test cases with coverage table
- [ ] Infrastructure diagrams

**Video Demonstration:**
- [ ] Dual-screen format (presenter + content)
- [ ] Clear audio in English
- [ ] Live demonstrations of all tools
- [ ] Full infrastructure shown working
- [ ] At least 10 minutes

**Configuration Files:**
- [ ] WEF subscription XML
- [ ] Sysmon config file
- [ ] Suricata config (suricata.yaml)
- [ ] Auditd rules file
- [ ] Splunk/ELK queries
- [ ] OpenCanary config
- [ ] MISP feed configuration

**Test Evidence:**
- [ ] Screenshots of each test case execution
- [ ] Log excerpts showing detection
- [ ] Screenshots of alerts in SIEM
- [ ] Dashboard screenshots
- [ ] Test case coverage matrix