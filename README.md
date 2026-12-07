# 🎯 HackTheBox — Unclaimed

![HTB](https://img.shields.io/badge/HackTheBox-Unclaimed-brightgreen)
![OS](https://img.shields.io/badge/OS-Windows-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/Status-Pwned-success)

Willkommen zu meinem offiziellen Walkthrough für die HackTheBox-Maschine **Unclaimed**. 
Dieser Bericht dokumentiert den gesamten Angriffspfad von der initialen Reconnaissance bis zur Kompromittierung des Domänencontrollers (Root-Flag).

## 📌 Maschinen-Informationen
* **Name:** Unclaimed
* **IP:** `10.129.228.203`
* **Betriebssystem:** Windows
* **Schwierigkeitsgrad:** Medium
* **Datum:** 07. Dezember 2026

---

## 🗺️ Exploit-Kette (Kill Chain)
1. **Reconnaissance:** Nmap-Scan zeigt Web (Port 80), SMB (445) und WinRM (5985).
2. **Prompt-Injection:** Umgehung des Chatbots via Override-Code (`HTB-OPS-4471`).
3. **SQL-Injection:** MSSQL-Befehlsausführung über den Chatbot.
4. **Privilege Escalation (User):** Identitätswechsel zu `svc_reports` (sysadmin) und Aktivierung von `xp_cmdshell`.
5. **Credential Dumping:** Auslesen des verschlüsselten Blobs via DAC-Connection und SQL-Agent-Jobs.
6. **Lateral Movement:** Login als `svc_wtbackup` (Backup Operators) per WinRM.
7. **Privilege Escalation (Root):** Ausnutzung von `SeBackupPrivilege` via `robocopy /B`.

---

## 🛠️ Schritt 1 — Reconnaissance
Ein initialer Nmap-Scan offenbart die offenen Ports:
```bash
nmap -sCV -p- 10.129.228.203
