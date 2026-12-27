# Defensive Security & DFIR Portfolio

![Status](https://img.shields.io/badge/Status-Active_Project-success)
![Focus](https://img.shields.io/badge/Focus-Blue_Team_%7C_DFIR_%7C_Threat_Intel-blue)

Bienvenido a mi repositorio técnico de investigaciones forenses y respuesta a incidentes. 

Este repositorio funciona como un **laboratorio vivo y en constante evolución**. Aquí documento mis prácticas, resoluciones y metodologías aplicadas a escenarios de ciberataques realistas, con el objetivo de desarrollar una sólida memoria muscular en operaciones de Blue Team.

## Sobre este proyecto y los Writeups
A diferencia de un repositorio estático, este es un proyecto en desarrollo. Las documentaciones proporcionan soluciones técnicas paso a paso. A medida que avanzo en mi formación analítica, la estructura de los reportes irá evolucionando desde guías técnicas básicas hacia resúmenes ejecutivos formales.

La dificultad de cada investigación refleja la calificación oficial de la plataforma de origen:
* 🔵 **Very Easy**
* 🟢 **Easy**
* 🟡 **Medium**
* 🔴 **Hard**
* 🟣 **Insane**

## Tabla de Investigaciones

Los casos están divididos por disciplinas forenses, siguiendo los estándares de la industria.

### Network Forensics
Investigación de tráfico de red, análisis de PCAPs y detección de exfiltración de datos.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **PacketMaze** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/PacketMaze/PacketMaze_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/packetmaze/) | 🟡 Medium | `Wireshark` |
| **Tomcat Takeover** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Tomcat%20Takeover/Tomcat%20Takeover_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/tomcat-takeover/) | 🟢 Easy | `Wireshark` `NetworkMiner` |
| **Lockdown** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Lockdown/Lockdown_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/lockdown/) | 🟢 Easy | `Wireshark` `Volatility 3` `flare-floss` `Detect It Easy (DIE)` `VirusTotal` `Tria.ge` |
| **BlueSky Ransomware** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/BlueSky%20Ransomware/BlueSky%20Ransomware_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/bluesky-ransomware/) | 🟡 Medium | `Wireshark` `NetworkMiner` `Event Log Explorer` `Any.run` `VirusTotal` |
| **OpenWire** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/OpenWire/OpenWire_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/openwire/) | 🟡 Medium | `Wireshark` `NetworkMiner` |
| **HawkEye** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/HawkEye/HawkEye_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/hawkeye/) | 🟡 Medium | `Wireshark` `NetworkMiner` `MaxMind Geo IP` `QuickHash` `CyberChef` |
| **NukeTheBrowser** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Hard/NukeTheBrowser/NukeTheBrowser_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/nukethebrowser/) | 🔴 Hard | `Wireshark` `NetworkMiner` `SpiderMonkey` `QuickHash` `CyberChef` `Scdbg` `Detect It Easy (DIE)` |
| **EscapeRoom** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/EscapeRoom/EscapeRoom_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/escaperoom/) | 🟡 Medium | `Wireshark` `NetworkMiner` `Zui` `QuickHash` `CyberChef` `Hashcat` `VirusTotal` `IDA` `Radare2` |
| **XLMRat** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/XLMRat/XLMRat_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/xlmrat/) | 🟢 Easy | `Wireshark` `Whois` `CyberChef` `VirusTotal` |
| **DanaBot** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/DanaBot/DanaBot_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/danabot/) | 🟢 Easy | `Wireshark` `VirusTotal` `QuickHash` `Any.run` |
| **Web Investigation** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Web%20Investigation/Web%20Investigation_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/web-investigation/) | 🟢 Easy | `Wireshark` `Whois` `CyberChef` |
| **PsExec Hunt** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/PsExec%20Hunt/PsExec%20Hunt_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/psexec-hunt/) | 🟢 Easy | `Wireshark` |
| **Acoustic** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Acoustic/Acoustic_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/acoustic/) | 🟡 Medium | `Wireshark` `NetworkMiner` |
| **WireDive** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/WireDive/WireDive_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/wiredive/) | 🟡 Medium | `Wireshark` |
| **HoneyBOT** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/HoneyBOT/HoneyBOT_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/honeybot/) | 🟡 Medium | `Wireshark` `Whois` `VirusTotal` `scdbg` |
| **Noxious** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/HackTheBox/Very%20Easy/Noxious/Noxious_CyberDefenders.pdf) | [HackTheBox](https://app.hackthebox.com/sherlocks/Noxious) | 🔵 Very Easy | `Wireshark` `Hashcat` |
| **CallMeOnTheChain - EtherRAT** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/CallMeOnTheChain%20-%20EtherRAT%20Lab/CallMeOnTheChain%20-%20EtherRAT%20Lab_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/callmeonthechain-etherrat/) | 🟡 Medium | `Wireshark` `CyberChef` `Etherscan` `Dedaub` |
| **ProxyShell** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Hard/ProxyShell%20Lab/ProxyShell%20Lab_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/proxyshell/) | 🔴 Hard | `Wireshark` `Zui` `CyberChef` `John the Ripper` |
| **SolarDisruption** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Hard/SolarDisruption/SolarDisruption_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/solardisruption/) | 🔴 Hard | `Wireshark` |

### Cyber Threat Intelligence
Extracción de Indicadores de Compromiso (IoCs) y análisis de comportamiento de artefactos maliciosos.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **IcedID** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/IcedID/IcedID_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/icedid/) | 🟢 Easy | `VirusTotal` `Malpedia` `Tria.ge` |
| **3CX Supply Chain** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/3CX%20Supply%20Chain/3CX%20Supply%20Chain_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/3cx-supply-chain/) | 🟢 Easy | `VirusTotal` |
| **Intel101** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Intel101/Intel101_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/intel101/) | 🟡 Medium | `Whois` `Wayback Machine` `QuickHash` `Google Lens` |
| **Oski** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Oski/Oski_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/oski/) | 🟢 Easy | `VirusTotal` `Any.run` |
| **BRabbit** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/BRabbit/BRabbit_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/brabbit/) | 🟡 Medium | `VirusTotal` `Any.run` `Email Header Analyzer` `Tria.ge` `IDA` `Malpedia` |
| **PhishStrike** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/PhishStrike/PhishStrike_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/phishstrike/) | 🟡 Medium | `VirusTotal` `Any.run` `Email Header Analyzer` `Tria.ge` `URLHaus` `MalwareBazaar` `CyberChef` `VMRay` |
| **ATT&CK** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/ATT%26CK/ATT%26CK_(BTLO).pdf) | [BTLO](https://blueteamlabs.online/home/challenge/attck-0e4914db5d) | 🟢 Easy | `MITRE ATT&CK` `Wayback Machine` |
| **Tusk Infostealer** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Tusk%20Infostealer/Tusk%20Infostealer_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/tusk-infostealer/) | 🟢 Easy | `VirusTotal` `Kaspersky Threat Intelligence Portal` |
| **Red Stealer** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Red%20Stealer/Red%20Stealer_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/red-stealer/) | 🟢 Easy | `VirusTotal` `Any.run` `MalwareBazaar` `ThreatFox` `Tria.ge` |
| **Yellow RAT** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Yellow%20RAT/Yellow%20RAT%20(CyberDefenders).pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/yellow-rat/) | 🟢 Easy | `Malpedia` `Red Canary` `MalwareBazaar` `VirusTotal` |
| **GrabThePhisher** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/GrabThePhisher/GrabThePhisher_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/grabthephisher/) | 🟢 Easy | `Visual Studio Code` |
| **Lespion** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Lespion/Lespion_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/lespion/) | 🟢 Easy | `Google Lens` |
| **Meta** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/Meta/Meta_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/meta-b976cec9e2) | 🟢 Easy | `Exiftool` `Google Lens` |

### Endpoint Forensics
Análisis de imágenes de disco, revisión de registros del sistema (logs) y reconstrucción de la actividad del usuario.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **Insider** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/Insider/Insider_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/insider/) | 🟢 Easy | `FTK Imager` |
| **The Crime** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/The%20Crime/The%20Crime_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/the-crime/) | 🟢 Easy | `ALEAPP` `DB Browser for SQLite` |
| **Silent Breach** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Silent%20Breach/Silent%20Breach_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/silent-breach/) | 🟡 Medium | `FTK Imager` `DB Browser for SQLite` `VirusTotal` `CyberChef` `Strings` |
| **LGDroid** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/LGDroid/LGDroid_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/lgdroid/) | 🟡 Medium | `DB Browser for SQLite` `ssim-calculator` `Epoch Converter` `Strings` |
| **BlackEnergy** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/BlackEnergy/BlackEnergy_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/blackenergy/) | 🟡 Medium | `Volatility 2` |
| **Bruteforce** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Medium/Bruteforce/Bruteforce_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/bruteforce-16629bf9a2) | 🟡 Medium | `Excel` `Event Viewer` `Whois` |
| **Secure Shell** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Hard/Secure%20Shell/Secure%20Shell_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/secure-shell-1aecac55c3) | 🔴 Hard | `Linux CLI` |
| **Paranoid** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Medium/Paranoid/Paranoid_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/paranoid-e5e164befb) | 🟡 Medium | `Linux CLI` `Cyberchef` |

### Malware Analysis
Análisis de software malicioso para identificar su funcionamiento, comportamiento y propósito, incluyendo técnicas de evasión, persistencia y posibles impactos en el sistema.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **FakeGPT** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/FakeGPT/FakeGPT_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/fakegpt/) | 🟢 Easy | `CRX Viewer` `CyberChef` |
| **GetPDF** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/GetPDF/GetPDF_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/getpdf/) | 🟡 Medium | `Wireshark` `de4js` `QuickHash` `peepdf` `CyberChef` `scdbg` `VirusTotal` |
| **Obfuscated** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Obfuscated/Obfuscated_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/obfuscated/) | 🟡 Medium | `QuickHash` `Oledump` `Oletools` `Any.run` `de4js` `CyberChef` |
| **Emprisa Maldoc** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Emprisa%20Maldoc/Emprisa%20Maldoc_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/emprisa-maldoc/) | 🟡 Medium | `VirusTotal` `rtfdump` `Any.run` `CyberChef` `scdbg` |
| **RotaJakiro** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Hard/RotaJakiro/RotaJakiro_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/rotajakiro/) | 🔴 Hard | `QuickHash` `readelf` `Ghidra` `strace` `Wireshark` |
| **RE101** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/RE101/RE101_CyberDefenders.pdf) | [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/re101/) | 🟡 Medium | `IDA` `CyberChef` `zipdetails` `strings` `Hexed.it` |
| **Follina** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/Follina/Follina_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/follina-f1a3452f34) | 🟢 Easy | `VirusTotal` `Any.run` `Malpedia` |
| **XWorm** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/XWorm/XWorm_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/xworm/) | 🟡 Medium | `VirusTotal` `DIE` `dnSpy` `Cyberchef` |
| **XLM Macros** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/XLM%20Macros/XLM%20Macros_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/xlm-macros/) | 🟡 Medium | `oletools` `ms-offcrypto-tool` `MalwareBazaar` `Oledump`  `XLMMacroDeobfuscator`  `VirusTotal` |
| **MalDoc101** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/MalDoc101/MalDoc101_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/maldoc101/) | 🟡 Medium | `olevba` `Oledump` `VirusTotal` `Cyberchef` |
| **Ransomed** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Hard/Ransomed/Ransomed_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/ransomed/) | 🔴 Hard | `Detect It Easy (DIE)` `PEStudio` `x32dbg` `scdbg` `MITRE ATT&CK` |
| **Malicious PowerShell Analysis** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Medium/Malicious%20PowerShell%20Analysis/Malicious%20PowerShell%20Analysis_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/malicious-powershell-analysis-bf6b52faef) | 🟡 Medium | `Cyberchef` `MalwareBazaar` `VirusTotal` |
| **Mellisa** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/Melissa/Melissa_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/melissa-2e0e37b4d1) | 🟢 Easy | `Oletools` `Exiftool` `Oledump` |

### Email Forensics
Análisis de correos electrónicos sospechosos, inspección de encabezados, extracción de artefactos e identificación de técnicas de phishing.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **Phishing Analysis** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/Phishing%20Analysis/Phishing_Analysis_(BTLO).pdf) | [BTLO](https://blueteamlabs.online/home/challenge/phishing-analysis-f92ef500ce) | 🟢 Easy | `Thunderbird` `Whois` `urlscan.io` |
| **Phishing Analysis 2** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Easy/Phishing%20Analysis%202/Phishing_Analysis_2_(BTLO).pdf) | [BTLO](https://blueteamlabs.online/home/challenge/phishing-analysis-2-a1091574b8) | 🟢 Easy | `Thunderbird` `Cyberchef` `microlink.io` |
| **The Greenholt Phish** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/TryHackMe/Easy/The%20Greenholt%20Phish/The%20Greenholt%20Phish_TryHackMe.pdf) | [TryHackMe](https://tryhackme.com/room/phishingemails5fgjlzxc) | 🟢 Easy | `Thunderbird` `Whois` `mxtoolbox` `VirusTotal` |
| **Snapped Phish-ing Line** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/TryHackMe/Easy/Snapped%20Phish-ing%20Line/Snapped%20Phish-ing%20Line_TryHackMe.pdf) | [TryHackMe](https://tryhackme.com/room/snappedphishingline) | 🟢 Easy | `Thunderbird` `Cyberchef` |

### SIEM
Análisis proactivo y reactivo de eventos de seguridad. Correlación avanzada de logs, creación de consultas estructuradas y detección de patrones de amenazas utilizando plataformas de gestión de eventos.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **Investigating with Splunk** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/TryHackMe/Medium/Investigating%20with%20Splunk/Investigating%20with%20Splunk_TryHackMe.pdf) | [TryHackMe](https://tryhackme.com/room/investigatingwithsplunk) | 🟡 Medium | `Splunk` `Cyberchef` |
| **GhostConnect - TA583** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Easy/GhostConnect%20-%20TA583/GhostConnect%20-%20TA583_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/ghostconnect-ta583/) | 🟢 Easy | `Splunk` `VirusTotal` |
| **Qradar101** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/CyberDefenders/Medium/Qradar101/Qradar101_CyberDefenders.pdf) | [Cyberdefenders](https://cyberdefenders.org/blueteam-ctf-challenges/qradar101/) | 🟡 Medium | `QRadar` |

### End-to-End
Casos multidisciplinarios que combinan distintas técnicas y herramientas para reconstruir una investigación de principio a fin.

| Escenario | Documento | Plataforma | Dificultad | Herramientas |
| :--- | :---: | :---: | :---: | :--- |
| **Holmes 2025 2: The Watchman's Residue** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/HackTheBox/Medium/Holmes%202025%202%20The%20Watchman's%20Residue/Holmes%202025%202%20The%20Watchman's%20Residue_CyberDefenders.pdf) | [HackTheBox](https://app.hackthebox.com/sherlocks/Holmes%25202025%25202%253A%2520The%2520Watchman's%2520Residue) | 🟡 Medium | `Wireshark` `Registry Explorer` `MFTECmd` `keepass2john` `John the Ripper` `KeePassXC` |
| **Veriarty** | [PDF](https://github.com/dav-sec/Defensive-Security-Portfolio/blob/main/Writeups/BTLO/Medium/Veriarty/Veriarty_BTLO.pdf) | [BTLO](https://blueteamlabs.online/home/challenge/veriarty-81c20f947f) | 🟡 Medium | `Hashcat` `Veracrypt` `GnuPG` `Thunderbird` `dCode` `CyberChef` |

*(Categorías en construcción próximamente...)*


## Herramientas Utilizadas

Algunas de las herramientas utilizadas en estas resoluciones incluyen:

| Categoría | Nombre de la Herramienta | Enlace |
| :--- | :--- | :--- |
| **Análisis de Tráfico de Red** | Wireshark | https://www.wireshark.org/ |
| | NetworkMiner | https://www.netresec.com/?page=NetworkMiner |
| | Zui | https://zui.brimdata.io/ |
| **Forense Digital y Análisis de Artefactos** | Volatility 3 | https://github.com/volatilityfoundation/volatility3 |
| | Volatility 2 | https://github.com/volatilityfoundation/volatility.git |
| | Event Log Explorer | https://eventlogxp.com/ |
| | FTK Imager | https://accessdata.com/product-download/ftk-imager-version-4-5 |
| | ALEAPP | https://github.com/abrignoni/ALEAPP |
| | DB Browser for SQLite | https://sqlitebrowser.org/ |
| | Registry Explorer | https://ericzimmerman.github.io/#!index.md |
| | MFTECmd | https://ericzimmerman.github.io/#!index.md |
| | zipdetails | https://github.com/pmqs/zipdetails |
| | Thunderbird | https://www.thunderbird.net/ |
| | Exiftool | https://exiftool.org/ |
| | VeraCrypt | https://veracrypt.io/ |
| | GnuPG | https://gnupg.org/ |
| **SIEM & Log Analysis** | Splunk | https://www.splunk.com/ |
| | QRadar | https://www.ibm.com/products/qradar-siem |
| **Ingeniería Inversa y Análisis de Malware** | Detect It Easy (DIE) | https://github.com/horsicq/Detect-It-Easy |
| | PEStudio | https://www.winitor.com/ |
| | x32dbg | https://x64dbg.com/ |
| | FLARE FLOSS | https://github.com/mandiant/flare-floss |
| | Scdbg | https://github.com/BestProjects/scdbg |
| | IDA | https://hex-rays.com/ida-free/ |
| | Radare2 | https://github.com/radareorg/radare2 |
| | Ghidra | https://ghidra-sre.org/ |
| | dnSpy | https://github.com/dnSpyEx/dnSpy |
| | readelf | https://man7.org/linux/man-pages/man1/readelf.1.html |
| | strace | https://strace.io/ |
| | SpiderMonkey | https://spidermonkey.dev/ |
| | Strings | https://learn.microsoft.com/en-us/sysinternals/downloads/strings |
| | CRX Viewer | https://robwu.nl/crxviewer/ |
| | de4js | https://thanhle.io.vn/de4js/ |
| | peepdf | https://github.com/jesparza/peepdf |
| | oledump | https://github.com/DidierStevens/DidierStevensSuite/blob/master/oledump.py |
| | oletools | https://github.com/decalage2/oletools/ |
| | ms-offcrypto-tool | https://github.com/nolze/msoffcrypto-tool |
| | XLMMacroDeobfuscator | https://github.com/DissectMalware/XLMMacroDeobfuscator |
| | rtfdump | https://github.com/DidierStevens/DidierStevensSuite/blob/master/rtfdump.py |
| | Hexed.it | https://hexed.it/ |
| | Dedaub | https://app.dedaub.com/ |
| **Procesamiento y Análisis de Datos** | CyberChef | https://gchq.github.io/CyberChef/ |
| | QuickHash | https://www.quickhash-gui.org/ |
| | Hashcat | https://hashcat.net/hashcat/ |
| | keepass2john | https://www.openwall.com/john/ |
| | John the Ripper | https://www.openwall.com/john/ |
| | KeePassXC | https://keepassxc.org/ |
| | Epoch Converter | https://www.epochconverter.com/ |
| | Hashcat | https://hashcat.net/hashcat/ |
| | dCode | https://www.dcode.fr/ |
| **Análisis Multimedia y Evidencia Visual** | SSIM Calculator | https://github.com/asanka-code/ssim-calculator.git |
| **Inteligencia de Amenazas (Threat Intelligence / OSINT)** | VirusTotal | https://www.virustotal.com/ |
| | Malpedia | https://malpedia.caad.fkie.fraunhofer.de/ |
| | Tria.ge | https://tria.ge/ |
| | Any.run | https://any.run/ |
| | VMRay | https://www.vmray.com/ |
| | ThreatFox | https://threatfox.abuse.ch/ |
| | Red Canary | https://redcanary.com/ |
| | URLhaus | https://urlhaus.abuse.ch/ |
| | MITRE ATT&CK | https://attack.mitre.org/ |
| | MalwareBazaar | https://bazaar.abuse.ch/ |
| | MaxMind Geo IP | https://www.maxmind.com/ |
| | Wayback Machine | https://archive.org/web/ |
| | Google Lens | https://lens.google/ |
| | Whois | https://whois.domaintools.com/ |
| | Email Header Analyzer | https://mxtoolbox.com/EmailHeaders.aspx |
| | urlscan.io | https://urlscan.io/ |
| | microlink.io | https://github.com/microlinkhq |
| | Kaspersky Threat Intelligence Portal | https://opentip.kaspersky.com/ |
| | Etherscan | https://etherscan.io/ |
---
*Este repositorio se actualiza continuamente con nuevos escenarios, reportes y análisis técnicos.*
