Sipscan is a very fast scanner for SIP services over UDP, TCP or TLS. It uses multithread and can scan large ranges of networks.

# Features #
Sipscan works sending and waiting well-formed SIP packages. For example, Nmap is a great tool for scanning networks, but over UDP it is better and faster to send well-formed SIP packages and wait valid responses.

Sipscan tries, by default, to connect over the UDP, TCP and TLS protocols. You can also force to use only over UDP, TCP or TLS.

Sipscan allows us to:
  * Identify PBX servers and SIP devices (SIP proxy, PBX, phone, gateway, etc).
  * Connection via UDP, TCP or TLS protocol.
  * Test over UDP, TCP and TLS at the same time.
  * Use different methods like REGISTER, INVITE or OPTIONS.
  * Scan large ranges of networks.
  * Scan large ranges of ports.
  * Analyze responses using verbose mode.
  * Check if there is a web panel.
  * Get all the phones on a network to ring at the same time (using INVITE as method).
  * To customize the UserAgent.
  * It is possible to save all operations into a database.
  * It is possible to run it in silent mode.
  * It uses multithread to run faster.

# Usage #
```
python3 sipscan.py -h

usage: sipscan.py [-h] [-i IPADDR] [-r REMOTE_PORT] [-p PROTO] [-m METHOD] [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fn FROM_NAME] [-fu FROM_USER] [-fd FROM_DOMAIN] [-tn TO_NAME]
                  [-tu TO_USER] [-td TO_DOMAIN] [-ua USER_AGENT] [-th THREADS] [-ping] [-v] [-vv] [-f FILE]


░██████╗██╗██████╗░  ░██████╗░█████╗░░█████╗░███╗░░██╗
██╔════╝██║██╔══██╗  ██╔════╝██╔══██╗██╔══██╗████╗░██║
╚█████╗░██║██████╔╝  ╚█████╗░██║░░╚═╝███████║██╔██╗██║
░╚═══██╗██║██╔═══╝░  ░╚═══██╗██║░░██╗██╔══██║██║╚████║
██████╔╝██║██║░░░░░  ██████╔╝╚█████╔╝██║░░██║██║░╚███║
╚═════╝░╚═╝╚═╝░░░░░  ╚═════╝░░╚════╝░╚═╝░░╚═╝╚═╝░░╚══╝

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= SIP scanner =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Host/IP address/network (ex: mysipserver.com | 192.168.0.10 | 192.168.0.0/24 | 192.168.0.0-255.255.0.0)
  -r REMOTE_PORT, --remote_port REMOTE_PORT       Ports to scan. Ex: 5060 | 5070,5080 | 5060-5080 | 5060,5062,5070-5080 (default: 5060)
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls|all (default: udp)
  -m METHOD, --method METHOD                      Method used to scan: options, invite, register (default: options)
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -fn FROM_NAME, --from_name FROM_NAME            From Name. Ex: Bob
  -fu FROM_USER, --from_user FROM_USER            From User (default: 100)
  -fd FROM_DOMAIN, --from_domain FROM_DOMAIN      From Domain. Ex: 10.0.0.1
  -tn TO_NAME, --to_name TO_NAME                  To Name. Ex: Alice
  -tu TO_USER, --to_user TO_USER                  To User (default: 100)
  -td TO_DOMAIN, --to_domain TO_DOMAIN            To Domain. Ex: 10.0.0.1
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -th THREADS, --threads THREADS                  Number of threads (default: 100)
  -ping                                           Ping host before scan
  -v, --verbose                                   Increase verbosity
  -vv, --more_verbose                             Increase more verbosity
  -f FILE, --file FILE                            File with several IPs or network ranges


Fast SIP scanner using multithread. SipScan can check several IPs and port ranges. It works with
UDP, TCP and TLS protocols.
```

  * To search SIP services on a simple IP address, for example 192.168.0.1 port 5060 (using OPTIONS method).
```
$ python3 sipscan.py -i 192.168.0.1
```
  * To search SIP services on 192.168.0.0 network (over TCP connection).
```
$ python3 sipscan.py -i 192.168.0.0/24 -p tcp
```
  * To search SIP services on 192.168.0.0 network (over TLS connection).
```
$ python3 sipscan.py -i 192.168.0.0/24 -p tls
```
  * To search a large range of SIP services (using REGISTER method).
```
$ python3 sipscan.py -i 192.168.0.1-192.168.254.254 -m register
```
  * To search a large network range of SIP services on a large port range (using INVITE method).
```
$ python3 sipscan.py -i 192.168.0.1-192.168.254.254 -r 5060-5090 -m invite
```
  * To load one or more IPs, ranges or networks you can write all of then into a file (one per line).
```
$ python3 sipscan.py -f FILE
```
  * Maybe 'pplsip' is a known UserAgent and the system automatically blocks the SIP messages. You can change it with a -ua parameter.
```
$ python3 sipscan.py -i 192.168.0.1-192.168.254.254 -ua myUserAgent
```

# Example #
```
$ python3 sipscan.py -i 192.168.2.0/24 -p all -r 5060-5080 -th 200

[!] IP/Network: 192.168.2.0/24
[!] Port range: 5060-5080
[!] Protocol: UDP, TCP, TLS
[!] Method to scan: OPTIONS
[!] Used threads: 200

 --------------------------------------------------------------------------------------
| IP address    | Port | Proto | Response         | User-Agent                         |
 --------------------------------------------------------------------------------------
| 192.168.2.154 | 5080 | UDP   | 200 OK           | Grandstream GXP2100 1.0.8.6        |
| 192.168.2.203 | 5060 | UDP   | 403 Not relaying | kamailio (5.2.1 (arm6/linux))      |
| 192.168.2.203 | 5080 | UDP   | 404 Not Found    | Asterisk PBX 16.2.1~dfsg-1+deb10u2 |
| 192.168.2.235 | 5060 | UDP   | 200 OK           | Grandstream GXP2130 1.0.9.69       |
| 192.168.2.235 | 5064 | UDP   | 200 OK           | Grandstream GXP2130 1.0.9.69       |
| 192.168.2.235 | 5080 | UDP   | 200 OK           | Grandstream GXP2130 1.0.9.69       |
 --------------------------------------------------------------------------------------
```