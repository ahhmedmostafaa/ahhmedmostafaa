<h1 align="center">Ahmed Mostafa Hussein</h1>

<p align="center">
  <b>SOC Analyst &nbsp;|&nbsp; Detection Engineering &nbsp;|&nbsp; Network Defense</b><br>
  <sub>Splunk · Sysmon · MITRE ATT&amp;CK · SOAR Automation · Incident Response</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ahmedmostafahussein"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:a7medmostafa7777@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://ahhmedmostafaa.github.io/My_Portfolio/"><img src="https://img.shields.io/badge/Portfolio-00C853?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
</p>

---

## Professional Summary

Computer Science student and aspiring **entry-level SOC Analyst** with hands-on experience building and operating a complete security monitoring pipeline: log collection, custom detections mapped to MITRE ATT&CK, threat hunting, and automated incident response. Backed by a strong networking foundation (CCNA-level training) and practical experience configuring enterprise firewalls (Fortinet, Sophos).

I learn by building. Every detection in my lab fires because the attack was actually executed against it.

**Currently seeking:** SOC Analyst (L1) / Junior Security Analyst roles.

---

## Core Competencies

| Domain | What I do |
|---|---|
| **SIEM & Detection Engineering** | Write and validate custom SPL detections, map them to MITRE ATT&CK, and monitor log-ingestion health |
| **Threat Hunting** | Hunt for PowerShell obfuscation, LOLBins, off-hours logons, and lateral movement indicators |
| **Incident Response & SOAR** | Automate enrichment, notification, and approval-gated containment with Shuffle |
| **Network Defense** | Configure firewalls, NAT, and VPN tunnels; design VLAN, OSPF, and EtherChannel networks |
| **Security Automation & ML** | Python tooling and XGBoost-based intrusion detection |

---

## Technical Skills

<table>
<tr>
<td valign="top"><b>SIEM & Detection</b></td>
<td>
<img src="https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Sysmon-0078D4?style=for-the-badge&logo=windows&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Suricata%20IDS-000000?style=for-the-badge" height="28"/>
<img src="https://img.shields.io/badge/Zeek-0A0A0A?style=for-the-badge" height="28"/>
</td>
</tr>
<tr>
<td valign="top"><b>Offensive & Assessment</b></td>
<td>
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/OpenVAS-4CAF50?style=for-the-badge" height="28"/>
<img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" height="28"/>
</td>
</tr>
<tr>
<td valign="top"><b>Network & Firewalls</b></td>
<td>
<img src="https://img.shields.io/badge/Fortinet-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Sophos-00205B?style=for-the-badge" height="28"/>
<img src="https://img.shields.io/badge/pfSense-212121?style=for-the-badge" height="28"/>
<img src="https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" height="28"/>
</td>
</tr>
<tr>
<td valign="top"><b>Cloud & Automation</b></td>
<td>
<img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" height="28"/>
</td>
</tr>
<tr>
<td valign="top"><b>Systems & Scripting</b></td>
<td>
<img src="https://img.shields.io/badge/Windows%20Server-Active%20Directory-0078D4?style=for-the-badge&logo=windows&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" height="28"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" height="28"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" height="28"/>
</td>
</tr>
</table>

**Frameworks:** MITRE ATT&CK &nbsp;·&nbsp; **Platforms:** VMware, Azure, Docker

---

## Featured Projects

### [SOC Home Lab: SIEM, Detection Engineering & SOAR](https://github.com/ahhmedmostafaa/SOC-SIEM-SOAR-HomeLab)

An enterprise-style Security Operations Center built from scratch, covering the full detect → investigate → respond cycle across an Active Directory domain, endpoints, a firewall, and a hybrid Azure asset.

| Detections | Threat Hunts | SOAR Workflows | Dashboard | Cloud |
|:---:|:---:|:---:|:---:|:---:|
| **10** custom SPL, MITRE-mapped | **4** manual hunts | **5** (master playbook + 4 sub-workflows) | **7** panels | **Azure** via secure tunnel |

- **Telemetry:** Sysmon, Windows Advanced Audit Policy, and pfSense logs ingested into Splunk Enterprise
- **Detections:** Kerberoasting, LSASS credential dumping, brute force, log clearing, scheduled-task and registry persistence, and more, each validated against a real attack
- **Automation:** VirusTotal and AbuseIPDB enrichment, Telegram human-in-the-loop approval, and live IP blocking on pfSense

<sub><b>Stack:</b> Splunk · Sysmon · Active Directory · pfSense · Shuffle SOAR · Azure · Docker · Kali Linux</sub>

### [AI-Powered Cybersecurity Lab](https://github.com/ahhmedmostafaa/AI_Powered_Cybersecurity_Lab)

A multi-layer network defense system that combines machine learning with signature-based detection and automated containment.

| Detection Accuracy | Detection Rate | Mean Time-to-Mitigate |
|:---:|:---:|:---:|
| **98.94%** (XGBoost) | **100%** | **872 ms** |

- **Detection:** XGBoost classifier alongside Suricata IDS for real-time traffic monitoring
- **Visibility:** Zeek for network security monitoring
- **Response:** Automated pfSense blocking of detected threats

<sub><b>Stack:</b> Python · XGBoost · Suricata · Zeek · pfSense</sub>

---

## More Projects

<details>
<summary><b>Networking</b></summary>
<br>

| Project | Description |
|---|---|
| [Network-Multi-Protocol-Routing](https://github.com/ahhmedmostafaa/Network-Multi-Protocol-Routing) | OSPF, RIP & EIGRP integration with route redistribution and Frame Relay |
| [Wireless-Campus-Network](https://github.com/ahhmedmostafaa/Wireless-Campus-Network) | Multi-floor wireless network design with WPA2 and per-floor SSIDs |
| [Campus-Network-EtherChannel](https://github.com/ahhmedmostafaa/Campus-Network-EtherChannel) | Departmental VLANs with redundant EtherChannel links and port security |

</details>

<details>
<summary><b>AI, Machine Learning & NLP</b></summary>
<br>

| Project | Description |
|---|---|
| [ML-California-Housing-Comparison](https://github.com/ahhmedmostafaa/ML-California-Housing-Comparison) | 6 ML algorithms implemented from scratch and benchmarked against scikit-learn |
| [Shortest-Path-Finder](https://github.com/ahhmedmostafaa/Shortest-Path-Finder) | UCS vs A* search comparison with interactive graph visualization |
| [NLP-Text-Summarization](https://github.com/ahhmedmostafaa/NLP-Text-Summarization) | Extractive text summarization using TF-IDF on CNN/Daily Mail |
| [Speech-Processing-Emotion-Transcription](https://github.com/ahhmedmostafaa/Speech-Processing-Emotion-Transcription) | Speech-to-text (Wav2Vec2) and emotion recognition (MFCC + SVM) |

</details>

<details>
<summary><b>Embedded Systems & IoT</b></summary>
<br>

| Project | Description |
|---|---|
| [IoT-Wifi-RC-Car](https://github.com/ahhmedmostafaa/IoT-Wifi-RC-Car) | WiFi/Bluetooth controlled car with obstacle sensing |
| [Embedded-Arduino-Project](https://github.com/ahhmedmostafaa/Embedded-Arduino-Project) | Smart Door system: ultrasonic sensing, servo control, WiFi via ESP8266 |

</details>

<details>
<summary><b>Applications & Software Engineering</b></summary>
<br>

| Project | Description |
|---|---|
| [Banking-App-Flutter](https://github.com/ahhmedmostafaa/Banking-App-Flutter) | Cross-platform mobile banking UI built with Flutter |
| [Airline-Reservation-System](https://github.com/ahhmedmostafaa/Airline-Reservation-System) | Java Swing + SQL airline reservation system |
| [Bank-App-System-Design](https://github.com/ahhmedmostafaa/Bank-App-System-Design) | Full UML system analysis & design case study |
| [Image-Processing-WinForms](https://github.com/ahhmedmostafaa/Image-Processing-WinForms) | C# desktop app for pixel-level image processing |
| [Bird-Game-Unity](https://github.com/ahhmedmostafaa/Bird-Game-Unity) | Flappy Bird-style 2D game built in Unity/C# |

</details>

<details>
<summary><b>Data Structures & Algorithms</b></summary>
<br>

| Project | Description |
|---|---|
| [Datastructures-Bank-Management](https://github.com/ahhmedmostafaa/Datastructures-Bank-Management) | Bank system: UML design + two linked-list implementations (OOP vs procedural) |
| [Algorithms-Analysis-Lab](https://github.com/ahhmedmostafaa/Algorithms-Analysis-Lab) | Sort/search algorithms with Big-O complexity analysis |
| [OS-CPU-Scheduling-Simulator](https://github.com/ahhmedmostafaa/OS-CPU-Scheduling-Simulator) | Priority scheduling simulator with Gantt chart visualization |
| [Cpp-Math-Exercises](https://github.com/ahhmedmostafaa/Cpp-Math-Exercises) | Discrete math (logic, probability) and numerical interpolation methods |
| [Multimedia-Signal-Huffman-Fourier](https://github.com/ahhmedmostafaa/Multimedia-Signal-Huffman-Fourier) | Huffman compression and Fourier transform signal analysis |

</details>

---

## Get in Touch

I'm actively looking for an entry-level SOC Analyst opportunity and happy to talk about detection engineering, threat hunting, or anything security.

<p>
  <a href="https://www.linkedin.com/in/ahmedmostafahussein"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:a7medmostafa7777@gmail.com"><b>a7medmostafa7777@gmail.com</b></a> &nbsp;·&nbsp;
  <a href="https://ahhmedmostafaa.github.io/My_Portfolio/"><b>Portfolio</b></a>
</p>
