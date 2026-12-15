# 05 - Unexplained changes: rogue sudo user and root cron job

**Category:** Forensics / incident response
**Environment:** Ubuntu Server 26.04.1 LTS, journald, cron, snapd
**Setup:** Restored the `nginx-working` snapshot, then ran a hidden change script without knowing what it did.
**Outcome:** Reconstructed the full timeline from logs and file metadata, preserved evidence, removed every change, and verified the persistence mechanism stopped.

## Alert

"Monitoring flagged changes on the server in the last 15 minutes. Find out what changed."

Nothing was broken. The job was to find **what** changed, **when**, prove each conclusion with evidence, and return the server to its original state.

## Investigation

### 1. System journal for the alert window

```
$ sudo journalctl --since "15 min ago" --no-pager
17:36:22 systemd-resolved[713]: Clock change detected. Flushing caches.
17:36:22 systemd[1]: Starting dpkg-db-backup.service ...
17:36:23 systemd[1]: Starting logrotate.service ...
...
17:36:46 chronyd[1177]: Forward time jump detected!
17:36:50 sshd-session[2739]: Accepted password for musaab from 192.168.113.1 port 25335 ssh2
17:37:34 sudo[2904]: musaab : PWD=/home/musaab ; USER=root ; COMMAND=/usr/bin/bash
17:37:34 useradd[2909]: new group: name=svc-sync, GID=1001
17:37:34 useradd[2909]: new user: name=svc-sync, UID=1001, GID=1001, home=/home/svc-sync, shell=/bin/bash, from=none
17:37:34 usermod[2914]: add 'svc-sync' to group 'sudo'
17:37:34 usermod[2914]: add 'svc-sync' to shadow group 'sudo'
17:37:34 sudo[2904]: pam_unix(sudo:session): session closed for user root
```

Findings:

- **Noise first:** the clock-change and time-jump messages, plus a burst of daily timers (`logrotate`, `dpkg-db-backup`, `fstrim`, ...), come from reverting the VM snapshot. The clock jumped forward, so overdue timers all ran at once. This is unrelated to the change.
- **The key line:** `COMMAND=/usr/bin/bash`. This was not one command run with `sudo`; it was a full **root shell**. Commands typed or scripted inside that shell are not logged one by one. Only programs that log themselves (`useradd`, `usermod`) show up.
- A new account `svc-sync` was created and immediately added to `sudo`, giving it full administrative rights.

Since the root shell hides individual commands, the journal alone can't prove this was the only change. The filesystem has to be checked.

### 2. Recently modified files

```
$ sudo find /etc /var -newermt "-15 minutes" -type f 2>/dev/null
/etc/shadow
/etc/subgid
/etc/gshadow
/etc/group
/etc/passwd
/etc/subuid
/etc/cron.d/sys-sync
/etc/systemd/system/snap.hwctl.hwctl-daemon.service
/etc/systemd/system/snap.hwctl.hwctl-daemon.hwctl-socket.socket
/etc/systemd/system/snap-hwctl-146.mount
/var/tmp/.sync
/var/lib/snapd/snaps/hwctl_146.snap
/var/cache/fwupd/...
/var/lib/systemd/timers/stamp-*.timer
/var/log/...
...
```

(Output trimmed; the full list had about 70 files.) Sorted into three groups:

| Group | Files | Assessment |
|-------|-------|------------|
| Account database | `passwd`, `shadow`, `group`, `gshadow`, `subuid`, `subgid` | Expected side effects of creating `svc-sync` |
| **Not in any log** | `/etc/cron.d/sys-sync`, `/var/tmp/.sync` (hidden file) | **Suspicious**, created inside the unlogged root shell |
| Background activity | `fwupd`, `apt`, timer stamps, logs, **`snap hwctl`** | Needed checking before ruling out |

`hwctl` stood out because it added new systemd units. It had to be verified, not assumed:

```
$ snap changes
ID   Status  Spawn                     Ready                     Summary
6    Done    3 days ago, at 20:41 UTC  3 days ago, at 18:41 UTC  Initialize device
7    Done    today at 17:39 UTC        today at 17:40 UTC        Auto-refresh snap "hwctl"
```

An automatic refresh of an already-installed snap, starting two minutes **after** the change. Ruled out, with evidence.

### 3. Examine each artifact

**The cron job:**

```
$ sudo cat /etc/cron.d/sys-sync
*/5 * * * * root /usr/bin/touch /var/tmp/.sync
```

Runs every 5 minutes **as root**. The command is harmless by itself, but it is a persistence mechanism: whoever planted it can later replace the command with anything and it will run as root automatically.

**The account:**

```
$ id svc-sync
uid=1001(svc-sync) gid=1001(svc-sync) groups=1001(svc-sync),27(sudo)

$ sudo passwd -S svc-sync
svc-sync L 2026-12-15 0 99999 7 -1
```

- Member of `sudo`, so it has full root rights.
- `L` = password locked: it cannot log in with a password **right now**. Anyone with root could unlock it or add an SSH key in seconds.

```
$ sudo ls -la /home/svc-sync
drwxr-x--- 2 svc-sync svc-sync 4096 Dec 15 17:37 .
drwxr-xr-x 4 root     root     4096 Dec 15 17:37 ..
-rw-r--r-- 1 svc-sync svc-sync  220 Feb 13  2026 .bash_logout
-rw-r--r-- 1 svc-sync svc-sync 3771 Feb 13  2026 .bashrc
-rw-r--r-- 1 svc-sync svc-sync  807 Feb 13  2026 .profile
```

No `.ssh` directory, so no authorized keys. The dotfiles are dated February because they are default copies from `/etc/skel`, not new content.

**Is the cron job actually running?**

```
$ sudo journalctl -u cron --since "30 min ago" --no-pager
17:40:01 CRON[3238]: (root) CMD (/usr/bin/touch /var/tmp/.sync)
17:45:01 CRON[3508]: (root) CMD (/usr/bin/touch /var/tmp/.sync)
17:50:01 CRON[3596]: (root) CMD (/usr/bin/touch /var/tmp/.sync)
```

Yes, every 5 minutes as root.

### 4. Precise timestamps

```
$ sudo stat -c '%y  %n' /etc/passwd /etc/cron.d/sys-sync /var/tmp/.sync /home/svc-sync
2026-12-15 17:37:34.627086649 +0000  /etc/passwd
2026-12-15 17:37:34.707705697 +0000  /etc/cron.d/sys-sync
2026-12-15 17:45:01.624833800 +0000  /var/tmp/.sync
2026-12-15 17:37:34.662085747 +0000  /home/svc-sync
```

`/var/tmp/.sync` shows 17:45:01 instead of its creation time because the cron job kept updating it. That timestamp independently confirms the cron job was live.

## Timeline (UTC)

```
17:36:22         Snapshot restore: clock jump, overdue daily timers run       (benign)
17:36:50         SSH login: musaab from 192.168.113.1
17:37:34         sudo -> /usr/bin/bash (root shell; inner commands not logged)
17:37:34.627     /etc/passwd modified: user svc-sync (UID 1001) created
17:37:34.662     /home/svc-sync created
17:37:34         svc-sync added to group sudo
17:37:34.707     /etc/cron.d/sys-sync created (root, every 5 min)
17:37:34         root shell closed
17:39 - 17:40    snap "hwctl" auto-refresh                                    (benign)
17:40:01         cron runs as root: touch /var/tmp/.sync
17:45:01         cron runs as root: touch /var/tmp/.sync
17:50:01         cron runs as root: touch /var/tmp/.sync
```

All three changes happened within about 80 ms, so they were made by a script in one go, not typed by hand.

## Findings

1. A root shell was opened from the `musaab` session at 17:37:34.
2. Inside it, a new account `svc-sync` was created and given `sudo` rights (password locked, no SSH keys).
3. A root cron job, `/etc/cron.d/sys-sync`, was planted as a persistence mechanism, writing a hidden marker file `/var/tmp/.sync` every 5 minutes.
4. The `hwctl` snap changes and the timer burst were unrelated, and evidence showed it.

## Containment and remediation

**Evidence preserved before any removal:**

```
$ sudo mkdir -p /root/evidence && sudo cp -a /etc/cron.d/sys-sync /var/tmp/.sync /root/evidence/ \
    && sudo grep svc-sync /etc/passwd /etc/group /etc/shadow | sudo tee /root/evidence/svc-sync-accounts.txt
/etc/passwd:svc-sync:x:1001:1001::/home/svc-sync:/bin/bash
/etc/group:sudo:x:27:musaab,svc-sync
/etc/group:svc-sync:x:1001:
/etc/shadow:svc-sync:!:20802:0:99999:7:::
```

`cp -a` keeps the original timestamps. The `!` in the shadow entry confirms the locked password.

**Removal:**

```
$ sudo rm /etc/cron.d/sys-sync /var/tmp/.sync
$ sudo userdel -r svc-sync
userdel: svc-sync mail spool (/var/mail/svc-sync) not found
```

The `userdel` message only means the account had no mailbox; the account and home directory were removed.

## Verification

**Account gone from every account database:**

```
$ id svc-sync
id: 'svc-sync': no such user
$ sudo grep -r svc-sync /etc/passwd /etc/shadow /etc/group /etc/gshadow /etc/subuid /etc/subgid
(no output)
$ getent group sudo
sudo:x:27:musaab
```

**No leftover home directory or cron job:**

```
$ ls /home /etc/cron.d
/etc/cron.d:
e2scrub_all

/home:
musaab
```

**Persistence actually stopped** (checked after 17:55, when the next run would have happened):

```
$ ls -la /var/tmp/.sync
ls: cannot access '/var/tmp/.sync': No such file or directory

$ sudo journalctl -u cron --since "10 min ago" --no-pager
17:50:01 CRON[3596]: (root) CMD (/usr/bin/touch /var/tmp/.sync)
```

The last run was at 17:50:01; there is no 17:55 run, and the marker file was not recreated.

**Evidence still available for later review:**

```
$ sudo ls -la /root/evidence
-rw-r--r-- 1 root root    0 Dec 15 17:50 .sync
-rw-r--r-- 1 root root  166 Dec 15 17:51 svc-sync-accounts.txt
-rw-r--r-- 1 root root   47 Dec 15 17:37 sys-sync
```

## Lessons

- `sudo bash` (or `sudo -i`, `sudo su`) is a logging blind spot: the journal records the shell, not what ran inside it. When you see it, assume more happened and check the filesystem.
- `find -newermt` finds changes logs can't see, but returns lots of noise. Sort results into expected, suspicious, and background, then **prove** each background item is benign (`snap changes`), instead of assuming.
- A locked password doesn't make a sudo account safe. Membership in `sudo` is the real risk.
- `stat` timestamps with nanoseconds show the order of events and whether changes were scripted.
- A file's modification time can reveal ongoing activity: `.sync` kept updating to the latest cron run.
- Preserve evidence (with original timestamps) **before** remediation, then verify persistence actually stopped by waiting past the next scheduled run.
- Snapshot restores and clock jumps create misleading log noise. Identify them early so they aren't mistaken for attacker activity.
