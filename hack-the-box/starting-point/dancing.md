# Dancing

**Platform:** Hack The Box (Starting Point)
**Difficulty:** Very Easy
**OS:** Windows
**Tags:** `SMB` `anonymous-access` `enumeration`
**Date:** 2026-12-01

---

## Summary

Dancing is a Starting Point machine that introduces SMB (Server Message Block) enumeration and exploitation of misconfigured share permissions. The target is a Windows host with an SMB share (`WorkShares`) accessible without credentials, allowing unauthenticated file retrieval.

---

## Enumeration

### Port Scan

```bash
nmap -sV -sC -p- 10.129.145.16
```

![nmap scan results](images/dancing/01-nmap-scan.png)

**Results:**
- **Port 135/tcp** open, MSRPC (Microsoft Windows RPC)
- **Port 139/tcp** open, NetBIOS-SSN
- **Port 445/tcp** open, microsoft-ds (SMB)
- **Port 5985/tcp** open, HTTP (WinRM)
- **Port 47001/tcp** open, HTTP

Port 445 running `microsoft-ds` is the primary target, the standard SMB port on Windows.

### Service Enumeration

Listed available SMB shares using `smbclient`:

```bash
smbclient -L 10.129.145.16
```

The `-L` flag lists all available shares on the target.

![smbclient listing shares and connecting to WorkShares](images/dancing/02-smbclient-list-connect.png)

**Shares found (4 total):**

| Sharename | Type | Comment |
|-----------|------|---------|
| ADMIN$ | Disk | Remote Admin |
| C$ | Disk | Default share |
| IPC$ | IPC | Remote IPC |
| WorkShares | Disk | *(no comment)* |

The shares ending with `$` are **default Windows administrative shares** that require admin-level credentials. `WorkShares` is a custom share and the most likely target for anonymous access.

---

## Foothold

Connected to the `WorkShares` share using a blank password:

```bash
smbclient //10.129.145.16/WorkShares -N
```

The `-N` flag suppresses the password prompt (null authentication).

Navigated through the share directories:

```bash
smb: \> ls
smb: \> cd James.P
smb: \James.P\> ls
smb: \James.P\> get flag.txt
```

![SMB navigation exploring directories and downloading flag](images/dancing/03-smb-navigate-flag.png)

The share contained two user directories: `Amy.J` and `James.P`. The flag was located inside `James.P/flag.txt`.

Downloaded the flag:

```bash
cat flag.txt
```

![cat flag.txt flag revealed](images/dancing/04-cat-flag.png)

---

## Flag

```
root: 5f61c10dffbc77a704d76016a22f1664
```

![Root flag owned](images/dancing/05-flag-submit.png)

---

## Lessons Learned

- **SMB (port 445)** is one of the most common attack surfaces on Windows. Always enumerate shares when you see it open
- **smbclient** key commands: `-L` to list shares, `-N` for null authentication, `ls`/`cd`/`get` inside the SMB shell work like FTP
- **Administrative shares** (`ADMIN$`, `C$`, `IPC$`) are Windows defaults that require privileged credentials. Custom shares like `WorkShares` are more likely to have weak permissions
- **Null sessions** (blank password authentication) are a classic Windows misconfiguration. Always try connecting without credentials before brute-forcing
- **Enumerate everything.** The flag wasn't in the first directory (`Amy.J`), it was in `James.P`. Always check all accessible directories
