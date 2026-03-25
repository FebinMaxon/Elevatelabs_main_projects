Automated Incident Response System

A Cybersecurity Incident Response & Log Analysis Tool developed using Python and Tkinter.
This application helps detect brute-force login attacks and suspicious authentication activity by analysing system log files and presenting results in a SOC-style graphical dashboard.

📌 Project Overview

Security teams often need to analyse large authentication logs to detect malicious login attempts.
Manual analysis is slow and error-prone.

This project provides a lightweight SIEM-style monitoring tool that:

Parses authentication logs
Detects suspicious IP behaviour
Assigns threat scores
Generates alerts
Provides visual incident response dashboard

It is designed for:

✅ Cybersecurity students
✅ SOC learning labs
✅ Mini-SIEM academic projects
✅ Log forensics demonstrations

⚙️ Features
🖥️ Dark-Theme SOC GUI Dashboard
📂 Log file selection (auth.log / SSH logs)
⚡ Automated threat scoring algorithm
🌍 IP geo-location lookup
📊 Risk classification: LOW / MEDIUM / HIGH
🚨 Alert generation for high-risk attackers
📑 Export forensic report in JSON format
📈 Real-time progress tracking during analysis
🧠 Behaviour-based attack detection logic
🧠 Detection Logic

The system analyses login patterns using multiple security indicators:

Number of failed login attempts per IP
Burst attack detection within short time window
Multiple username targeting behaviour
Foreign country login attempts
Successful login after repeated failures

Each indicator contributes to a Threat Score.

Final classification:

🟢 LOW → Normal behaviour
🟡 MEDIUM → Suspicious activity
🔴 HIGH → Likely brute-force attack
🏗️ System Workflow
User launches the GUI application
Selects an authentication log file
Application parses logs using Regex pattern matching
Extracts:
IP address
Username
Login status
Timestamp
Threat scoring algorithm evaluates behaviour
Results displayed in:
Analysis Log
IP Risk Table
Alert Panel
Detailed Incident View
User exports incident report as JSON
💻 Tech Stack
Programming Language: Python 3
GUI Framework: Tkinter
Libraries Used:
requests (IP geo-location lookup)
threading
datetime
regex
json
Platform: Windows / Linux
📂 Project Structure (Example)
incident-response-project/
│
├── incident_response_gui.py
├── auth.log
├── incident_report.json
├── README.md
└── screenshots/
▶️ How to Run
Step 1 — Install Requirements
pip install requests

Tkinter is pre-installed with Python.

Linux users may need:

sudo apt install python3-tk
Step 2 — Run the Application
python incident_response_gui.py
Step 3 — Use the Tool
Click Browse → Select log file
Click Run Analysis
View detected threats
Export JSON report
📊 Example Output
High-risk attacker IP detected
Threat score displayed
Alert generated
Country information shown
Incident report saved
🎯 Benefits
Improves incident detection speed
Reduces manual log analysis effort
Provides visual cybersecurity monitoring
Helps learn SOC workflows
Acts as Mini-SIEM prototype
🚀 Future Improvements
Real-time log monitoring (live SIEM)
Database storage for incidents
Automated firewall IP blocking
Graph-based analytics dashboard
Integration with ELK / Wazuh
Web-based dashboard version




Phishing Simulation Platform

A Cybersecurity Awareness & Phishing Attack Simulation Tool designed to help organizations and students understand how phishing attacks work and how users respond to them.

This platform allows security teams to simulate phishing campaigns, track user interactions, and improve overall security awareness training.

📌 Project Overview

Phishing attacks are one of the most common cybersecurity threats.
Many users unknowingly click malicious links or submit sensitive credentials.

This project provides a controlled phishing simulation environment where:

Fake phishing emails/pages can be deployed
User behaviour can be monitored
Awareness training effectiveness can be measured

It is useful for:

✅ Cybersecurity labs
✅ Security awareness programs
✅ Ethical hacking demonstrations
✅ Academic research projects

⚙️ Features
📧 Simulated phishing email campaigns
🌐 Fake login / phishing web pages
👤 User interaction tracking
📊 Campaign analytics dashboard
🧪 Safe testing environment
📁 Data logging for analysis
🔐 Educational ethical-use design
🧠 How It Works

1️⃣ Admin configures a phishing campaign
2️⃣ Target users receive simulated phishing email

3️⃣ When users:

Click link
Enter credentials
Ignore email

their behaviour is logged for analysis

4️⃣ Platform generates reports such as:

Click rate
Credential submission rate
Awareness level indicators

This helps improve security training strategies.

🏗️ System Workflow
Campaign setup
Email delivery simulation
Fake webpage interaction
Event logging
Behaviour analytics
Awareness reporting
💻 Tech Stack (Typical)
Python / Flask / Django (backend)
HTML / CSS / JS (phishing page UI)
SQLite / PostgreSQL (data storage)
SMTP simulation / local mail testing

(You can adjust stack section based on your actual code.)

📂 Project Structure (Example)
phishing-simulation-platform/
│
├── app.py
├── templates/
├── static/
├── database.db
├── campaign_logs/
└── README.md
▶️ How to Run
1️⃣ Install requirements
pip install -r requirements.txt
2️⃣ Start server
python app.py
3️⃣ Open browser
http://localhost:5000
📊 Educational Benefits
Helps understand real-world phishing techniques
Improves organizational security awareness
Demonstrates social engineering attack lifecycle
Useful for cybersecurity training workshops
⚠️ Ethical Use Disclaimer

This project is intended only for educational and authorized security awareness purposes.

Do NOT use this platform to:

❌ Conduct real malicious phishing attacks
❌ Collect real credentials without consent
❌ Violate privacy or cybersecurity laws

Always perform simulations in a controlled lab environment.

🚀 Future Improvements
Email template generator
AI-based phishing detection training
Advanced analytics dashboard
Multi-tenant campaign management
Cloud deployment


Web Vulnerability Scanner

A Python-based Automated Web Security Scanner designed to detect common web application vulnerabilities such as SQL Injection, XSS, and insecure configurations.

This tool helps cybersecurity students and penetration testers perform basic vulnerability assessment on web applications.

📌 Project Overview

Web applications are frequent targets of cyber attacks.
Manual security testing is time-consuming and requires technical expertise.

This project provides a lightweight automated scanner that:

Crawls web pages
Tests input fields and URLs
Detects common vulnerabilities
Generates security scan results

It is mainly built for:

✅ Cybersecurity students
✅ Ethical hacking practice
✅ Mini penetration testing labs
✅ Academic security research

⚙️ Features
🔎 Automated website crawling
💉 SQL Injection vulnerability detection
⚡ Cross-Site Scripting (XSS) testing
🔐 Security misconfiguration checks
📄 Scan result reporting
🧪 Safe testing for learning environments
🧠 How It Works

1️⃣ User enters the target website URL
2️⃣ Scanner crawls the website and collects:

Forms
Input fields
Links

3️⃣ Tool injects test payloads into parameters

Examples:

SQL payload → ' OR '1'='1
XSS payload → <script>alert(1)</script>

4️⃣ It analyses server responses to detect:

Error messages
Script execution
Response anomalies

5️⃣ Vulnerabilities are displayed in the scan report

🏗️ System Workflow
URL Input
Page Crawling
Payload Injection
Response Analysis
Vulnerability Detection
Report Generation
💻 Tech Stack
Language: Python 3
Libraries commonly used:
requests
BeautifulSoup
urllib
re
Platform: Windows / Linux
📂 Project Structure (Example)
web-vulnerability-scanner/
│
├── scanner.py
├── crawler.py
├── payloads.txt
├── report.txt
└── README.md
▶️ How to Run
Step 1 — Install dependencies
pip install requests beautifulsoup4
Step 2 — Run scanner
python scanner.py
Step 3 — Enter target URL

Example:

http://testphp.vulnweb.com

Scanner will start vulnerability testing automatically.

📊 Example Output
SQL Injection vulnerability found
XSS vulnerability detected
Vulnerable URL and parameter shown
Security report generated
🎯 Benefits
Automates basic penetration testing tasks
Helps students understand web attacks
Improves secure coding awareness
Useful mini-tool for security labs
⚠️ Ethical Use Warning

This tool must be used only on:

✅ Your own websites
✅ Lab environments
✅ Authorized penetration testing

Do NOT scan:

❌ Government websites
❌ Production company systems
❌ Any system without permission

Unauthorized scanning may be illegal.

🚀 Future Improvements
GUI version of scanner
Multi-threaded fast scanning
Authentication testing
OWASP Top 10 full coverage
HTML/PDF vulnerability reports


A Python-based cybersecurity toolkit featuring two powerful desktop GUI applications:

Password Analyzer & Wordlist Generator

Steganography Studio (Image-Based Data Hiding Tool)

This toolkit is designed for educational use, ethical hacking, and authorized security testing only.

📌 Features Overview
1️⃣ Password Analyzer & Wordlist Generator

Password strength analysis (length, complexity, patterns)

Crack-time estimation (zxcvbn-inspired logic)

Intelligent wordlist generation using:

Names, nicknames, pet names

Birth years & custom keywords

Case variations & leetspeak mutations

Number and year combinations

GUI-based interface (Tkinter)

Wordlist export in .txt format

Optimized for tools like Hashcat and John the Ripper

2️⃣ Steganography Studio

Hide secret messages inside images using LSB steganography

Supports PNG, BMP, JPG, TIFF

Optional password-based XOR encryption

Real-time image capacity indicator

Secure message extraction with delimiter detection

Modern GUI with image preview

Lossless image export support

🛠️ Tools & Technologies

Programming Language: Python 3.x

GUI Framework: Tkinter (ttk)

Image Processing: Pillow (PIL)

Algorithms Used:

Password entropy & pattern analysis

LSB steganography

XOR-based encryption

Modules: itertools, datetime, os, tkinter.scrolledtext






<p align='center'>
  <img src="https://i.imgur.com/iOyxLPf.png" alt="Logo"> <br>
  <a href="https://github.com/Tuhinshubhra/ExtAnalysis/releases/tag/v.1.0.5"><img src="https://img.shields.io/badge/Version-1.0.5-brightgreen.svg?style=style=flat-square" alt="version"></a>
  <img src="https://img.shields.io/badge/OS-Windows%2C%20Linux-blue.svg">
  <a href="https://github.com/Tuhinshubhra/ExtAnalysis/"><img src="https://img.shields.io/badge/python-3-orange.svg?style=style=flat-square" alt="Python Version"></a>
  <a href="https://github.com/Tuhinshubhra/ExtAnalysis/stargazers"><img src="https://img.shields.io/github/stars/Tuhinshubhra/ExtAnalysis.svg" alt="GitHub stars" /></a>
  <a href="https://github.com/Tuhinshubhra/ExtAnalysis/blob/master/LICENSE"><img src="https://img.shields.io/github/license/Tuhinshubhra/ExtAnalysis.svg" alt="GitHub license" /></a>
  <a href="https://twitter.com/r3dhax0r"><img src="https://img.shields.io/twitter/url/https/github.com/Tuhinshubhra/ExtAnalysis.svg?style=social" alt="Twitter" /></a>
</p>
<hr>
<p align='center'>
	<a href="#features-of-extanalysis-">Features</a> • <a href="#how-do-i-install-it">Installation</a> • <a href="#how-do-i-use-it">Use</a> • <a href="#python-modules-used">Modules Used</a> • <a href="#screenshots">Screenshots</a> • <a href="#license-and-credits">License</a>
</p>
<hr>


### With ExtAnalysis you can :

 - Download & Analyze Extensions From:
	 - [Chrome Web Store](https://chrome.google.com)
	 - [Firefox Addons](https://addons.mozilla.org)	 
- Analyze Installed Extensions of:
	- Google Chrome
	- Mozilla Firefox
	- Opera Browser (Coming Soon)	
- Upload and Scan Extensions. Supported formats:
	- .crx
	- .xpi
	- .zip
	
## Features of ExtAnalysis :

- View Basic Informations:
	- Name, Author, Description and Version
- Manifest Viewer
- In depth permission information
- Extract Intels from files which include:
	- URLs and domains
	- IPv6 and IPv4 addresses
	- Bitcoin addresses
	- Email addresses
	- File comments
	- Base64 encoded strings
- View and Edit files. Supported file types:
	- html
	- json
	- JavaScript
	- css
- VirusTotal Scans For:
	- URLs
	- Domains
	- Files 
- RetireJS Vulnerability scan for JavaScript files
- Network graph of all files and URLs
- Reconnaissance tools for extracted URLs:
	- Whois Scan
	- HTTP headers viewer
	- URL Source viewer
	- GEO-IP location
- Some Fun Stuffs that include:
	- Dark Mode 
	- Inbuilt chiptune player (*Jam on to some classic chiptune while ExtAnalysis does the work*)

## How do I install it?
Installing ExtAnalysis is simple! It runs on python3, so make sure `python3` and `python3-pip` are installed and follow these steps:

```
git clone https://github.com/Tuhinshubhra/ExtAnalysis
```
```
cd ExtAnalysis
```
```
pip3 install -r requirements.txt
```

For proper analysis don't forget to add your virustotal api.


## How do I use it?
Once the installation is done you can jump straight ahead and run ExtAnalysis by running the command:
 **$** `python3 extanalysis.py`
It should automatically launch ExtAnalysis in a new browser window.

For other options check out the help menu **$** `python3 extanalysis.py --help`

```
usage: extanalysis.py [-h HOST] [-p PORT] [-v] [-u] [-q] [--help]

optional arguments:
  -h HOST, --host HOST  Host to run ExtAnalysis on. Default host is 127.0.0.1
  -p PORT, --port PORT  Port to run ExtAnalysis on. Default port is 13337
  -v, --version         Shows version and quits
  -u, --update          Checks for update
  -q, --quiet           Quiet mode shows only errors on cli!
  --help                Shows this help menu and exits
```

## Installing Docker Engine

Use the following [link](https://docs.docker.com/engine/install/)

## Docker Build

 ```
 docker build -t extanalysis .
 ```

## Docker Usage

 ```
 docker run --rm -it -p 13337:13337 extanalysis -h 0.0.0.0
 ```

### Using Docker Compose

 ```bash
 docker compose build
 
 docker compose up

 ## Or just:
 docker compose up --build
 
 ## To run only for one-time use
 docker-compose run --rm --build -it -p 13337:13337 extanalysis -h 0.0.0.0

 ## To run in the background
 docker compose up -d
 ```

## Python Modules Used:

 - `flask` for the webserver
 - `python-whois` for Whois lookup
 - `maxminddb` for parsing the Geo-IP database
 - `requests` for http headers and source code viewer

## Screenshots
<p align="center">
  <img alt="Main Menu" src="https://i.imgur.com/FcGarWG.png" />
   <!-- img alt="Results" src="https://i.imgur.com/7Dlkz3O.png" /> -->
  <img alt="Results" src="https://i.imgur.com/vIOSDLe.png" />
 </p>

## Contribution
You can contribute to the development of ExtAnalysis by improving some code or even reporting by bugs. 

For any other queries feel free to contact me via twitter: [@r3dhax0r](https://twitter.com/r3dhax0r)

Below is a list of people who contributed to the development of ExtAnalysis (*only pull requests!*)
#### Contributors
- WebBreacher
- Nilay Nath Sharan

##  License and Credits
ExtAnalysis is licensed under [GNU General Public License v3.0](https://github.com/Tuhinshubhra/ExtAnalysis/blob/master/LICENSE). 
Attribution to all the third-party libraries used can be found in the [CREDITS](https://github.com/Tuhinshubhra/ExtAnalysis/blob/master/CREDITS) file.


<br>
<h4 align="center">Copyright (C) 2019 - 2022 Tuhinshubhra</h4>
