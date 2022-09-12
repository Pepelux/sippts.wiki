# Usage #
```
$ python3 rtcpbleed.py -h

usage: rtcpbleed.py [-h] -i IPADDR [-s START_PORT] [-e END_PORT] [-d DELAY]


██████╗░████████╗░█████╗░██████╗░  ██████╗░██╗░░░░░███████╗███████╗██████╗░
██╔══██╗╚══██╔══╝██╔══██╗██╔══██╗  ██╔══██╗██║░░░░░██╔════╝██╔════╝██╔══██╗
██████╔╝░░░██║░░░██║░░╚═╝██████╔╝  ██████╦╝██║░░░░░█████╗░░█████╗░░██║░░██║
██╔══██╗░░░██║░░░██║░░██╗██╔═══╝░  ██╔══██╗██║░░░░░██╔══╝░░██╔══╝░░██║░░██║
██║░░██║░░░██║░░░╚█████╔╝██║░░░░░  ██████╦╝███████╗███████╗███████╗██████╔╝
╚═╝░░╚═╝░░░╚═╝░░░░╚════╝░╚═╝░░░░░  ╚═════╝░╚══════╝╚══════╝╚══════╝╚═════╝░

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= Detects the RTP Bleed vulnerability sending RTCP streams =-

optional arguments:
  -h, --help                              show this help message and exit
  -i IPADDR, --ip IPADDR                  Target IP address
  -s START_PORT, --start_port START_PORT  Start port of the host (default: 10001)
  -e END_PORT, --end_port END_PORT        End port of the host (default: 20001)
  -d DELAY, --delay DELAY                 Delay for timeout in microseconds (default: 1)


The RTP bleed Bug is a serious vulnerability in a number of RTP proxies. This weakness allows
malicious users to inject and receive RTP streams of ongoing calls without needing to be positioned
as man-in-the-middle. This may lead to eavesdropping of audio calls, impersonation and possibly cause
toll fraud by redirecting ongoing calls.

More info about the vulnerability: https://www.rtpbleed.com/
```
# Example #

```
$ python3 rtcpbleed.py -i 192.168.1.1
[!] Target IP: 192.168.1.1
[!] Port range: 10001-20001
[!] Delay between tries: 1 microseconds

received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
received 64 bytes from target port 10057
```