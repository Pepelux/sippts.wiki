SIPSend allow us to send a customized SIP message and analyze the response.

# Usage #
```
$ python3 sipsend.py -h

usage: sipsend.py [-h] -i IPADDR [-r RPORT] [-p PROTO] -m METHOD [-d DOMAIN] [-cd CONTACT_DOMAIN] [-fn FROM_NAME] [-fu FROM_USER] [-fd FROM_DOMAIN] [-ft FROM_TAG] [-tn TO_NAME]
                  [-tu TO_USER] [-td TO_DOMAIN] [-tt TO_TAG] [--digest DIGEST] [--branch BRANCH] [-cid CALLID] [--cseq CSEQ] [--sdp] [-ua USER_AGENT]


░██████╗██╗██████╗░  ░██████╗███████╗███╗░░██╗██████╗░
██╔════╝██║██╔══██╗  ██╔════╝██╔════╝████╗░██║██╔══██╗
╚█████╗░██║██████╔╝  ╚█████╗░█████╗░░██╔██╗██║██║░░██║
░╚═══██╗██║██╔═══╝░  ░╚═══██╗██╔══╝░░██║╚████║██║░░██║
██████╔╝██║██║░░░░░  ██████╔╝███████╗██║░╚███║██████╔╝
╚═════╝░╚═╝╚═╝░░░░░  ╚═════╝░╚══════╝╚═╝░░╚══╝╚═════╝░

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Send a customized message =-

optional arguments:
  -h, --help                                      show this help message and exit
  -i IPADDR, --ip IPADDR                          Target IP address
  -r RPORT, --port RPORT                          Remote port (default: 5060)
  -p PROTO, --proto PROTO                         Protocol: udp|tcp (default: udp)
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
  --digest DIGEST                                 Digest
  --branch BRANCH                                 Branch
  -cid CALLID, --callid CALLID                    CallID
  --cseq CSEQ                                     Seq number
  --sdp                                           Include SDP
  -ua USER_AGENT, --user_agent USER_AGENT         User-Agent header (default: pplsip)


SIP Send allow us to send a customized SIP message and analyze the response.
```