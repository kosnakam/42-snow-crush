# LEVEL00

## 1. Investigation of the user 'level00' and the file 'flag00'

```bash
level00@snowcrash:~$ id
uid=1001(level00) gid=1003(level00) groups=1003(level00),1001(levelgroup)

level00@snowcrash:~$ stat -c '%U %G' /home/flag00
flag00 flag00
```

**Explanation:**
- `id`				: Print real and effective user and group IDs.
- `stat`			: Display file or file system status.
- `-c`				: Use the specified FORMAT instead of the default.
- `'%U %G'`			: %U user ID of owner, %G group name of owner.

## 2. Find all the files owned by the user and the group 'flag00'

```bash
level00@snowcrash:~$ find / -user flag00 2>/dev/null
~/flag00
/opt/snowcrash/level00/hiro

level00@snowcrash:~$ find / -group flag00 2>/dev/null
~/flag00
```

**Explanation:**
- `find`			: Search for files in a directory hierarchy.
- `-user`			: File is owned by user uname (numeric user ID allowed).
- `2>/dev/null`		: Redirects error messages to "/dev/null" to avoid clutter from permission errors.

## 3. Investigation of the suspicious file 'hiro'

```bash
level00@snowcrash:~$ ls -l /opt/snowcrash/level00/hiro
-r-sr-x--- 1 flag00 level00 27112 Jun  9  2026 /opt/snowcrash/level00/hiro

level00@snowcrash:~$ file /opt/snowcrash/level00/hiro
/opt/snowcrash/level00/hiro: setuid ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=858e654e61250bbc89279fc13e47f74251359047, for GNU/Linux 3.2.0, not stripped
```

**Explanation:**
- `-r-sr-x---`		: 's' means that this file is SUID.
- `file`			: Determine file type.
- `ELF`				: Format of Executable and Linking Format (ELF) files
- `not stripped`: 'strip' refers to the process of removing debug information and symbol tables that are required for execution.

## 4. Analyzing symbols and section structure

```bash
level00@snowcrash:~$ nm -C /opt/snowcrash/level00/hiro
000000000000038c r __abi_tag
                 U atoi@GLIBC_2.2.5
000000000000175a t audit_event

...
0000000000004640 r flag_data
...

00000000000015e6 t write_audit_record
                 U write@GLIBC_2.2.5
```

**Explanation:**
- `nm`				: List symbols from object files.
- `-C`				: Decode low-level symbol names into user-level names.
- `T/t`				: Function in the .text section.
- `R/r`				: Constants, strings, arrays, etc.
- `D/d`				: Initialised grobal variables in the .data section.
- `B/b`				: Uninitialised grobal variables in the .bss section.
- `U`				: External references.


```bash
level00@snowcrash:~$ readelf -S /opt/snowcrash/level00/hiro
There are 32 section headers, starting at offset 0x61e8:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
...
  [19] .flag_data        PROGBITS         0000000000004640  00004640
       000000000000001b  0000000000000000   A       0     0     16
...
  D (mbind), l (large), p (processor specific)
```

**Explanation:**
- `readelf`			: Displays information about one or more ELF format object files.
- `-S`				: Displays the information contained in the file's section headers, if it has any.

## 5. Extracting the token via strings and hex dump

```bash
level00@snowcrash:~$ strings /opt/snowcrash/level00/hiro
/lib64/ld-linux-x86-64.so.2

...
>@f2av5il02puano7naaf6adaf3a
...

.comment
```

**Explanation:**
- `strings`			: Print the sequences of printable characters in files.

```bash
level00@snowcrash:~$ readelf -x .flag_data /opt/snowcrash/level00/hiro

Hex dump of section '.flag_data':
  0x00004640 66326176 35696c30 32707561 6e6f376e f2av5il02puano7n
  0x00004650 61616636 61646166 336100            aaf6adaf3a.
```

**Explanation:**
- `-x`				: Displays the contents of the indicated section as a hexadecimal bytes.

## 6. What is this file for?

```bash
level00@snowcrash:~$ nm /opt/snowcrash/level00/hiro
...
0000000000001e81 t check_policy_version
0000000000001eab t check_session_timeout
0000000000001f12 t check_terminal
...
0000000000002456 t run_restricted_shell
...
```
