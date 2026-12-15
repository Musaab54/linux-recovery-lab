# 04 - Site returns 403 while the service is running

**Category:** Permissions
**Environment:** Ubuntu Server 26.04.1 LTS, nginx (Ubuntu package)
**Setup:** Restored the `nginx-working` snapshot, confirmed the site returned `200`, then ran a hidden fault-injection script without knowing what it changed.
**Outcome:** Restored. Root cause was the web root directory locked to `root` only (`700`), so nginx's worker user could not enter it.

## Symptom

Report: "Customers get an error on the site, but the server is up."

Before the fault:

```
$ curl -s -o /dev/null -w "%{http_code}\n" localhost
200
```

After the fault, `curl localhost` returned an error page instead of the site.

## Investigation

### 1. Access log: what did nginx answer?

```
$ cat /var/log/nginx/access.log
::1 - - [12/Dec/2026:18:49:56 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
::1 - - [15/Dec/2026:14:36:06 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
::1 - - [15/Dec/2026:14:47:14 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
::1 - - [15/Dec/2026:14:49:32 +0000] "GET / HTTP/1.1" 403 162 "-" "curl/8.18.0"
```

- nginx is running and answering, so this is not a crashed service.
- `403 Forbidden`: nginx received the request but could not or would not serve the file.
- The timeline narrows the change to a two-minute window: `200` at 14:47:14, `403` at 14:49:32.

### 2. Error log: why?

```
$ cat /var/log/nginx/error.log
2026/12/15 14:49:32 [error] 2356#2356: *4 "/var/www/html/index.html" is forbidden (13: Permission denied), client: ::1, server: _, request: "GET / HTTP/1.1", host: "localhost"
```

`13: Permission denied` is the operating system refusing access, not an nginx rule. The first read of `error.log` showed nothing new because it happened before the failing request was logged. Re-reading after the 403 showed the entry.

### 3. Which user does nginx serve files as?

```
$ ps -o user,pid,cmd -C nginx
USER         PID CMD
root        6345 nginx: master process /usr/sbin/nginx -g daemon on; master_
www-data    6350 nginx: worker process
www-data    6351 nginx: worker process
```

The master runs as `root`, but the workers that read files and answer requests run as `www-data`. Permissions have to work for `www-data`.

### 4. Permissions along the whole path

To open a file, a user needs execute (`x`) permission on **every directory** in the path, plus read on the file itself. `namei -l` shows each step:

```
$ namei -l /var/www/html/index.html
f: /var/www/html/index.html
drwxr-xr-x root root /
drwxr-xr-x root root var
drwxr-xr-x root root www
drwx------ root root html
                      index.html - Permission denied
```

Every parent directory is `755`, but `html` is `700` (`drwx------`): only `root` can enter it. `www-data` is stopped at the directory, before it ever reaches a file.

This also explains why the error mentions `index.html`, which does not exist on this server (Ubuntu's default page is `index.nginx-debian.html`). nginx could not list the directory, so it failed on the first name in its `index` directive.

## Root cause

`/var/www/html` had its mode changed to `700`, owned by `root`. The nginx workers run as `www-data`, so they lost permission to traverse the web root, and every request returned `403`.

## Fix

Restored the directory to the same mode as its parents:

```
$ chmod 755 /var/www/html/
chmod: Operation not permitted (os error 1)
$ sudo chmod 755 /var/www/html
```

(The first attempt failed because the directory is owned by `root`.) No nginx restart was needed, because permissions are checked on every request.

## Verification

**The full path is now traversable:**

```
$ namei -l /var/www/html/index.nginx-debian.html
f: /var/www/html/index.nginx-debian.html
drwxr-xr-x root root /
drwxr-xr-x root root var
drwxr-xr-x root root www
drwxr-xr-x root root html
-rw-r--r-- root root index.nginx-debian.html
```

**The file is readable as the same user nginx uses:**

```
$ sudo -u www-data head -c 100 /var/www/html/index.nginx-debian.html && echo && echo READABLE
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light da
READABLE
```

**The site returns 200 again:**

```
$ curl -s -o /dev/null -w "%{http_code}\n" localhost
200
```

**Logs confirm it, with no new errors:**

```
$ tail -3 /var/log/nginx/access.log
::1 - - [15/Dec/2026:14:47:14 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"
::1 - - [15/Dec/2026:14:49:32 +0000] "GET / HTTP/1.1" 403 162 "-" "curl/8.18.0"
::1 - - [15/Dec/2026:14:58:12 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.18.0"

$ tail -3 /var/log/nginx/error.log
2026/12/12 18:49:35 [notice] 2354#2354: using inherited sockets from "5;6;"
2026/12/15 14:49:32 [error] 2356#2356: *4 "/var/www/html/index.html" is forbidden (13: Permission denied), ...
```

The access log shows the full story: `200` → `403` → `200`. The error log has no entries after the fix.

## Lessons

- "Service is active" does not mean "service works". Check the HTTP status code, not just `systemctl`.
- `403` with `(13: Permission denied)` points at filesystem permissions, not nginx config.
- Check permissions for the user that actually does the work (`www-data` workers), not the master process (`root`).
- A file needs `x` on **every** parent directory. `namei -l` shows the whole path at once and stops at the exact point of failure.
- Test access as the service user (`sudo -u www-data ...`) to prove the fix, instead of assuming.
- Read error messages carefully: the file named in the error (`index.html`) did not exist; the real problem was one level up.
