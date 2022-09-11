Sipexten identifies extensions on a SIP server. Sipexten can check large network and port ranges.

# Features #
Sipexten allows us to:

  * Identify extensions on a SIP server.
  * Scan large ranges of networks.
  * Scan large ranges of extensions.
  * Connection via UDP, TCP or TLS protocol.
  * It tells you if the extension line requires authentication or not.
  * Analyze responses using verbose mode.
  * Allow us to customize the UserAgent.
  * It is possible to save all operations into a database.
  * It is possible to run it in silent mode.

# Usage #
```
$ python3 sipexten.py -h

usage: sipexten.py [-h] -i IPADDR [-r REMOTE_PORT] [-e EXTEN] [-pr PREFIX] [-p PROTO] [-m METHOD] [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fu FROM_USER] [-ua USER_AGENT]
                   [-th THREADS] [-v] [-vv]


░██████╗██╗██████╗░  ███████╗██╗░░██╗████████╗███████╗███╗░░██╗
██╔════╝██║██╔══██╗  ██╔════╝╚██╗██╔╝╚══██╔══╝██╔════╝████╗░██║
╚█████╗░██║██████╔╝  █████╗░░░╚███╔╝░░░░██║░░░█████╗░░██╔██╗██║
░╚═══██╗██║██╔═══╝░  ██╔══╝░░░██╔██╗░░░░██║░░░██╔══╝░░██║╚████║
██████╔╝██║██║░░░░░  ███████╗██╔╝╚██╗░░░██║░░░███████╗██║░╚███║
╚═════╝░╚═╝╚═╝░░░░░  ╚══════╝╚═╝░░╚═╝░░░╚═╝░░░╚══════╝╚═╝░░╚══╝

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Identify extensions on a PBX =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r REMOTE_PORT, --remote_port REMOTE_PORT       Remote port (default: 5060)
  -e EXTEN, --exten EXTEN                         Extensions to scan. Ex: 100 | 100,102,105 | 100-200 | 100,102,200-300 (default: 100-300)
  -pr PREFIX, --prefix PREFIX                     Prefix for extensions, used for authentication
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls (default: udp)
  -m METHOD, --method METHOD                      Method used to scan: options, invite, register (default: register)
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -fu FROM_USER, --from_user FROM_USER            From User (default: 100)
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -th THREADS, --threads THREADS                  Number of threads (default: 100)
  -v, --verbose                                   Increase verbosity
  -vv, --more_verbose                             Increase more verbosity
  --nocolor                                       Show result without colors

Identifies extensions on a SIP server. Also tells you if the extension line requires authentication
or not. Sipexten uses multithread and can check several IPs and port ranges.
```

# Example #
```
$ python3 sipexten.py -i 192.168.2.203 -r 5080 -e 100-200

[!] IP/Network: 192.168.2.203
[!] Port: 5080
[!] Exten range: 100-200
[!] Protocol: UDP
[!] Method to scan: REGISTER
[!] Total threads: 100

 --------------------------------------------------------------------------------------------------
| IP address    | Port | Proto | Extension | Response         | User-Agent                         |
 --------------------------------------------------------------------------------------------------
| 192.168.2.203 | 5080 | UDP   | 100       | 401 Unauthorized | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.203 | 5080 | UDP   | 101       | 401 Unauthorized | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.203 | 5080 | UDP   | 102       | 403 Forbidden    | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.203 | 5080 | UDP   | 103       | 401 Unauthorized | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.203 | 5080 | UDP   | 104       | 401 Unauthorized | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.203 | 5080 | UDP   | 105       | 401 Unauthorized | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
 --------------------------------------------------------------------------------------------------
```