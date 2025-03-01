# 📑 Tools Used in the Project

## 🔧 List of Tools  
| **Tool Name**        | **Purpose**                                       | **Installation Guide**  |
|----------------------|---------------------------------------------------|-------------------------|
| Netcat               | Banner capturing for detection                    | [Netcat Installation](#netcat-installation) |
| Trivy                | Docker image Vulnerability scanning               | [Trivy Installation](#trivy-installation) |
| Bandit               | Honeypot codebase analysis                        | [Bandit Installation](#bandit-installation) |
| Safety-cli           | Python package vulnerability scanning             | [Safety-cli Installation](#safety-cli-installation) |
| Hping3               | SYN flood DoS attack simulation                   | [Hping3 Installation](#hping3-installation) |
| Slowhttptest         | Slowloris DoS attack simulation                   | [Slowhttptest Installation](#slowhttptest-installation) |
| Nmap                 | Honeypot Network scanning and reconnaissance      | [Nmap Installation](#nmap-installation) |
| Nikto                | Web vulnerability scanning                        | [Nikto Installation](#nikto-installation) |
| WPScan               | WordPress vulnerability scanning                  | [WP-Scan Installation](#wp-scan-installation) |
| Metasploit-Framework | Finding related modules for exploitation          | [Metasploit Installation](#metasploit-framework-installation) |
| MongoDB              | Storing scan reports                              | [MongoDB Installation](#mongoDB-installation) |
| Docker               | Finding vulnerabilities in honeyppot docker image | [Docker Installation](#docker-installation) |
---

## ⚙️ Tools Installation Guide  

### Netcat Installation  
```bash
sudo apt install netcat-traditional
```
----

### Trivy Installation
```bash
sudo apt install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt update
sudo apt install trivy
```
or 
```bash
wget https://github.com/aquasecurity/trivy/releases/download/v0.18.3/trivy_0.18.3_Linux-64bit.deb
sudo dpkg -i trivy_0.18.3_Linux-64bit.deb
```
---

### Bandit Installation
```bash
pip install bandit
```
or (if python is installed by apt)
```bash
sudo apt install python3-bandit
```
---

### Safety-cli Installation
```bash
pip install safety
```
or (using pipx)
```bash
sudo apt install pipx
pipx install safety
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
``` 
- Check the pipx path using, `pipx environment`. Then restart the system.
---

### Hping3 Installation
```bash
sudo apt install hping3
```
---

### Slowhttptest Installation
```bash
sudo apt install slowhttptest
```
---

## 🔍 Tools Used for Scanning
### Nmap Installation
```bash
sudo apt install nmap
```
---

### Nikto Installation
```bash
sudo apt install nikto
```
---

### WP-Scan Installation
```bash
sudo apt install wpscan
```
or
```bash
sudo apt install ruby
sudo apt install build-essential libcurl4-openssl-dev libxml2 libxml2-dev libxslt1-dev ruby-dev  libgmp-dev zlib1g-dev
sudo gem install wpscan
```
---

### Metasploit-Framework Installation
```bash
curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb > msfinstall && chmod 755 msfinstall && ./msfinstall
```
---

### MongoDB Installation
```bash
sudo apt install gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```
---

### Docker Installation
```bash
sudo apt update
sudo apt install ca-certificates curl && sudo install -m 0755 -d /etc/apt/keyrings && sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc && sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```