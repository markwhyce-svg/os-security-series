# 🖥️ Operating System Security Lab Series

This lab series explores practical OS-level security techniques using both **Windows** and **Linux**. From configuring Group Policy Objects in Active Directory to deploying systemd services, blocking brute-force SSH attacks, and exploiting insecure SUID apps, each lab demonstrates how to secure and monitor critical systems at the OS level.

> 💡 These projects complement my IAM and cloud security labs by deepening my understanding of local OS security controls, privilege escalation, scripting, and system-level hardening.

---

## 📂 Project Index

| Lab | Title | Key Concepts |
|-----|-------|--------------|
| ✅ 1 | Windows Server + GPO Enforcement | ADDS, domain join, Group Policy, security hardening |
| ✅ 2 | PowerShell Security Automation | Service audit, unsigned software, firewall rules |
| ✅ 3 | Netcat & nftables: Network Service Lockdown | TCP connections, firewall rules, nftables |
| ✅ 4 | Deploying a Secure SUID Weather App | SUID, POSIX compliance, file write abuse |
| ✅ 5 | Privilege Escalation via .bashrc Injection | SUID escalation, bashrc overwrite, reverse shell |
| ✅ 6 | AppArmor & nftables: Defense-in-Depth | syscall restrictions, AppArmor profiles, IP filtering |
| ✅ 7 | SSH Brute-Force Detection with journalctl | SSH logs, failed logins, filtering, brute-force patterns |
| ✅ 8 | Systemd Weather Polling with Journald Logs | systemd unit, timer service, journald monitoring |
| ✅ 9 | GPG + gcsfuse: Secure Cloud Storage Mount | ext4 formatting, fstab, gcsfuse, GPG file encryption |
| ✅ 10 | LDAP Authentication on Debian | LDAP install, user creation, client binding |
| ✅ 11 | Linux File Permissions & Sticky Bit | chmod, chown, umask, sticky bit examples |
| ✅ 12 | Network Traffic Capture & Analysis | tcpdump, tshark, TCP handshake |
| ✅ 13 | Forensic Log Analysis with grep & journalctl | grep filtering, log timestamps, failed auth traces |
| ✅ 14 | Custom Netcat Server via systemd | nc server, systemd automation, log output to journald |

---

## 💼 Skills Demonstrated

- 🛠️ Windows Server Hardening (GPO, domain controls)
- ⚖️ Privilege Escalation & Exploit Simulation (SUID, bashrc)
- 🔒 Mandatory Access Control (AppArmor)
- 📊 Log Monitoring (journalctl, grep, failed login parsing)
- 📁 Secure File Permissions (chmod, chown, umask)
- 💻 PowerShell for OS Visibility & Automation
- 🔀 Service Management (systemd units + timers)
- 🛡️ Network Security (nftables, SSH, tcpdump)
- ☁️ Secure Cloud Integration (gcsfuse + GPG)
- 🤖 LDAP Authentication + Login Validation

---

> 🔧 Built with curiosity, purpose, and passion to secure systems – by [Michael Akintuyosi](https://www.linkedin.com/in/michael-akintuyosi-025317183/)
