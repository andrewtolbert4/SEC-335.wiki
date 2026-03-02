# Lab 6-1 #

**Grabbing Password Hashing**

# View the shadow file (requires root)
sudo cat /etc/shadow

# Grab only entries that have an actual hash (filter out locked/no-login accounts)
sudo awk -F: '$2 ~ /^\$/' /etc/shadow

**Grabbing Corresponding User Info**

tail -n 3 /etc/passwd

sudo tail -n 3 /etc/shadow

**Shadow File Format**

username:$ID$rounds=N$SALT$HASH:last_changed:min:max:warn:inactive:expire:reserved

Example : galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSm...:19143:0:99999:7:::

**Using unshadow**

# Basic usage
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt

cat unshadowed.txt

**Manual**

grep gandalf etc_passwd.txt > gandalf_passwd.txt

grep gandalf etc_shadow.txt > gandalf_shadow.txt

unshadow gandalf_passwd.txt gandalf_shadow.txt > gandalf_unshadowed.txt

**Using JtR**

# Basic dictionary attack
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

# Using a smaller wordlist first (faster)
john --wordlist=/usr/share/seclists/Passwords/Common-Credentials/xato-net-10-million-passwords-10000.txt unshadowed.txt

# View cracked passwords
john --show unshadowed.txt

# Clear previous session to re-crack
rm ~/.john/john.pot

**Cracking with Hashcat**

# Crack SHA-512 hashes with rockyou
hashcat -m 1800 -a 0 -o cracked.txt etc_shadow.txt /usr/share/wordlists/rockyou.txt

# View results
cat cracked.txt

**Verifying Hashes**

from passlib.hash import sha512_crypt

# Generate hash from known password + salt
result = sha512_crypt.hash("galadrielarwen111", rounds=1000, salt="poPWvLT/CfA/sxS/")
print(result)

# Verify a password against a known hash
is_match = sha512_crypt.verify("galadrielarwen111", "$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2...")
print("Match:", is_match)

python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('galadrielarwen111',rounds=1000,salt='poPWvLT/CfA/sxS/'))"