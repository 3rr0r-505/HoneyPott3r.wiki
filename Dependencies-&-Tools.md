## Here's the list of tools used in the project:
| Tools name | used for | Installation |
|------------|----------|--------------|
| Netcat | Capture the honeypot's banner for detection | [netcat installation](https://github.com/3rr0r-505/HoneyPott3r/wiki/Dependencies-&-Tools#netcat-installation) |



---
## Tools used in modules:
### Netcat Installation
```bash
sudo apt install netcat
```
----

### Trivy Installation
```bash
sudo apt-get install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy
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
pipx install safety
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
```
check the pipx path match by using `pipx environment`, then restart the system.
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

## Tools used for scanning:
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
curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb > msfinstall && \ chmod 755 msfinstall && \
./msfinstall
```
---