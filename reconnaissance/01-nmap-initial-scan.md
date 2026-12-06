# Initial Nmap Scan

Target: 172.28.128.3 (Metasploitable 3)
Tool: Nmap
Command: nmap -sS -sV 172.28.128.3

## Findings
* 21/tcp open - FTP (ProFTPD 1.3.5)
* 22/tcp open - SSH (OpenSSH 6.6.1p1)
* 80/tcp open - HTTP (Apache httpd 2.4.7)
* 445/tcp open - SMB (Samba smbd 3.X - 4.X)
* 631/tcp open - IPP (CUPS 1.7)
* 3306/tcp open - MySQL (unauthorized)
* 8080/tcp open - HTTP (Jetty 8.1.7)

## Analysis
The target is a Linux Ubuntu machine running multiple outdated and exposed services. The presence of ProFTPD 1.3.5, Samba 3.X, and older Apache versions indicates high vulnerability.
