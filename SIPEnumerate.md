Enumerate available methods of a SIP service/server.

# Usage #
```
$ python3 sipenumerate.py -h

usage: sipenumerate.py [-h] -i IPADDR [-r RPORT] [-p PROTO] [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fn FROM_NAME] [-fu FROM_USER] [-tn TO_NAME] [-tu TO_USER] [-ua USER_AGENT] [-v]


░██████╗██╗██████╗░  ███████╗███╗░░██╗██╗░░░██╗███╗░░░███╗███████╗██████╗░░█████╗░████████╗███████╗
██╔════╝██║██╔══██╗  ██╔════╝████╗░██║██║░░░██║████╗░████║██╔════╝██╔══██╗██╔══██╗╚══██╔══╝██╔════╝
╚█████╗░██║██████╔╝  █████╗░░██╔██╗██║██║░░░██║██╔████╔██║█████╗░░██████╔╝███████║░░░██║░░░█████╗░░
░╚═══██╗██║██╔═══╝░  ██╔══╝░░██║╚████║██║░░░██║██║╚██╔╝██║██╔══╝░░██╔══██╗██╔══██║░░░██║░░░██╔══╝░░
██████╔╝██║██║░░░░░  ███████╗██║░╚███║╚██████╔╝██║░╚═╝░██║███████╗██║░░██║██║░░██║░░░██║░░░███████╗
╚═════╝░╚═╝╚═╝░░░░░  ╚══════╝╚═╝░░╚══╝░╚═════╝░╚═╝░░░░░╚═╝╚══════╝╚═╝░░╚═╝╚═╝░░╚═╝░░░╚═╝░░░╚══════╝

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Enumerate methods =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r RPORT, --port RPORT                          Remote port (default: 5060)
  -p PROTO, --proto PROTO                         Protocol: udp|tcp (default: udp)
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -fn FROM_NAME, --from_name FROM_NAME            From Name. Ex: Bob
  -fu FROM_USER, --from_user FROM_USER            From User (default: 100)
  -tn TO_NAME, --to_name TO_NAME                  To Name. Ex: Alice
  -tu TO_USER, --to_user TO_USER                  To User (default: 100)
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -v, --verbose                                   Increase verbosity


Enumerate available methods of a SIP service/server.
```

# Examples #

```
$ python3 sipenumerate.py -i 192.168.2.203 -r 5080

[!] IP address: 192.168.2.203:5080/UDP

REGISTER => 401 Unauthorized
SUBSCRIBE => 401 Unauthorized
NOTIFY => 200 OK
PUBLISH => 489 Bad Event
MESSAGE => 415 Unsupported Media Type
INVITE => 404 Not Found
OPTIONS => 404 Not Found
ACK => 404 Not Found
CANCEL => 481 Call leg/transaction does not exist
BYE => 481 Call leg/transaction does not exist
PRACK => 481 Call leg/transaction does not exist
INFO => 481 Call leg/transaction does not exist
REFER => 603 Declined (No dialog)
UPDATE => 481 Call leg/transaction does not exist
```