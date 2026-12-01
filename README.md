# SSH Brute-Force Detection & Incident Response

## Project Overview

This project demonstrates the simulation, detection,
investigation, and remediation of SSH brute-force
activity within a controlled Kali Linux environment.

The objective was to identify suspicious authentication
patterns, analyze security logs, validate threshold-based
detection, and implement security controls to reduce
unauthorized access attempts.

## Skills Demonstrated

- Security monitoring and incident investigation
- Linux authentication log analysis
- Threat detection and threshold validation
- SSH security hardening
- Security control implementation
- Remediation and validation
- Network troubleshooting
- MITRE ATT&CK mapping

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Network Mode | NAT |
| Target IP | 127.0.0.1 |
| Target Account | soclab |
| Protocol | SSH |
| Destination Port | 22 |
| Logging Tool | Journalctl |

## 1. Network Connectivity

Resolved network connectivity issues by correcting
the virtual machine network adapter configuration,
restoring access to Kali Linux repositories.

![Network Connectivity](00-network-connectivity.png)

## 2. SSH Service Deployment

Installed OpenSSH Server, started the SSH service,
and verified that it was actively listening on port 22.

```bash
sudo systemctl start ssh
sudo systemctl status ssh
```

![SSH Service Validation](01-ssh-service-validation.png)

## 3. Test Account Creation

Created a dedicated, non-privileged test account
named soclab for controlled authentication testing.

![Test Account Creation](02-test-account-creation.png)

## 4. Brute-Force Simulation

Simulated repeated unsuccessful SSH authentication
attempts against the local test account.

Monitored authentication events in real time using:

```bash
sudo journalctl -u ssh -f
```

Successfully captured failed password attempts,
authentication failures, and connection termination.

![Failed SSH Authentication](03-failed-ssh-authentication.png)

## 5. Authentication Log Investigation

Filtered SSH authentication logs to isolate failed
password events and quantify suspicious activity.

```bash
sudo journalctl -u ssh --since today | grep -i "failed password"

sudo journalctl -u ssh --since today | grep -ic "failed password"
```

### Investigation Findings

| Indicator | Finding |
|---|---|
| Source IP | 127.0.0.1 |
| Target Account | soclab |
| Initial Failed Attempts | 3 |
| First Failure | 12:27:25 |
| Last Failure | 12:27:36 |
| Authentication Result | Denied |
| Activity Classification | Simulated Password Guessing |

![Authentication Log Analysis](04-authentication-log-analysis.png)

## 6. Threshold-Based Threat Detection

Established a demonstration detection threshold
of three failed SSH authentication attempts within
a five-minute window.

```bash
sudo journalctl -u ssh --since "5 min ago" | grep -ic "failed password"
```

Validated the detection threshold by generating
fresh authentication failures and confirming that
three events were recorded within the defined window.

This detection logic was validated manually and
could be extended into an automated alerting solution.

![Detection Threshold Validation](05-detection-threshold-validation.png)

## 7. MITRE ATT&CK Mapping

| Category | Classification |
|---|---|
| Tactic | Credential Access |
| Technique | T1110 - Brute Force |
| Sub-Technique | T1110.001 - Password Guessing |

Reference:
https://attack.mitre.org/techniques/T1110/001/

## 8. Security Hardening and Remediation

Implemented an SSH security control to limit
authentication attempts per connection.

Modified the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Applied the following configuration:

```text
MaxAuthTries 2
```

Validated the configuration and restarted the service.

```bash
sudo sshd -t
sudo systemctl restart ssh
```

## 9. Remediation Validation

### Server-Side Validation

Confirmed that the SSH server enforced the configured
authentication limit and terminated the connection
after two failed password attempts.

Server logs recorded:

- Maximum authentication attempts exceeded
- Too many authentication failures
- Connection termination

![Server-Side Remediation](07-remediation-validation.png)

### Client-Side Validation

Confirmed from the SSH client that the connection
was terminated after reaching the configured
authentication limit.

![Client-Side Disconnect](08-ssh-client-disconnect.png)

### Before and After Comparison

| Security Control | Before | After |
|---|---|---|
| Observed Failed Password Attempts | 3 | 2 |
| Authentication Limit | Default | MaxAuthTries 2 |
| Custom Hardening | Not Configured | Implemented |
| Remediation Validation | Not Tested | Successful |

## 10. Recommendations

- Implement Fail2Ban for automated IP blocking.
- Disable password-based SSH authentication where possible.
- Implement SSH key-based authentication.
- Restrict SSH access using firewall policies.
- Integrate authentication logs into a centralized SIEM.
- Automate threshold-based security alerting.

The implemented control limits authentication attempts
per connection but does not independently prevent
repeated attempts across multiple connections.

## Conclusion

Successfully completed a controlled SSH brute-force
simulation, investigated authentication failures,
validated threshold-based detection logic, and
implemented SSH security hardening.

Remediation was verified through both server-side
authentication logs and client-side connection
termination.

This project demonstrates practical experience across
the security operations lifecycle, including threat
simulation, detection, investigation, remediation,
and security control validation.

## Disclaimer

All testing was performed within an authorized,
controlled local virtual lab for educational and
defensive cybersecurity purposes.
