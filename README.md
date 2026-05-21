# Introduction-To-Splunk-Lab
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


<p align="center">
Ingesting another logs but with actual IP's that are traceble (not a private local network address) <br/>
<img src="https://i.imgur.com/0fpwShm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<img src="https://i.imgur.com/CdHeaqi.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
Detecting failed login attempts again but with "iplocation" and "geostats" command to have a clear visualization and put it on REPORT<br/>
<img src="https://i.imgur.com/7K5LZCR.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
I built a real-time threat intelligence dashboard that visualizes the geographic origin of cyber attacks over time<br/>
<img src="https://i.imgur.com/XCCWBCI.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
This dashboard shows the geographic breakdown of failed login attempts. The larger the slice of the pie, the more attack traffic we're seeing from that country.<br/>
<img src="https://i.imgur.com/Xry0J4C.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
I built a Splunk security dashboard that visualizes failed login attempts by geographic origin. The dashboard features a pie chart of top attacking countries and a time-series line chart tracking attack volume per country over a 24-hour period. This enables rapid identification of threat sources and anomalous activity patterns<br/>
<img src="https://i.imgur.com/FTTc1Sc.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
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
