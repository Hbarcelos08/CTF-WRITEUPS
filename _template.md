# [Machine Name]

**Platform:** Hack The Box | TryHackMe
**Difficulty:** Easy | Medium | Hard | Insane
**OS:** Linux | Windows
**Tags:** `tag1` `tag2` `tag3`
**Date:** YYYY-MM-DD

---

## Summary

<!-- 2-3 sentences: what the machine is and how it was compromised -->

---

## Enumeration

### Port Scan

```bash
sudo nmap -sV -sC -oN nmap_initial.txt {target_IP}
```

<!-- Nmap results screenshot -->
<!-- Analysis: open ports, services, what stands out -->

### Service Enumeration

<!-- Deeper investigation of discovered services -->
<!-- Web? gobuster/feroxbuster. SMB? smbclient. etc. -->

---

## Foothold

<!-- How you gained initial access -->
<!-- Commands used and why you chose this approach -->

---

## Privilege Escalation

<!-- If applicable: how you went from user to root -->
<!-- Remove this section for machines that give root directly -->

---

## Flag

```
user.txt: <hash>
root.txt: <hash>
```

---

## Lessons Learned

<!-- Most important part: what you actually learned -->
<!-- A tool, a concept, a command, a protocol -->

- 
- 
- 
