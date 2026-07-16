# Purple Team Lab - Build Guide
*Based on Chapter 9 (Purple Team Infrastructure) and Chapter 10 (Purple Teaming the ATT&CK Tactics)*

This guide is written as a straight-through build order. Do the phases in sequence - each one depends on the previous.

---
---

## Phase 1 - Core Logging & Detection Backbone

Everything else in this lab is worthless without this working first.

- Deploy a **SIEM**. Pick one: Wazuh (free, easiest to self-host), Elastic/ELK, or Splunk (free tier).
  - WAZUH definitely lol
- Deploy an **EDR/XDR agent** on at least one Windows test host and one Linux test host.
  - Wazuh agent is the simplest free option and pairs directly with a Wazuh SIEM.
  - We already have it lol
- Install **Sysmon** on every Windows test host.
  - Use a proven config, not the default - SwiftOnSecurity's config or Olaf Hartong's config.
  - Confirm Sysmon events are actually flowing into the SIEM before moving on.
  - We have already done it lol
- Install **Winlogbeat** (or equivalent) to ship Windows Event Logs + Sysmon logs to the SIEM.
- Build at least one working **dashboard** and one working **alert rule** in the SIEM so you know the pipeline is truly end-to-end.


**Checkpoint before moving on:** you should be able to run a command on a test host and see the resulting event appear in the SIEM within a minute or two.
  - DONE IT, WORKS FOR US!!!
---
---

## Phase 2 - Atomic Testing Layer (Atomic Red Team)

This is the basic building block - single, isolated technique tests.

- Clone the Atomic Red Team repo: `github.com/redcanaryco/atomic-red-team`
- Install the Invoke-Atomic PowerShell framework:
  ```powershell
  IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
  Install-AtomicRedTeam
  ```
- Exclude the ART install folder from AV/EDR scanning before you go further (or every test will get quarantined).
- Install the atomics test-definition folder:
  ```powershell
  IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicsfolder.ps1' -UseBasicParsing)
  Install-AtomicsFolder
  ```
- Learn the four core commands and use them in this order, every time, for every technique you test:
  1. `Invoke-AtomicTest <TechniqueID> -ShowDetails` - read what the test actually does first.
  2. `Invoke-AtomicTest <TechniqueID> -GetPrereqs` - check/install anything the test needs.
  3. `Invoke-AtomicTest <TechniqueID>` - run it.
  4. `Invoke-AtomicTest <TechniqueID> -Cleanup` - remove artifacts.
- Do **not** use the `-All` flag until you're experienced. It can break the host.
- Optional but useful: install **AtomicTestHarnesses** (`Install-Module -Name AtomicTestHarnesses -Scope CurrentUser`) - it tells you whether a test actually succeeded, not just that it ran.

**Checkpoint:** run one simple technique (e.g. T1053.005 scheduled task) manually, confirm it shows up in the SIEM as an event, then clean it up.

---
---

## Phase 3 - Automated Emulation Layer (Caldera)

This is where you move from single techniques to chained, scripted attack chains.

- Deploy the Caldera server (Docker is the easiest route).
- Deploy an agent (Sandcat / "54ndc47") onto a test Windows host.
- Confirm the agent checks in and shows as active in the Caldera GUI.
- Run a **built-in adversary profile** first (e.g. "Signed Binary Proxy Execution") against the agent as a smoke test.
- Build a **custom adversary emulation plan** based on a realistic chain, for example:
  1. Bypass UAC to elevate privileges
  2. Enumerate running processes via PowerShell
  3. Use WMI to simulate admin tasks
  4. Create a local user
  5. Delete Windows Backup / Volume Shadow Copies (simulated ransomware behavior)
- Run the operation, then pull the **Debrief report** to see results and metrics.
- Optional: add a redirector or SSH tunneling between agent and server for realism.

**Checkpoint:** you should have one full multi-step operation completed with a downloadable debrief report.

---
---

## Phase 4 - Documentation & Tracking Layer (VECTR)

VECTR is where red team activity and blue team detection outcomes get tied together and reported.

- Deploy VECTR via Docker.
- Create a **database** - one per engagement scope (e.g. "Q1 Purple Lab").
- Learn the taxonomy before building anything:
  - **Assessment Group** → container for multiple assessments
  - **Assessment** → one exercise, may contain multiple campaigns
  - **Campaign** → the actual simulation/emulation plan (set of techniques)
  - **Test Case** → a single technique (usually pulled from ATT&CK/ART)
- Import the two reference datasets under Administration:
  - MITRE ATT&CK JSON
  - ART YAML
- Build a custom campaign (e.g. Initial Access + Persistence tactics, filtered down to the ART test cases you actually plan to run).
- For each test case, fill in:
  - **Red side:** Operator Guidance or automation variables (ART automation plugs in directly here)
  - **Blue side:** which detection tech applies (SIEM/EDR), expected detection, linked SIGMA rule
- Use **CAMPAIGN ACTIONS → Build Automation Runtime** to generate a bundled `.exe` of all configured test cases (with cleanup scripts included).
- Run that executable on the test machine, generating a results JSON.
- Import that JSON back into VECTR (**CAMPAIGN ACTIONS → Import Log**).
- Manually check the SIEM/EDR for each test case and mark the outcome in VECTR: **blocked / detected / not detected** (add severity if detected, or "was it at least logged" if not).
- Generate the final Word doc report and the high-level assessment report once all test cases are documented.

**Checkpoint:** one fully documented campaign in VECTR with red automation, blue outcomes, and a generated report.

---
---

## Phase 5 - DevOps/Automation Backbone

This phase makes everything above repeatable instead of manual, one-off work.

- Deploy **GitLab** (GitLab CE via Docker is fine) as the central repo + CI/CD platform.
  - Create a project repo (e.g. sync in public SigmaHQ rules + the own custom detections).
  - Use Gitflow branching: `develop` for new work, `master` for validated/deployed rules.
  - Use **merge requests** for any change - description + assigned reviewer, every time.
  - Set up an **issue board** to track work in progress.
  - Set up **milestones** to group and time-box tasks.
  - Write a `.gitlab-ci.yml` pipeline: build/test stage (CI) → review/deploy stage (CD).
- Deploy **Terraform** to provision and tear down disposable infrastructure.
  - Use `terraform apply` to spin environments up, `terraform destroy` to tear them down - don't leave test infra running.
- Deploy **Ansible** for configuration management.
  - Linux targets: SSH key-based auth from the Ansible control host.
  - Windows targets: install PowerShell 3.0 + .NET 4.0, configure a WinRM listener.
  - Write one real playbook covering: hosts (inventory), tasks (sequential steps), roles (reusable groups of tasks), templates (dynamic config files).
- Deploy **HashiCorp Vault** (or equivalent) to store SSH keys, credentials, and secrets - don't hardcode anything.
- Deploy an **orchestrator** - Rundeck is the book's recommendation (AWX/Ansible Tower/Jenkins also work).
  - Configure jobs that call the Ansible playbooks, scripts, or API calls across mixed Windows/Linux targets.
  - Set up role-based access control and enable audit logging.

**Checkpoint:** you can provision a test host, configure it with Ansible, and tear it down - all without touching anything by hand.

---
---

## Phase 6 - Technique Coverage (Chapter 10)

For **every technique below**, do the same three-step loop:
1. **Emulate** it (ART test or Caldera plan)
2. **Detect** it (confirm a SIEM/Sigma rule fires)
3. **Document** it (log the result in VECTR, mark it on the ATT&CK Navigator)

Work through them in this order - it follows the real kill chain:

- **T1566 - Phishing** (Initial Access)
  - Emulate: run a GoPhish campaign against test users
  - Detect: email gateway logs, user-reported phishing, EDR alert on payload execution

- **T1190 - Exploit Public-Facing Application** (Initial Access)
  - Hard to emulate directly - instead, monitor the exposed app/server for post-exploitation signs (webshell execution via Sysmon process command-line detection)

- **T1059 - Command and Scripting Interpreter** (Execution)
  - Emulate: ART tests for T1059.001 (PowerShell)
  - Detect: Sysmon Event ID 1 + full command-line logging + SIEM rule on suspicious flags/encoding

- **T1053 - Scheduled Task/Job** (Persistence)
  - Emulate: ART tests for T1053.005 (Windows `schtasks`); cron/at on Linux (T1053.003/.001)
  - Detect: task creation event logging + Sysmon

- **T1547 - Boot or Logon Autostart Execution** (Persistence)
  - Emulate: ART tests for registry run keys and startup folder persistence
  - Detect: registry modification monitoring, Sysmon Event ID 13

- **T1055 - Process Injection** (Privilege Escalation / Defense Evasion)
  - Emulate: ART tests (DLL injection, process hollowing, etc.)
  - Detect: EDR behavioral detection, Sysmon Event ID 8 (CreateRemoteThread) / 10 (ProcessAccess)

- **T1218 - Signed Binary Proxy Execution** (Defense Evasion, focus on `rundll32.exe`)
  - Emulate: ART tests calling exported functions like `DLLRegisterServer`
  - Detect: Sysmon process creation + command-line parsing; cross-reference against LOLBAS project

- **T1003.001 - OS Credential Dumping: LSASS Memory** (Credential Access)
  - Emulate: ART tests (procdump, comsvcs.dll method, etc.)
  - Detect: Sysmon Event ID 10 (ProcessAccess targeting lsass.exe), EDR alerts

- **T1018 - Remote System Discovery** (Discovery)
  - Emulate: SharpHound/BloodHound collection, ADFind queries
  - Detect: AD query volume/pattern logging, LDAP telemetry

- **T1046 - Network Service Scanning** (Discovery)
  - Emulate: run nmap (or similar) from a compromised host
  - Detect: NetFlow/IDS scan-pattern detection

- **T1021 - Remote Services** (Lateral Movement - RDP/.001, SMB/.002, SSH/.004)
  - Emulate: ART tests or manual RDP/PsExec/SSH lateral movement
  - Detect: logon event correlation (Event ID 4624/4625, logon type 3/10), Sysmon

- **T1560 - Archive Collected Data** (Collection)
  - Emulate: ART tests using CLI archive tools (7zip/rar)
  - Detect: command-line monitoring + unusual archive creation paths/timing

- **T1071 - Application Layer Protocol** (Command and Control)
  - Emulate: stand up a C2 channel (e.g. Cobalt Strike Malleable C2 profile, or an open-source equivalent)
  - Detect: network IDS/hunting, JA3/TLS fingerprinting, DNS anomaly detection

- **T1041 - Exfiltration Over C2 Channel** (Exfiltration)
  - Emulate: push data out over the existing C2 channel
  - Detect: volume/burst detection on the protocol used, NetFlow analysis

- **T1567 - Exfiltration Over Web Service** (Exfiltration)
  - Emulate: rclone, OneDrive sync abuse, FileZilla/SFTP upload
  - Detect: DLP tooling, monitoring/sinkholing of cloud storage domains

- **T1490 - Inhibit System Recovery** (Impact)
  - Emulate: ART tests deleting Volume Shadow Copies / backup catalog
  - Detect: backup/VSS deletion event monitoring (e.g. Event ID 524)

**Reference material to pull detection/hardening logic from:**
- SIGMA rules: `github.com/SigmaHQ/sigma`
- MITRE CAR analytics: `car.mitre.org`
- Awesome Hardening: `github.com/decalage2/awesome-security-hardening`
- ATT&CK-to-NIST control mapping: `github.com/center-for-threat-informed-defense/attack-control-framework-mappings`
- MITRE ATT&CK Navigator (for tracking coverage visually): `mitre-attack.github.io/attack-navigator`

---
---

## Final Deliverables Checklist

- [ ] Working SIEM + Sysmon + EDR pipeline, verified end-to-end
- [ ] ART installed and at least 5 techniques manually tested and cleaned up
- [ ] One full Caldera operation run with a custom adversary profile + debrief report
- [ ] One fully documented VECTR campaign (red automation + blue outcomes + generated report)
- [ ] GitLab repo with CI/CD pipeline, Gitflow branches, and merge request history
- [ ] Terraform provisioning/destroying test infra on demand
- [ ] At least one working Ansible playbook run through Rundeck
- [ ] All 16 techniques from Chapter 10 emulated, detected, and marked on an ATT&CK Navigator layer
- [ ] Final report(s) exported from VECTR
