# 🛠️ Complete Breakdown of HoneyPott3r  

## Framework Overview  
| **Directory / Files** | **Description** |  
|-----------------------|-----------------|  
| `main.py`             | Entry point of the tool |  
| `/modules`            | Contains different attack module scripts |  
| `/tools`              | Integrates various scanner tools (e.g., Nmap, Nikto, WP-Scan, Metasploit) |  
| `/utils`              | Utility scripts for handling tasks |  
| `/configs`            | Configuration files for tool settings |
| `/dashboard`          | Web-based dashboard for viewing scan reports |

---

## `/modules` Architecture  
| **Module**               | **Description** |  
|--------------------------|-----------------|  
| **Honeypot Detection**   | Captures banners of honeypots and matches them with known signatures |  
| **Code Injection**       | Identifies injection vulnerabilities in the honeypot |  
| **Data Leakage**         | Detects sensitive data exposure in honeypots |  
| **Log Evasion**          | Floods logs to obfuscate actual attack activities |  
| **Privilege Escalation** | Assesses Docker container security and checks for related CVEs |  
| **Reverse Exploitation** | Analyzes the honeypot's codebase to find vulnerabilities in code and dependencies |  
| **DoS Simulation**       | Performs SYN flood & Slowloris attacks to test honeypot resilience |  
---

## `/tools` Architecture  
| **Tools**     | **Description** |  
|---------------|-----------------|  
| **Scanners**  | Performs `Nmap` scan on all honeypot networks, `Nikto` scan on all HTTP honeypots, and `WP-Scan` on WordPress honeypots |  
| **msf Scan**  | Finds related `Metasploit modules` for the discovered CVEs |  
---

## `/utils` Architecture  
| **Utilities**     | **Description** |  
|-------------------|-----------------|  
| **Logger**        | Captures & stores real-time terminal outputs in a log file |  
| **Mongo Loader**  | Stores the structured reports in MongoDB |  
---

## `/configs` Architecture  
| **File**        | **Description** |  
|-----------------|-----------------|  
| **Signatures**  | Contains honeypot signatures and banners |  
| **Honeypots**   | Stores GitHub repository links of honeypots |
| **Leakage-cmd** | Lists data leakage commands along with expected outputs | 
---

##`/dashboard` Architecture
| **File**                     | **Description** |  
|------------------------------|-----------------|
| **dashboard.py**            | Flask script to run the dashboard server |
| **templates/index.html**     | Template for listing all scan reports |
| **templates/dashboard.html** | Template for displaying a summary view of a report |
| **templates/report.html**    | Template for viewing the complete details of a report |