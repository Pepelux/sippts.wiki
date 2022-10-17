WsSend allow us to send a customized SIP message over WebSockets and analyze the response.

# Usage #
```
$ python3 wssend.py -h

usage: wssend.py [-h] -i IPADDR -r REMOTE_PORT [-path PATH] [-v] [-p PROTO] [-m METHOD] [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fn FROM_NAME] [-fu FROM_USER] [-fd FROM_DOMAIN]
                 [-ft FROM_TAG] [-tn TO_NAME] [-tu TO_USER] [-td TO_DOMAIN] [-tt TO_TAG] [-ua USER_AGENT]

☎️  SIPPTS BY 🅿 🅴 🅿 🅴 🅻 🆄 🆇

█████████████████████████████████████████████
█▄─█▀▀▀█─▄█─▄▄▄▄███─▄▄▄▄█▄─▄▄─█▄─▀█▄─▄█▄─▄▄▀█
██─█─█─█─██▄▄▄▄─███▄▄▄▄─██─▄█▀██─█▄▀─███─██─█
▀▀▄▄▄▀▄▄▄▀▀▄▄▄▄▄▀▀▀▄▄▄▄▄▀▄▄▄▄▄▀▄▄▄▀▀▄▄▀▄▄▄▄▀▀

💾 https://github.com/Pepelux/sippts
🐦 https://twitter.com/pepeluxx

 -= Send a customized message =-

options:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP
  -r REMOTE_PORT, --remote_port REMOTE_PORT       Target port
  -path PATH                                      WS path (Ex: /ws)
  -v, --verbose                                   Increase verbosity
  -p PROTO, --proto PROTO                         Protocol: udp|tcp|tls (default: udp)
  -m METHOD, --method METHOD                      SIP Method: options|invite|register|subscribe|cancel|bye|...
  -d DOMAIN, --domain DOMAIN                      SIP Domain or IP address. Ex: my.sipserver.com (default: target IP address)
  -cd CONTACT_DOMAIN, --contact_domain CONTACT_DOMAIN
                                                  Domain or IP address for Contact header. Ex: 10.0.1.2
  -fn FROM_NAME, --from_name FROM_NAME            From Name. Ex: Bob
  -fu FROM_USER, --from_user FROM_USER            From User (default: 100)
  -fd FROM_DOMAIN, --from_domain FROM_DOMAIN      From Domain. Ex: 10.0.0.1
  -ft FROM_TAG, --from_tag FROM_TAG               From Tag
  -tn TO_NAME, --to_name TO_NAME                  To Name. Ex: Alice
  -tu TO_USER, --to_user TO_USER                  To User (default: 100)
  -td TO_DOMAIN, --to_domain TO_DOMAIN            To Domain. Ex: 10.0.0.1
  -tt TO_TAG, --to_tag TO_TAG                     To Tag
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)


Send SIP messages over WebSockets.
```