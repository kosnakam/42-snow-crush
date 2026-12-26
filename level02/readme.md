# LEVEL02

## 1. Investigation of the user 'level02' and the file 'flag02'

```bash
level02@snowcrash:~$ id
uid=1003(level02) gid=1005(level02) groups=1005(level02),1001(levelgroup)
level02@snowcrash:~$ stat -c '%U %G' /home/flag02
flag02 flag02
```

## 2. Find all the files owned by the user 'flag01'

```bash
level02@snowcrash:~$ find / -user flag02 2>/dev/null
/proc/46853
/proc/46853/task
...
/proc/46853/ksm_merging_pages
/proc/46853/ksm_stat
/sys/fs/cgroup/system.slice/kourier.service/memory.pressure
/tmp/kourier_delivery.tmp
/home/flag02
```

## 3. Check the runnnig process

```bash
level02@snowcrash:~$ systemctl cat kourier.service
# /etc/systemd/system/kourier.service
[Unit]
Description=Snow Crash level02 — Kourier delivery daemon
After=network.target

[Service]
Type=simple
User=flag02
ExecStart=/opt/snowcrash/level02/kourier
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## 4. Inspect /tmp/kourier_delivery.tmp

```bash
level02@snowcrash:~$ ls -l /tmp/kourier_delivery.tmp 
-rw-r--r-- 1 flag02 flag02 27 Dec 26 15:23 /tmp/kourier_delivery.tmp
level02@snowcrash:~$ cat /tmp/kourier_delivery.tmp 
qi0mauch9ahksha8b6dfe3p0kq
```

## 5. Another way to identify (Inspect execute file)

```bash
level02@snowcrash:~$ ls -l /opt/snowcrash/level02/kourier 
-rwxr-xr-x 1 root root 26696 Jun  9  2026 /opt/snowcrash/level02/kourier
level02@snowcrash:~$ file /opt/snowcrash/level02/kourier 
/opt/snowcrash/level02/kourier: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=cf6c2e2015f51e550f7560692721f61293995a6e, for GNU/Linux 3.2.0, not stripped
level02@snowcrash:~$ nm --defined-only /opt/snowcrash/level02/kourier 
000000000000038c r __abi_tag
...
0000000000001dd8 t verify_package
level02@snowcrash:~$ strings /opt/snowcrash/level02/kourier 
..
qi0mauch9ahksha8b6dfe3p0kq
...
```

## 6. What is these files for?

- `/tmp/*.tmp`			: Daemons often write intermediate output to these files before moving it sending it, or deleting it-especially when a process lacks write access to its own config/state directory.

- `kourier`				: It is running as deamon in the background as a session leader. Because 'ps' shows Ss. When a background deamon creates a temporary file in /tmp, it sets the permissions to 0644 instead of 0600.
