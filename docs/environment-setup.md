## 1 System Validation

Following the installation of RHEL 9.9, system validation
was performed to establish the initial system inventory
and verify the operating environment before security hardening.

### System Information

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Identify the operating system and release version. |
| `uname -r` | Display the currently running Linux kernel version. |
| `hostnamectl` | Verify the system hostname and operating system information. |
| `lscpu` | Display CPU architecture and processor information. |
| `free -h` | Display available and used system memory. |
| `lsblk` | Identify storage devices and disk partitions. |
| `df -h` | Display filesystem capacity and disk utilization. |

### Administrative Privileges

| Command | Purpose |
|---|---|
| `whoami` | Identify the currently authenticated user. |
| `sudo whoami` | Verify that the user can execute commands with elevated privileges. |

## 1.1 Network Validation

Network validation was performed to verify interface
configuration, routing, internet connectivity, and DNS
resolution before registering the system with Red Hat.

| Command | Purpose |
|---|---|
| `ip -br addr` | Display network interfaces and assigned IP addresses. |
| `ip route` | Display the routing table and default gateway. |
| `ping -c 4 1.1.1.1` | Test external IP connectivity. |
| `getent hosts redhat.com` | Verify DNS resolution through the system resolver. |

## Validation Results

| Validation Check | Status |
|---|---|
| Operating system verification | Success |
| Kernel verification | Success |
| Hostname verification | Success |
| CPU and memory verification | Success |
| Storage verification | Success |
| Administrative privileges | Success |
| Network configuration | Success |
| Default gateway | Success |
| Internet connectivity | Success |
| DNS resolution | Success |

## Purpose

System and network validation establish a functional
baseline before implementing security controls. This
helps distinguish existing configuration issues from
issues introduced during STIG remediation.

## 1.2 System Updates and Package Management

### Objective

Establish an up-to-date RHEL operating system baseline
by applying available updates, reviewing security
advisories, and installing essential administration tools.

### System Updates

| Command | Purpose |
|---|---|
| `sudo dnf check-update` | Check for available package updates. |
| `sudo dnf updateinfo summary` | Display available update advisories. |
| `sudo dnf updateinfo list --security` | Identify available security updates. |
| `sudo dnf upgrade -y` | Install available system updates. |

### Package Installation

Install essential system administration and security tools if needed:

    sudo dnf install -y \
      vim \
      git \
      curl \
      wget \
      bind-utils \
      openssh-server \
      firewalld \
      audit \
      policycoreutils \
      policycoreutils-python-utils

| Package | Purpose |
|---|---|
| vim | Configuration file editing. |
| git | Version control. |
| curl | HTTP requests and connectivity testing. |
| wget | File retrieval. |
| bind-utils | DNS troubleshooting. |
| openssh-server | Secure remote administration. |
| firewalld | Firewall management. |
| audit | System security auditing. |
| policycoreutils | SELinux administration. |
| policycoreutils-python-utils | Additional SELinux management utilities. |

### System Reboot

Restart the system to load any newly installed kernel updates.

    sudo reboot

### Post-Update Validation

| Command | Purpose |
|---|---|
| `uname -r` | Verify the running kernel version. |
| `rpm -q kernel` | Identify installed kernel packages. |
| `sudo dnf history` | Review package transaction history. |
| `sudo dnf check-update` | Check for remaining package updates. |
| `systemctl --failed` | Identify failed system services. |

### Validation Checklist

- [ ] Security advisories reviewed.
- [ ] System packages updated.
- [ ] Administration tools installed.
- [ ] System rebooted successfully.
- [ ] Running kernel verified.
- [ ] Outstanding updates reviewed.
- [ ] System service health validated.

### Security Relevance

Regular patch management reduces exposure to known
vulnerabilities and maintains system reliability.
Establishing an updated operating system baseline
before performing STIG assessments supports
vulnerability management and secure configuration
management.

## 1.9 SSH Configuration and Remote Access

### Objective

Configure remote system administration through SSH
using VirtualBox NAT port forwarding.

### Commands

| Command | Purpose |
|---|---|
| `sudo systemctl enable --now sshd` | Enable and start the SSH daemon. |
| `systemctl status sshd --no-pager` | Verify SSH service status. |
| `sudo systemctl enable --now firewalld` | Enable and start the firewall. |
| `sudo firewall-cmd --permanent --add-service=ssh` | Allow SSH through the firewall. |
| `sudo firewall-cmd --reload` | Apply firewall configuration changes. |
| `sudo firewall-cmd --list-all` | Verify firewall configuration. |
| `sudo ss -tlnp` | Identify listening TCP ports and processes. |
| `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Verify the SSH host key fingerprint. |
| `ssh labadmin@127.0.0.1 -p 2222` | Establish a remote SSH connection. |
| `whoami` | Verify the authenticated user. |
| `hostname` | Verify the remote system identity. |
| `sudo whoami` | Validate administrative privileges. |

### VirtualBox Port Forwarding

| Setting | Value |
|---|---|
| Network Mode | NAT |
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 2222 |
| Guest Port | 22 |

### Validation Checklist

- [ ] SSH service enabled and running.
- [ ] Firewall configured.
- [ ] TCP port 22 listening.
- [ ] VirtualBox port forwarding configured.
- [ ] SSH host key verified.
- [ ] Remote SSH connection successful.
- [ ] Administrative privileges verified.

### Security Relevance

SSH provides encrypted remote administration.
Binding the forwarded port to the host loopback
interface limits external network exposure.

Additional SSH hardening will be performed during
the STIG remediation phase.