**Passive Reconnaissance and Tool Usage**

**Harvester use**
theHarvester -d <domain> -b all
Reveals: 
Public email addresses
Subdomains
Employee Names
Public IPs
ASN info
Public Documents

**Netcraft Use**
https://siteresprt.netcraft.com/?url=<domain>
Can reveal information including:
Hosting provider(s)
OS
Web Server
Certificate Details
Site History

**Metagoofil Usage**
sudo apt install metagoofil
Must create directory 
HELP is sudo python3 metagoofil.py -h
Fix for google search dependency: pip3 install google==2.0.1 --break system packages
Command= sudo python3 metagoofil.py -d <domain> -t pdf -l 10 -f metagoo_out/mydomainfiles.txt

Metagoofil Download:
#!/bin/bash

input="Path to metagoo_out.mydomainfiles.txt"
counter=0

while read -r line 
do

curl "${line}" -0 "full path to metagoo_out"
let counter++
done < "${input}"

Install exiftool: sudo apt-get install exiftool

sudo exiftool 0.pdf

**Google Dorking**
site:<domain> filetype:pdf
Can find pdf, public directories, login pages, etc.

**Notes for Further Recon**
Public IPs
Main Website
E-Commerce platforms
Third-Partys
Cloud Services
Web Server Type
Javascript Frameworks
Certificate Details
Customer Service
Executives(president/director)


END WEEK 1
