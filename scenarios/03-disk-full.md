# 03 - Server can't save files: root filesystem full

**Category:** Storage / capacity
**Environment:** Ubuntu Server 26.04.1 LTS, LVM root volume (9.8G), nginx running
**Setup:** Restored the `nginx-working` snapshot, then ran a hidden fault-injection script without knowing what it changed.
**Outcome:** Restored. Root cause was a single 4.5G file of zeros in `/var/log`, not owned by any package or process.

## Symptom

Report: "The server won't save any files."

The first test looked fine, which was misleading:

```
$ touch ~/after.txt
$ ls
after.txt  before.txt
```

`touch` only creates an empty file. That needs an inode, not data blocks, so it can succeed on a full disk. "I can create a file" does not prove the disk can store data.

## Investigation

### 1. Filesystem usage

```
$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv  9.8G  9.3G     0 100% /
/dev/sda2                          1.8G   98M  1.6G   6% /boot
tmpfs                              798M     0  798M   0% /tmp
...
```

The root logical volume is at 100% with 0 bytes available. `/boot` and the tmpfs mounts are fine, so the problem is limited to `/`.

### 2. Narrow down with `du`, one level at a time

```
$ sudo du -xh --max-depth=1 / 2>/dev/null | sort -h
...
2.5G    /usr
5.0G    /var
9.3G    /
```

`/usr` at 2.5G is normal (installed software). `/var` at 5.0G is not normal for a fresh server.

```
$ sudo du -xh --max-depth=1 /var 2>/dev/null | sort -h
...
147M    /var/cache
330M    /var/lib
4.6G    /var/log
```

```
$ sudo du -xh --max-depth=1 /var/log 2>/dev/null | sort -h
...
12K     /var/log/nginx
33M     /var/log/journal
4.5G    /var/log/backup-agent
```

`-x` keeps `du` on the same filesystem, so other mounts don't skew the numbers. `du` only lists directories, so the last step is `ls`:

```
$ sudo ls -lh /var/log/backup-agent/
total 4.5G
-rw-r--r-- 1 root root 4.5G Dec 15 14:17 agent-debug.log
```

### 3. Checks before deleting anything

Deleting the wrong file, or a file a process still holds open, can make things worse. Four checks:

**Is any process holding the file open?** If so, `rm` would remove the name but the space would not come back until that process closed it.

```
$ sudo find /proc/*/fd -lname '*backup-agent*' 2>/dev/null
(no output)
```

No open handles.

**Is there a service that writes there and would refill the disk?**

```
$ systemctl list-units --all | grep -i backup
  dpkg-db-backup.service   loaded inactive dead     Daily dpkg database backup service
  dpkg-db-backup.timer     loaded active   waiting  Daily dpkg database backup timer
```

Only the standard Ubuntu `dpkg-db-backup` units, which are unrelated. No `backup-agent` service exists.

**Does any installed package own this path?**

```
$ dpkg -S /var/log/backup-agent/
dpkg-query: no path found matching pattern /var/log/backup-agent/
```

No package created it.

**Is it actually a log?**

```
$ sudo head -c 256 /var/log/backup-agent/agent-debug.log | xxd | head
00000000: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000010: 0000 0000 0000 0000 0000 0000 0000 0000  ................
...
```

All zeros, so no text, timestamps or log lines. The modification time (14:17 UTC) also showed the file appeared all at once, not as a log growing over days.

## Root cause

A 4.5G file of zero bytes at `/var/log/backup-agent/agent-debug.log`, created in one go and sized to consume all remaining free space on `/`. It was not a real log, not owned by any package, and not held open by any process.

> On a production server, an unexplained file like this would be reported and preserved as potential evidence before removal. In this lab it was safe to delete directly.

## Fix

```
sudo rm /var/log/backup-agent/agent-debug.log
sudo rmdir /var/log/backup-agent
```

## Verification

**Space is back:**

```
$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv  9.8G  4.8G  4.5G  52% /
```

**Data can be written and read back** (not just an empty file created):

```
$ echo hello > ~/after.txt && cat ~/after.txt
hello
```

**The web service is unaffected:**

```
$ systemctl is-active nginx
active
$ curl -s localhost | head -4
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

**System logging works** (journald can write to disk again):

```
$ logger "disk-full-lab: write test" && sudo journalctl -n 3 --no-pager
Dec 15 14:36:24 ubuntu-lab musaab[3729]: disk-full-lab: write test
```

## Lessons

- `touch` succeeding proves nothing about free space; test by writing actual data.
- `df` finds *which* filesystem is full; `du -x --max-depth=1 | sort -h`, one level at a time, finds *what* filled it. Finish with `ls`, since `du` only shows directories.
- Before deleting: check for open file handles (`/proc/*/fd` or `lsof`), a service that would refill it, and package ownership (`dpkg -S`). Deleting a file that is still open frees nothing.
- Look inside a suspicious file before trusting its name. A "debug log" full of zeros is not a log.
- File timestamps help: a log grows over time, while this file appeared in a single moment.
