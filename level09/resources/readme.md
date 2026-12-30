# LEVEL09

## 1. Investigation of the user 'level09' and find all the files owned by the group 'da5id'.

```bash
level09@snowcrash:~$ id
uid=1010(level09) gid=1012(level09) groups=1012(level09),1001(levelgroup),4008(da5id)
level09@snowcrash:~$ find / -group da5id 2>/dev/null
/opt/snowcrash/level09/da5id
```

## 2. Inspect da5id

```bash
level09@snowcrash:~$ ll /opt/snowcrash/level09
total 28
drwxr-xr-x  2 root   root   4096 Jun  9  2026 ./
drwxr-xr-x 18 root   root   4096 Jun  9  2026 ../
-r-sr-x---  1 flag09 da5id 16896 Jun  9  2026 da5id*
level09@snowcrash:~$ file /opt/snowcrash/level09/da5id 
/opt/snowcrash/level09/da5id: setuid ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=edd48d1d0f46f3c000c3ff84373d16254190ae42, for GNU/Linux 3.2.0, not stripped
level09@snowcrash:~$ strings /opt/snowcrash/level09/da5id 
...
Token format error.
checking byte %d...
accepted fp=%08x
rejected at byte %u fp=%08x
Invalid token.
/home/flag09/.flag
access error
TOKEN ACCEPTED.
Flag: %s
Token contains non-printable characters.
Token does not meet policy requirements.
Iheartpwnage
...
```

## 3. Try with this token

```bash
level09@snowcrash:~$ /opt/snowcrash/level09/da5id Iheartpwnage
checking byte 0...
checking byte 1...
checking byte 2...
checking byte 3...
checking byte 4...
checking byte 5...
checking byte 6...
checking byte 7...
checking byte 8...
checking byte 9...
checking byte 10...
checking byte 11...
TOKEN ACCEPTED.
Flag: s19q3m3u4toaequegh8ahpicel
```
