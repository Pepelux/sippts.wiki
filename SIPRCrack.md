Siprcrack is a remote password cracker for SIP services. Siprcrack can test passwords for several users in different IPs and port ranges.

# Features #
Siprcrack allows us to:
  * Test remotely a list of users and passwords using REGISTER method.
  * Test users and passwords on a network range.
  * Use a prefix for extensions range (maybe user and extension is not the same).
  * Connection via UDP, TCP or TLS protocol.
  * Resume a previous session.
  * Analyze responses using verbose mode.
  * Allow us to customize the UserAgent.

# Usage #
```
$ python3 siprcrack.py -h
usage: siprcrack.py [-h] -i IPADDR [-r REMOTE_PORT] -e EXTEN [--user USER] [-pr PREFIX] [-l LENGHT] [-p PROTO] [-d DOMAIN] [-cd CONTACT_DOMAIN] [-ua USER_AGENT] -w WORDLIST
                    [-th THREADS] [-v] [--nocolor]


░██████╗██╗██████╗░  ██████╗░███████╗███╗░░░███╗░█████╗░████████╗███████╗  ░█████╗░██████╗░░█████╗░░█████╗░██╗░░██╗
██╔════╝██║██╔══██╗  ██╔══██╗██╔════╝████╗░████║██╔══██╗╚══██╔══╝██╔════╝  ██╔══██╗██╔══██╗██╔══██╗██╔══██╗██║░██╔╝
╚█████╗░██║██████╔╝  ██████╔╝█████╗░░██╔████╔██║██║░░██║░░░██║░░░█████╗░░  ██║░░╚═╝██████╔╝███████║██║░░╚═╝█████═╝░
░╚═══██╗██║██╔═══╝░  ██╔══██╗██╔══╝░░██║╚██╔╝██║██║░░██║░░░██║░░░██╔══╝░░  ██║░░██╗██╔══██╗██╔══██║██║░░██╗██╔═██╗░
██████╔╝██║██║░░░░░  ██║░░██║███████╗██║░╚═╝░██║╚█████╔╝░░░██║░░░███████╗  ╚█████╔╝██║░░██║██║░░██║╚█████╔╝██║░╚██╗
╚═════╝░╚═╝╚═╝░░░░░  ╚═╝░░╚═╝╚══════╝╚═╝░░░░░╚═╝░╚════╝░░░░╚═╝░░░╚══════╝  ░╚════╝░╚═╝░░╚═╝╚═╝░░╚═╝░╚════╝░╚═╝░░╚═╝

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Remote password cracker =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r REMOTE_PORT, --remote_port REMOTE_PORT       Remote port (default: 5060)
  -e EXTEN, --exten EXTEN                         Extensions to attack. Ex: 100 | 100,102,105 | 100-200 | 100,102,200-300
  --user USER                                     Force From and To User. Use prefix only for Auth User (not in extension)
  -pr PREFIX, --prefix PREFIX                     Prefix for auth user, used for authentication
  -l LENGHT, --lenght LENGHT                      Lenght of the extensions (if sett, left padding with 0's
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls (default: udp)
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -w WORDLIST, --wordlist WORDLIST                Wordlist for bruteforce
  -th THREADS, --threads THREADS                  Number of threads (default: 10)
  -v, --verbose                                   Increase verbosity
  --nocolor                                       Show result without colors


A password cracker making use of digest authentication. Sipcrack uses multithread and can test
passwords for several users using bruteforce.
```

# Example #
```
$ python3 siprcrack.py -i 192.168.2.203 -r 5080 -e 100,101,103-105 -w wordlist/rockyou.txt


Press Ctrl+C to stop


[!] IP/Network: 192.168.2.203
[!] Port: 5080
[!] Exten range: 100,101,103-105
[!] Protocol: UDP
[!] Total threads: 5
[!] Wordlist: wordlist/rockyou.txt

[|] Scanning 192.168.2.203:5080/UDP => Exten/Pass: 103/123456 - 200 OK
Password for user 103 found: 123456
[/] Scanning 192.168.2.203:5080/UDP => Exten/Pass: 100/123123 - 200 OK
Password for user 100 found: 123123
[/] Scanning 192.168.2.203:5080/UDP => Exten/Pass: 105/secret - 200 OK
Password for user 105 found: secret
[/] Scanning 192.168.2.203:5080/UDP => Exten/Pass: 101/666666 - 200 OK
Password for user 101 found: 666666
[|] Scanning 192.168.2.203:5080/UDP => Exten/Pass: 104/passw0rd - 200 OK
Password for user 104 found: passw0rd
 ------------------------------------------------
| IP address    | Port | Proto | User | Password |
 ------------------------------------------------
| 192.168.2.203 | 5080 | UDP   | 100  | 123123   |
| 192.168.2.203 | 5080 | UDP   | 101  | 666666   |
| 192.168.2.203 | 5080 | UDP   | 103  | 123456   |
| 192.168.2.203 | 5080 | UDP   | 104  | passw0rd |
| 192.168.2.203 | 5080 | UDP   | 105  | secret   |
 ------------------------------------------------
```
