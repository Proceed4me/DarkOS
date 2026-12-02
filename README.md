<div align="center">

```
 ____    _    ____  _  __   ___  ____
|  _ \  / \  |  _ \| |/ /  / _ \/ ___|
| | |  / _ \ | |_) | ' /  | | | \___ \
| |_| / ___ \|  _ <| . \  | |_| |___) |
|____/_/   \_\_| \_\_|\_\  \___/|____/

        D A R K N E T  :  Z E R O
```

### A hacker simulation that runs entirely in your browser

[![Release](https://img.shields.io/github/v/release/YOUR_USERNAME/DarkOS?style=for-the-badge&color=35f0a0&labelColor=04090b)](https://github.com/YOUR_USERNAME/DarkOS/releases)
[![Version](https://img.shields.io/badge/version-3.0-19d3c5?style=for-the-badge&labelColor=04090b)](#whats-new-in-30)
[![License](https://img.shields.io/badge/license-MIT-35f0a0?style=for-the-badge&labelColor=04090b)](LICENSE)

![Single file](https://img.shields.io/badge/single%20file-HTML-19d3c5?style=flat-square&labelColor=04090b)
![Dependencies](https://img.shields.io/badge/dependencies-none-35f0a0?style=flat-square&labelColor=04090b)
![Offline](https://img.shields.io/badge/works-offline-19d3c5?style=flat-square&labelColor=04090b)
![Size](https://img.shields.io/badge/size-~64%20KB-35f0a0?style=flat-square&labelColor=04090b)
![JavaScript](https://img.shields.io/badge/vanilla-JavaScript-ffcc44?style=flat-square&labelColor=04090b)
![Platform](https://img.shields.io/badge/platform-desktop%20%7C%20mobile-19d3c5?style=flat-square&labelColor=04090b)
![Network](https://img.shields.io/badge/real%20network%20activity-zero-ff5577?style=flat-square&labelColor=04090b)

</div>

---

## Overview

**DARKOS 3.0 - DARKNET: ZERO** is a cybersecurity role-playing game wrapped in a fake operating system. You sit at the terminal of a retro-futuristic hacker desktop, scan a procedurally generated network of 60 hosts, break into servers, steal data for paying clients, and try not to get traced.

Everything is simulated. There is no real scanning, no real exploitation and no network traffic of any kind. The entire game is one HTML file with no external libraries, so it runs from a double-click, from a USB stick, or from GitHub Pages.

The game is built around real pentesting workflows: reconnaissance, port scanning, vulnerability assessment, SQL injection, phishing, password hash cracking, log hygiene, CTF-style cipher puzzles and responsible disclosure. Commands behave like their Unix counterparts, so what you learn at the DarkOS prompt carries over to a real shell.

> The in-game interface, help texts and messages are currently written in Russian. All command names and syntax are standard English Unix-style commands.

---

## Quick Start

1. Download `DarkOS.html` from the [latest release](https://github.com/YOUR_USERNAME/DarkOS/releases/latest).
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Wait for the boot sequence, then type `help` in the terminal.

No installation, no build step, no server.

**Optional: host it on GitHub Pages.** Place `DarkOS.html` in your repository as `index.html`, enable Pages in the repository settings, and the game is playable from a public URL.

---

## Your First Contract

The starting contract is deliberately easy. Your home node ships with an FTP exploit already installed.

```text
scan                          find neighbouring hosts
missions                      read your contracts and note the target
ping <name>                   resolve the target and add it to your map
nmap <ip>                     list open ports, service versions, defence level
execute xp-ftp <ip>           exploit the vulnerable FTP service, get a root shell
find dat                      locate the requested file
get data/<file>               download it into ~/loot
rm /var/log/auth.log          wipe your traces
disconnect                    leave the host
submit                        hand in the loot and get paid
```

Spend the money in `shop`, climb the reputation ladder, and unlock bigger targets.

---

## Features

### Hacker desktop

A windowed desktop environment with a Matrix-style code rain, CRT scanlines, a boot sequence and a live trace monitor in the status bar. Windows can be dragged, minimised and stacked on desktop, and switch to full-screen panels on phones.

| App | Purpose |
| --- | --- |
| Terminal | The main shell with history, quick-command buttons and a built-in editor |
| NetMap | Live graph of every host you have discovered, click a node to scan it |
| Contracts | Active contracts and daily jobs with one-tap submit |
| DarkMarket | Exploits, tools, licences and hardware upgrades |
| Mail | Phishing awareness trainer |
| CTF-Lab | Cipher and encoding challenges |
| Profile | Stats, reputation, rank and achievements |
| Manual | Built-in help and a pentest cheat sheet |

### A living network

- 60 procedurally generated hosts per save, each with its own services, versions, users, file system and links to neighbours.
- Eight organisation types with distinct file layouts and defences.
- Services carry versions. Version 1.x is exploitable, anything newer is patched.
- Admin credentials leak between hosts through backup notes, so reconnaissance pays off.

| Organisation | Typical defence | Unlocks at reputation |
| --- | --- | --- |
| Home | 1 | 0 |
| Corp | 2 | 0 |
| University | 2 | 0 |
| Hosting | 3 | 3 |
| Game server | 2 | 4 |
| Research lab | 4 | 7 |
| Bank | 4 | 10 |
| Government | 5 | 16 |

### Contracts

Nine contract types, plus daily jobs that pay 1.5x. Some are file heists, others are pure analysis where you submit an answer.

| Type | Task |
| --- | --- |
| File retrieval | Steal a named file from `/data` |
| Config hunt | Find a configuration file by its marker with `find` and `grep` |
| Public data | Fetch an open file using a guest connection |
| Log analysis | Identify the attacker IP inside `auth.log` |
| Network recon | Count the open ports on a host |
| Game services | Locate a game server running a vulnerable service |
| Backup check | Compare a backup against its checksum |
| Pentest audit | Report how many services on a host are vulnerable |
| Hash cracking | Extract a hash from `/etc/shadow` and crack it |

### The trace system

Every noisy action raises your trace meter: failed exploits, port scans, wrong passwords, leaving evidence in the logs. Hit 100 percent and you are caught. You lose 30 percent of your money, 2 reputation, and the connection is cut.

- Intrusion detection systems on tougher hosts double the trace you generate. Kill the `ids` process as root to slow it down.
- `disconnect` checks the target's `auth.log`. Leave your IP in it and you pay a penalty. Clean exits earn XP and an achievement.
- Bank and government hosts are watched closely. Reading vault files and tripping canary files raises the trace.
- Honeypots look like juicy targets, but answer `ping` in an unrealistic 1 ms. Log in to one and your IP goes straight to the analysts.
- RAM upgrades and VPN both reduce how fast the trace grows.

### Offence, defence and ethics

Version 3.0 widens the game beyond breaking in.

- **OSINT:** `whois` reveals host details and password-leak status without touching the target.
- **Pentesting:** `vulnscan`, `sqlmap`, `phish`, `brute`, `john` and the `xp-*` exploit family.
- **Responsible disclosure:** `disclose <ip>` reports vulnerabilities you found. You earn a bug bounty, XP and reputation, and the host gets patched.
- **Blue team:** while you work, rivals attack your home machine and ransomware can encrypt your loot. Buy `fw` and `av`, or pay to decrypt.
- **Phishing awareness:** in Mail, decide whether each message is a scam or legitimate. Spoofed domains, urgency, attachments and money requests are the tells.
- **CTF puzzles:** decode base64, hex, binary, reversed text and ROT ciphers to capture flags.

### Progression

- XP and levels, with a cash bonus on every level-up.
- Reputation ranks: Script Kiddie, Hacker, Expert, Elite, Legend.
- Reward bonus scaling with reputation, up to double payouts.
- 18 achievements.
- Hardware upgrades for CPU, RAM and storage, up to level 5 each.
- Automatic saving in the browser, with `save` and `reset yes` available.

---

## Command Reference

Run `help` for the full list and `help <command>` for usage and an example.

| Category | Commands |
| --- | --- |
| Files | `ls` `cd` `pwd` `cat` `head` `tail` `mkdir` `touch` `rm` `cp` `mv` `chmod` `file` `tree` `df` `find` `grep` `nano` |
| System | `whoami` `uname` `hostname` `date` `ps` `kill` `netstat` `history` `clear` |
| Recon | `scan` `ping` `nmap` `whois` |
| Access | `connect` `ftp` `ssh` `disconnect` `execute` `get` |
| Attack tools | `xp-ftp` `xp-ssh` `xp-http` `xp-smb` `xp-sql` `xp-game` `brute` `vulnscan` `sqlmap` `phish` `john` |
| Defence | `vpn` `fw` `av` `decrypt` `disclose` |
| Puzzles | `ctf` `flag` `decode` `mail` `spam` `keep` |
| Game | `missions` `daily` `submit` `shop` `buy` `stats` `rep` `ach` `save` `reset` |
| Scripting | `python <file>` runs a file as a list of commands, with `print <text>` for output |

For a built-in walkthrough of the professional workflow, type `help pentest`.

### Shop

| Item | Price | Notes |
| --- | --- | --- |
| `xp-ftp` | Included | Starter exploit |
| `xp-ssh` `xp-http` | $150 | Service exploits |
| `xp-smb` `xp-sql` `xp-game` | $200 | Service exploits |
| `brute` | $120 | Weak password dictionary attack |
| `vulnscan` | $250 | Shows which services are vulnerable |
| `netmap` | $300 | Network overview, reputation 2 |
| `sqlmap` | $220 | SQL injection, needs an HTTP service |
| `phish` | $260 | Steal the admin password |
| `vpn` | $350 | Halves trace, costs $4 per command, reputation 3 |
| `fw` | $300 | Firewall for your home node, reputation 2 |
| `av` | $250 | Antivirus against ransomware, reputation 2 |
| `lic-pro` | $500 | 10 percent bonus on rewards, reputation 3 |
| `lic-gov` | $1200 | Required for level 5 contracts, reputation 12 |
| `cpu` `ram` `disk` | Scales with level | Better success rate, slower trace, more loot slots |

---

## What's New in 3.0

- Full hacker desktop with windows, dock, NetMap and app launcher.
- Pentest, OSINT and blue team gameplay layer.
- New tools: `sqlmap`, `phish`, `john`, `vulnscan`, `vpn`, `fw`, `av`.
- Hash cracking against `/etc/shadow`, with weak and strong salts.
- Honeypots and canary files.
- Ransomware and rival-hacker incidents on your home machine.
- CTF-Lab and phishing-detection Mail app.
- Responsible disclosure with bug bounties.
- Nine contract types and daily jobs.
- Eight organisation types gated by reputation.
- Extra Unix commands: `tree`, `df`, `uname`, `head`, `tail`, `touch`, `file`, `history`, `hostname`, `date`.
- Mobile-friendly layout with safe-area support.

---

## Technical Notes

| | |
| --- | --- |
| Distribution | One self-contained `DarkOS.html` |
| Stack | HTML, CSS and vanilla JavaScript, canvas for the map and code rain |
| Dependencies | None |
| Network access | None, fully offline |
| Saves | Browser `localStorage`, per browser and per device |
| World generation | Randomised on every new game |
| Mobile | Windows go full-screen under 700 px width |

Clearing site data in your browser deletes your save. Use `reset yes` inside the game to start a fresh world on purpose.

<!--
Add screenshots to a docs/ folder and uncomment this block.

## Screenshots

![Desktop](docs/desktop.png)
![Terminal](docs/terminal.png)
![NetMap](docs/netmap.png)
-->

---

## Disclaimer

DarkOS is an educational game. Every host, vulnerability, exploit and credential in it is fictional and generated locally. Nothing in the game touches a real system. Never attempt to access computers or networks without explicit permission from their owner.

---

## Contributing

Bug reports, balance feedback and ideas are welcome. Open an issue, or send a pull request against the single HTML file. Translations of the in-game text are especially appreciated.

## License

Released under the [MIT License](LICENSE).

<div align="center">

```
> welcome, operator
```

</div>
