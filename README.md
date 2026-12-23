# HTB Writeups

Walkthroughs of retired [Hack The Box](https://www.hackthebox.com/) machines I've rooted — focused on the *reasoning* behind each step: enumeration, foothold, and privilege escalation, not just the commands.

Each box has its own folder with a full writeup and screenshots. Only **retired** machines are published here, per HTB's policy.

> Part of my cybersecurity portfolio. I'm working toward red teaming and security research — see my other repos for offensive tooling and vulnerability research projects.

## Machines

| Machine | OS | Foothold | Privilege Escalation |
|---|---|---|---|
| [Authority](HTB%20Authority) | Windows / AD | SMB null session, PWM LDAP passback | ADCS ESC1 + PassTheCert |
| [Fluffy](HTB%20Fluffy) | Windows / AD | CVE-2025-24071 (NTLM leak), hash cracking | Shadow credentials, ADCS ESC16 |
| [Codify](HTB%20Codify) | Linux | vm2 sandbox escape (RCE) | Weak sudo backup script (password glob) |
| [Code](HTB%20code) | Linux | Python jail / sandbox escape | `backy.sh` path-traversal sanitization bypass |
| [Usage](HTB%20Usage) | Linux | Blind SQLi, laravel-admin file upload | 7za wildcard (`@file`) arbitrary read |
| [cozyhosting](HTB%20cozyhosting) | Linux | Spring Boot actuator → command injection | `sudo ssh` ProxyCommand (GTFOBins) |
| [Jarvis](HTB%20Jarvis) | Linux | SQLi → `sqlmap --os-shell` | sudo script command injection, `systemctl` SUID |
| [Tabby](HTB%20Tabby) | Linux | LFI → Tomcat manager WAR deploy | `lxd` group container mount |
| [Keeper](HTB%20Keeper) | Linux | Default RT creds | KeePass dump (CVE-2023-32784), PuTTY key |
| [Knife](HTB%20Knife) | Linux | PHP 8.1.0-dev backdoor RCE | `sudo knife exec` (GTFOBins) |
| [Sunday](HTB%20Sunday) | Solaris | `finger` user enum, weak creds | `/etc/shadow` backup, `sudo wget --use-askpass` |
| [Poison](HTB%20Poison) | FreeBSD | LFI, layered base64 decode | VNC password reuse via SSH tunnel |
| [Devvortex](HTB%20Devvortex) | Linux | Joomla Info disclosure > RCE | apport-cli sudo abuse |
| [Mentor](HTB%20Mentor) | Linux | SNMP exposed credentials > /backup RCE | docker escape > sudo sh binary abuse |
| [Irked](HTB%20Irked) | Linux | IRC 2010 backdoor | setuid binary abuse |
| [Analytics](HTB%20Analytics) | Linux | Metabase pre-auth RCE (CVE-2023-38646) | GameOver(lay) kernel exploit (CVE-2023-2640) |
| [Broker](HTB%20Broker) | Linux | ActiveMQ unauth RCE (CVE-2023-46604) | `sudo nginx` malicious module (GTFOBins) |
| [UpDown](HTB%20UpDown) | Linux | `phar://` LFI + upload filter bypass | `sudo easy_install` (GTFOBins) |
| [Swagshop](HTB%20Swagshop) | Linux | Magento SQLi → admin (CVE-2015-1397) → RCE | `sudo vi` (GTFOBins) |
| [Networked](HTB%20Networked) | Linux | Upload filter bypass → PHP RCE | Cron command injection via crafted filename |
| [Nineveh](HTB%20%20Nineveh) | Linux | phpLiteAdmin RCE + LFI, port-knock to SSH | chkrootkit cron privesc (CVE-2014-0476) |
| [Bashed](HTB%20Bashed) | Linux | phpbash web shell in exposed `/dev` | sudo to scriptmanager → root-run cron script |
| [Popcorn](HTB%20Popcorn) | Linux | Torrent-host file upload → PHP shell | MOTD PAM privesc (CVE-2010-0832) |

## Skills demonstrated

- **Active Directory:** ADCS abuse (ESC1/ESC16), shadow credentials, PassTheCert, Kerberoasting, BloodHound
- **Web exploitation:** SQL injection, LFI, file upload, SSTI/sandbox escapes, command injection
- **Linux privesc:** sudo misconfigurations, GTFOBins, SUID binaries, wildcard injection, group abuse (`lxd`)
- **Tooling:** nxc/CrackMapExec, Impacket, Certipy, BloodHound, sqlmap, hashcat/John, Burp Suite

---

*Writeups are my own work. Techniques reference public resources (HackTricks, GTFOBins, 0xdf) where noted in each writeup.*
