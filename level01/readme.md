# LEVEL01

## 1. Investigation of the user 'level01' and the file 'flag01'

```bash
level01@snowcrash:~$ id
uid=1002(level01) gid=1004(level01) groups=1004(level01),1001(levelgroup)
level01@snowcrash:~$ stat -c '%U %G' /home/flag01
flag01 flag01
```

## 2. Find all the files owned by the user 'flag01'

```bash
level01@snowcrash:~$ find / -user flag01 2>/dev/null
/proc/46972
/proc/46972/task
/proc/46972/task/46972
...
/proc/46972/arch_status
/proc/46972/ksm_merging_pages
/proc/46972/ksm_stat
/sys/fs/cgroup/system.slice/gargoyle.service/memory.pressure
/home/flag01
```

**Explanation:**
- `proc`			: All directries located under '/proc/' imply PID.
- `system.slice`	: This directory is where system services handled by systemd are placed.

## 3. Check the runnnig process

```bash
level01@snowcrash:~$ ps 46972
    PID TTY      STAT   TIME COMMAND
  46972 ?        S      0:00 /opt/snowcrash/level01/gargoyle kooda7puivaav1idi4f57
```

**Explanation:**
- `ps`				: Report a snapshot of the current processes.

## 4. What is this process for?

```bash
level01@snowcrash:~$ systemctl cat gargoyle.service 
# /etc/systemd/system/gargoyle.service
[Unit]
Description=Snow Crash level01 — Gargoyle data collector
After=network.target

[Service]
Type=forking
User=flag01
ExecStart=/opt/snowcrash/level01/gargoyle kooda7puivaav1idi4f57q8iq0
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

- `systemctl`		: Control the systemd system and service manager.
