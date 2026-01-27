**NMAP WIKI COMMANDS AND HELPFUL TIPS**

Basic Structure: sudo nmap [options] <target>

**Host Discovery**

-sn : Scan only ping not port

-Pn : Bypass host discovery

**Port Scanning**

-p # :scan single port

-p #,#,# : scan multiple specific ports

-p #-# : scan port range

-p- :scan all ports

**Scan Types**

-sS : SYN Scan

-sT : TCP connect scan

-sU : UDP Scan

**Service/Version Running**

-sV : Version Detection

-A : Aggressive detection to find OS, Version, Scripts, Traceroute

**Output**

-oN file.txt :Normal output to file

-oG file.txt :Grepable output
