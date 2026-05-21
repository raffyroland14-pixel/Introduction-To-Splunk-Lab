# Introduction-To-Splunk-Lab
<img width="1216" height="713" alt="image" src="https://github.com/user-attachments/assets/a7fde183-d8a9-47b1-acc4-c0a6d7333e26" /><h1>Introduction to Splunk – Searching, SPL, Threat Detection & Dashboarding</h1>

<h2>Description</h2>
Searching & SPL (Search Processing Language) – from basic keyword searches to transforming commands (stats, sort, where, iplocation, and geostats).

Detecting Brute Force Attacks – using failed login correlation, threshold analysis, and anomaly detection on authentication logs (e.g., Windows Event ID 4625, Linux sshd failures).

Identifying Other Threats – patterns for privilege escalation, suspicious process execution, and beaconing activity.

Creating Operational Dashboards – interactive panels, time‑based visualizations, and drilldowns for real‑time threat hunting.
<br />


<h2>Languages and Utilities Used</h2>

- <b>Search Processing Language (SPL)</b> 
- <b>The Engine Room: Core Architectural Components</b>

<h2>Environments Used </h2>

- <b>Kali Linux</b> 

<h2>Program walk-through:</h2>

<p align="center">
Utilization of Claude ai to make a json file about bruteforce attack. The logs will serve as my practice lab. I will use basic SPL commands, find suspicious logs, create a dashboard, and a lot more <br/>
<img src="https://i.imgur.com/QFpjmBb.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
Detecting password spraying attack using "stats" command <br/>
<img src="https://i.imgur.com/CHOYXp5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
Detecting bruteforce attack using "stats" + "sort" command <br/>
<img src="https://i.imgur.com/HSIQTCe.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
Tracing the previous IP that tried to bruteforce the administrator account <br/>
<img src="https://i.imgur.com/KtSkpw6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />


<p align="center">
IP's that tried to login different accounts but failed <br/>
<img src="https://i.imgur.com/4BwvEtW.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />



<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
