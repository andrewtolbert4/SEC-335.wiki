**Single Host Test**
echo > /dev/tcp/10.0.5.21/80

/dev/tcp is a built-in bash device that intercepts the path and creates a TCP socket connection.

Useful for when other tools aren't available.

**Nmap Scanning**

sudo nmap 10.0.5.31 - too all ports

sudo nmap 10.0.5.31 -p 3389 -Only port 3389

sudo nmap 10.0.5.31 -p 3389 -Pn  -Bypasses host discovery

Sudo is stealthier compared to without it, as it avoids completing the full 3-way handshake.


**Notes for myself**

Every if statements needs a fi

Always use Sudo with nmap

/dev/tcp is helpful if nmap isn't available.

<img width="418" height="393" alt="Screenshot 2026-01-26 at 2 27 30 PM" src="https://github.com/user-attachments/assets/c16c1fa2-e9ad-4958-a729-c1bff772d619" />

