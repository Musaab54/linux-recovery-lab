# Linux Recovery Lab

Hands-on Linux troubleshooting and recovery scenarios, worked through on a real VM and written up with the actual commands and output.

Each scenario follows the same structure: **Symptom → Investigation → Root cause → Fix → Verification → Lessons**. The goal is not only to get the system running again, but to prove it is back to a correct state and to explain how each conclusion was reached.

## Lab setup

| Component | Details |
|-----------|---------|
| Hypervisor | VMware Workstation on Windows |
| Target | Ubuntu Server 26.04.1 LTS (LVM, OpenSSH, systemd) |
| Attacker / tooling box | Kali Linux |
| Network | VMware NAT (VMnet8) |
| Safety net | A VM snapshot before every scenario, so each one starts from a known-good state |

Most faults are injected by a script I run **without reading it first**, so the troubleshooting starts from the symptom with no knowledge of the cause, as it would on a real incident.

## Scenarios

| # | Scenario | Area | Key tools |
|---|----------|------|-----------|
| 01 | [Fresh server with no network](scenarios/01-no-network-after-install.md) | Networking / hypervisor | `ip a`, netplan, VMware Virtual Network Editor, Windows services |
| 02 | [Web server down after a config change](scenarios/02-nginx-down-config-syntax.md) | Service recovery | `systemctl`, `journalctl`, `nginx -t` |
| 03 | [Server can't save files: root filesystem full](scenarios/03-disk-full.md) | Storage / capacity | `df`, `du`, `/proc/*/fd`, `dpkg -S`, `xxd` |
| 04 | [Site returns 403 while the service is running](scenarios/04-nginx-403-directory-permissions.md) | Permissions | nginx logs, `ps`, `namei -l`, `sudo -u` |
| 05 | [Unexplained changes: rogue sudo user and root cron job](scenarios/05-unauthorized-user-and-cron-persistence.md) | Forensics / incident response | `journalctl`, `find -newermt`, `stat`, `snap changes`, cron logs |

## Planned

- [ ] Service blocked by a port conflict
- [ ] Broken `/etc/fstab` entry preventing boot
- [ ] Lost sudo access / recovery from GRUB
- [ ] Incident timeline reconstruction after suspicious SSH activity
