Siprcrack is a remote password cracker for SIP services. Siprcrack can test passwords for several users in different IPs and port ranges.

# Features #
Siprcrack allows us to:
  * Test remotely a list of users and passwords using REGISTER method.
  * Test users and passwords on a network range.
  * Use a prefix for extensions range (maybe user and extension is not the same).
  * Connect over UDP, TCP or TLS protocol.
  * Resume a previous session.
  * Analyze responses using verbose mode.
  * Allow us to customize the UserAgent.

# Usage #
```
$ python3 siprcrack.py -h

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r REMOTE_PORT, --remote_port REMOTE_PORT       Remote port (default: 5060)
  -e EXTEN, --exten EXTEN                         Extensions to attack. Ex: 100 | 100,102,105 | 100-200 | 100,102,200-300
  -pr PREFIX, --prefix PREFIX                     Prefix for extensions, used for authentication
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls (default: udp)
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -w WORDLIST, --wordlist WORDLIST                Wordlist for bruteforce
  -th THREADS, --threads THREADS                  Number of threads (default: 10)```

```