<p align="center">
  <img src="assets/header.svg" width="100%" alt="aswan@soc: whoami. Aspiring SOC analyst in Fremont, CA. I attack my own lab, then build the detection that catches it." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aswan-syed-3154703b4"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=for-the-badge" alt="CompTIA Security+" />
  <img src="https://img.shields.io/badge/open%20to-SOC%20%2F%20Security%20Analyst-3fb950?style=for-the-badge" alt="Open to SOC and Security Analyst roles" />
</p>

I learn security by breaking things I own. Most of what's here starts the same way: I run the attack
from Kali against my own lab, watch what it leaves behind in the logs, then write the detection that
would have caught it. If I can't explain both sides, I don't consider it done.

Right now I'm looking for my first SOC Analyst or Security Analyst role, where I can spend my days
doing exactly that on a real network.

## The lab, in one picture

<p align="center">
  <img src="assets/killchain.svg" width="100%" alt="Attack chain from brute force through password spraying, BloodHound enumeration, Kerberoasting, AS-REP roasting, Pass-the-Hash and DCSync to a backdoored Domain Admin, each paired with the Windows event ID that detects it." />
</p>

That chain is the backbone of my flagship project. I ran it against my own domain controller, caught
every step in Splunk, and then handed the alerts to a local LLM to see whether AI can actually do Tier-1
triage. Short answer: it's fast, it's useful, and it's confidently wrong often enough that it should
never close a case alone.

## Projects

<p align="center">
  <a href="https://github.com/Aswansyed97/ai-augmented-soc"><img src="assets/cards/ai-augmented-soc.svg" width="100%" alt="AI-Augmented SOC" /></a>
</p>

<p align="center">
  <a href="https://github.com/Aswansyed97/active-directory-attacks"><img src="assets/cards/active-directory-attacks.svg" width="49%" alt="Active Directory Attacks" /></a>
  <a href="https://github.com/Aswansyed97/cve-scanner"><img src="assets/cards/cve-scanner.svg" width="49%" alt="CVE Scanner" /></a>
</p>
<p align="center">
  <a href="https://github.com/Aswansyed97/local-phish-guard"><img src="assets/cards/local-phish-guard.svg" width="49%" alt="PhishLens" /></a>
  <a href="https://github.com/Aswansyed97/nmap-recon-lab"><img src="assets/cards/nmap-recon-lab.svg" width="49%" alt="Nmap Recon Lab" /></a>
</p>

## How I work

| Step | What it looks like |
|---|---|
| **Attack it** | Recon first, then the technique, run from Kali against VMs I built. No copy-paste: I want to know why it works. |
| **Catch it** | Find the event it leaves behind (4625, 4769, 4662...), write the SPL, tune out the noise, map it to ATT&CK. |
| **Question it** | Assume the tool, the alert, or the AI is wrong until the evidence says otherwise. Document the misses, not just the wins. |
| **Explain it** | Write it up so someone else could rerun it, with screenshots from the real run. |

## Toolbox

**Detect and investigate**<br/>
<img src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white" alt="Splunk" />
<img src="https://img.shields.io/badge/SPL-000000?style=flat-square" alt="SPL" />
<img src="https://img.shields.io/badge/Sysmon-0078D4?style=flat-square" alt="Sysmon" />
<img src="https://img.shields.io/badge/Windows%20Event%20Logs-0078D4?style=flat-square" alt="Windows Event Logs" />
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
<img src="https://img.shields.io/badge/MITRE%20ATT%26CK-C8202F?style=flat-square" alt="MITRE ATT&CK" />

**Attack and recon**<br/>
<img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux" />
<img src="https://img.shields.io/badge/Nmap-4682B4?style=flat-square" alt="Nmap" />
<img src="https://img.shields.io/badge/NetExec-222222?style=flat-square" alt="NetExec" />
<img src="https://img.shields.io/badge/Impacket-222222?style=flat-square" alt="Impacket" />
<img src="https://img.shields.io/badge/Responder-222222?style=flat-square" alt="Responder" />
<img src="https://img.shields.io/badge/BloodHound-B22222?style=flat-square" alt="BloodHound" />
<img src="https://img.shields.io/badge/Hashcat-222222?style=flat-square" alt="Hashcat" />

**Build and automate**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square" alt="Active Directory" />

## Night shift

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/20090528_Beijing_Nine_Dragon_Wall_7984.jpg/1920px-20090528_Beijing_Nine_Dragon_Wall_7984.jpg" width="100%" alt="Golden imperial dragon from the Nine-Dragon Wall in the Forbidden City, Beijing" />
</p>

<sub>Nine-Dragon Wall, Forbidden City, Beijing. Photo by Jakub Hałun, <a href="https://commons.wikimedia.org/wiki/File:20090528_Beijing_Nine_Dragon_Wall_7984.jpg">Wikimedia Commons</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0">CC BY-SA 4.0</a>.</sub>
