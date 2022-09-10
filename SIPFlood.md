# Usage #
```
$ python3 sipflood.py -h

usage: sipflood.py [-h] -i IPADDR [-r RPORT] [-p PROTO] -m METHOD [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fn FROM_NAME] [-fu FROM_USER] [-fd FROM_DOMAIN] [-tn TO_NAME] [-tu TO_USER]
                   [-td TO_DOMAIN] [--digest DIGEST] [-ua USER_AGENT] [-v] [-vv]


░██████╗██╗██████╗░  ███████╗██╗░░░░░░█████╗░░█████╗░██████╗░
██╔════╝██║██╔══██╗  ██╔════╝██║░░░░░██╔══██╗██╔══██╗██╔══██╗
╚█████╗░██║██████╔╝  █████╗░░██║░░░░░██║░░██║██║░░██║██║░░██║
░╚═══██╗██║██╔═══╝░  ██╔══╝░░██║░░░░░██║░░██║██║░░██║██║░░██║
██████╔╝██║██║░░░░░  ██║░░░░░███████╗╚█████╔╝╚█████╔╝██████╔╝
╚═════╝░╚═╝╚═╝░░░░░  ╚═╝░░░░░╚══════╝░╚════╝░░╚════╝░╚═════╝░

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Flood a SIP method =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r RPORT, --port RPORT                          Remote port (default: 5060)
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls (default: udp)
  -m METHOD, --method METHOD                      SIP Method: options|invite|register|subscribe|cancel|bye|...
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -fn FROM_NAME, --from_name FROM_NAME            From Name. Ex: Bob
  -fu FROM_USER, --from_user FROM_USER            From User (default: 100)
  -fd FROM_DOMAIN, --from_domain FROM_DOMAIN      From Domain. Ex: 10.0.0.1
  -tn TO_NAME, --to_name TO_NAME                  To Name. Ex: Alice
  -tu TO_USER, --to_user TO_USER                  To User (default: 100)
  -td TO_DOMAIN, --to_domain TO_DOMAIN            To Domain. Ex: 10.0.0.1
  --digest DIGEST                                 Digest
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)
  -v, --verbose                                   Increase verbosity
  -vv, --more_verbose                             Increase more verbosity


SIP Flood send messages with a selected method
```

# Example #
```
$ python3 sipflood.py -i 192.168.2.203 -r 5080 -m invite -v


Press Ctrl+C to stop
[|] Sending INVITE to 192.168.2.203:5080/UDP ...
```