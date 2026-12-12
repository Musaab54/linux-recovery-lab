# 02 - Web server down after a config change

**Category:** Service recovery
**Environment:** Ubuntu Server 26.04.1 LTS, nginx (Ubuntu package), systemd
**Setup:** nginx installed and confirmed working, VM snapshot taken, then a hidden fault-injection script was run without knowing what it changed.
**Outcome:** Restored. Root cause was a missing semicolon in the default site config.

## Symptom

```
$ curl localhost
curl: (7) Failed to connect to localhost port 80 after 4 ms: Could not connect to server
```

Nothing listening on port 80.

## Investigation

### 1. Service state

```
$ systemctl status nginx
× nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset ...)
     Active: failed (Result: exit-code) since Sat 2026-12-12 18:56:26 UTC
    Process: 2463 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_p...
```

Two clues:

- The service is `enabled` but `failed`, so it was restarted and could not come back up.
- The failing step is `ExecStartPre=/usr/sbin/nginx -t`, the config test systemd runs **before** starting nginx. So the problem is in the configuration, not in the binary, ports or permissions.

The log lines under the status output were truncated, so the actual error was not visible yet.

### 2. Full service log

```
$ sudo journalctl -u nginx --no-pager
18:49:35 systemd[1]: Started nginx.service ...
18:56:26 systemd[1]: Stopping nginx.service ...
18:56:26 systemd[1]: Starting nginx.service ...
18:56:26 nginx[2463]: [emerg] 2463#2463: invalid parameter "listen" in /etc/nginx/sites-enabled/default:23
18:56:26 nginx[2463]: nginx: configuration file /etc/nginx/nginx.conf test failed
18:56:26 systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
18:56:26 systemd[1]: Failed to start nginx.service ...
```

The timeline matters: nginx ran fine from 18:49, then a **restart** at 18:56 failed. Something changed the config between those times, and the change only took effect on restart.

The error points to a specific file and line: `/etc/nginx/sites-enabled/default`, line 23.

### 3. Inspect the config around the reported line

```
$ sed -n '18,26p' /etc/nginx/sites-enabled/default | cat -n
     4  server {
     5          listen 80 default_server
     6          listen [::]:80 default_server;
```

(`cat -n` numbers from 1, so output line 5 is file line 22 and line 6 is file line 23.)

Line 22 is missing its terminating `;`. nginx keeps reading the directive onto the next line, so it sees `listen 80 default_server listen [::]:80 default_server;` and rejects `listen` as a parameter. The parser reports line 23, where it got confused, while the actual mistake is on line 22.

## Root cause

A missing semicolon at the end of `listen 80 default_server` on line 22 of `/etc/nginx/sites-enabled/default`. The config test in `ExecStartPre` failed, so systemd refused to start nginx.

## Fix

Added the missing `;` with `sudo nano /etc/nginx/sites-enabled/default`, then validated the config **before** restarting:

```
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

$ sudo systemctl restart nginx
```

## Verification

```
$ curl -s localhost | head -5
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

nginx is serving the default page on port 80 again. Checked the service state and the listening sockets as well, not just the HTTP response:

```
$ systemctl is-active nginx
active

$ sudo ss -tlnp | grep :80
LISTEN 0  511     0.0.0.0:80   0.0.0.0:*   users:(("nginx",pid=2644,fd=5),("nginx",pid=2643,fd=5),("nginx",pid=2642,fd=5))
LISTEN 0  511        [::]:80      [::]:*   users:(("nginx",pid=2644,fd=6),("nginx",pid=2643,fd=6),("nginx",pid=2642,fd=6))
```

- systemd reports the unit as `active`.
- nginx (master plus worker processes) is listening on port 80 on **both IPv4 and IPv6**, which confirms that both `listen` directives, including the one on the line that had been broken, are in effect.

## Lessons

- `systemctl status` shows *that* a service failed; `journalctl -u <service> --no-pager` shows *why*, without truncated lines.
- When the failing step is `ExecStartPre`, check the config before anything else.
- A parser's reported line is where it noticed the problem, not always where the problem is. Always read the line before it.
- Run `nginx -t` before every restart or reload. A broken config doesn't affect the running server until the restart, so the outage starts at the restart, not at the edit.
