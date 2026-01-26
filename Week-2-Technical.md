**Ping Sweep**

'''bash
for ip in $(seq 2 50); do ping -c 1 -W 10.0.5.$ip | grep "64 bytes" | cut -d " "
'''

'''bash
**Fping Sweep**
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt
'''

'''bash
**Single Nmap**
sudo nmap -sn 10.0.5.21
'''

'''bash
**Nmap Sweep**
sudo nmap -sn 10.0.5.2-50 -oG - | grep "Up" | awk '{print $2}' > sweep3.txt
'''

**Personal Reflections**

Always use nmap with sudo

fping is more efficient than ping loops

nmap is more reliable against firewalls compared to fping and ping

