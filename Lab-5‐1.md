### LAB 5-1 ###

**CEWL**

Service that crawls a website and generates a wordlist based on the text found.

ex. cewl http://10.0.5.21/bios/frodo -w frodo.txt

-w <filename>  Writes output to a file

-d <depth>  Sets depth on how many links to crawl

-m <min length>  Set minimum word length

grep ^[A-Z] frodo.txt  Extracts only uppercase items.



**RSMangler**

Service that takes a wordlist and creates mangled variants by adding numbers, special characters, years, etc.

ex. rsmangler -f frodo.small.txt --min 9 --max 12 -o frodo.mangled.txt 

-f <file>  Input wordlist file

-o <file>  Output mangled wordlist to

--min <n>  Minimum Password Length

--max <n>  Maximum Password Length

wc -l frodo.mangled.txt   Checks wordlist and gives amount of words


**Hydra**

Logon cracker that supports HTTP and SSH and is used for scripted password guessing attempts

**HTTP**

hydra -l <username> -P <wordlist> -f <target_ip> http-get <directory>

**SSH**

-l <user>   single username

-L <file>   File with list of usernames

-p <pass>   Single Password

-P <file>   File with list of passwords

-f   Stop after first valid password found

-o <file>   Writes results to a file

Always end directory with /



**Reflection** 

I would say that my passwords are not very guessable as they have no relation to me.

They are repeated on multiple services and systems.

I don't believe it is on Rockyou just based on what I could find but I am not sure how to fully check. 

Realistically I should probably look into changing my passwords to something entirely as that would help with any leaked passwords. 

I would say that I avoid password sharing, avoid using it on sketchy sites, and avoid typing it anywhere to be seen.