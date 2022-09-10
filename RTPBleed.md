# Usage #
```
$ python3 rtpbleed.py -h

usage: rtpbleed.py [-h] -i IPADDR [-s START_PORT] [-e END_PORT] [-l LOOPS] [-p PAYLOAD] [-d DELAY]


██████╗░████████╗██████╗░  ██████╗░██╗░░░░░███████╗███████╗██████╗░
██╔══██╗╚══██╔══╝██╔══██╗  ██╔══██╗██║░░░░░██╔════╝██╔════╝██╔══██╗
██████╔╝░░░██║░░░██████╔╝  ██████╦╝██║░░░░░█████╗░░█████╗░░██║░░██║
██╔══██╗░░░██║░░░██╔═══╝░  ██╔══██╗██║░░░░░██╔══╝░░██╔══╝░░██║░░██║
██║░░██║░░░██║░░░██║░░░░░  ██████╦╝███████╗███████╗███████╗██████╔╝
╚═╝░░╚═╝░░░╚═╝░░░╚═╝░░░░░  ╚═════╝░╚══════╝╚══════╝╚══════╝╚═════╝░

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Detects the RTP Bleed vulnerability sending RTP streams =-

optional arguments:
  -h, --help                              show this help message and exit
  -i IPADDR, --ip IPADDR                  Target IP address
  -s START_PORT, --start_port START_PORT  Start port of the host (default: 10000)
  -e END_PORT, --end_port END_PORT        End port of the host (default: 20000)
  -l LOOPS, --loops LOOPS                 Number of times to probe the port ranges on the target(s) (default: 4)
  -p PAYLOAD, --payload PAYLOAD           Codec payload (default: 0)
  -d DELAY, --delay DELAY                 Delay for timeout in microseconds (default: 50)


The RTP bleed Bug is a serious vulnerability in a number of RTP proxies. This weakness allows
malicious users to inject and receive RTP streams of ongoing calls without needing to be positioned
as man-in-the-middle. This may lead to eavesdropping of audio calls, impersonation and possibly cause
toll fraud by redirecting ongoing calls.

More info about the vulnerability: https://www.rtpbleed.com/
```

# Example #
```
$ python3 rtpbleed.py -i 192.168.1.1

[!] Target IP: 192.168.1.1
[!] Port range: 10000-20000
[!] Payload type: 0
[!] Number of tries per port: 4
[!] Delay between tries: 50 microseconds

[+] Checking port: 10070 with payload type 0 (Seq number: 1)
[+] received 172 bytes from target port 10070 - loop 1
    [-] SSRC: 55954f70 - Timestamp: 1124640 - Seq number: 26239
[+] Checking port: 10070 with payload type 0 (Seq number: 3)
[+] received 172 bytes from target port 10070 - loop 3
    [-] SSRC: 55954f70 - Timestamp: 1125440 - Seq number: 26244
```