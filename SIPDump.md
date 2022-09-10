Extracts SIP Digest authentications from a PCAP file.

# Usage #
```
$ python3 sipdump.py -h

usage: sipdump.py [-h] -f FILE -o OFILE


░██████╗██╗██████╗░  ██████╗░██╗░░░██╗███╗░░░███╗██████╗░
██╔════╝██║██╔══██╗  ██╔══██╗██║░░░██║████╗░████║██╔══██╗
╚█████╗░██║██████╔╝  ██║░░██║██║░░░██║██╔████╔██║██████╔╝
░╚═══██╗██║██╔═══╝░  ██║░░██║██║░░░██║██║╚██╔╝██║██╔═══╝░
██████╔╝██║██║░░░░░  ██████╔╝╚██████╔╝██║░╚═╝░██║██║░░░░░
╚═════╝░╚═╝╚═╝░░░░░  ╚═════╝░░╚═════╝░╚═╝░░░░░╚═╝╚═╝░░░░░

    █▀█ █▀▀ █▀█ █▀▀ █░░ █░█ ▀▄▀
BY  █▀▀ ██▄ █▀▀ ██▄ █▄▄ █▄█ █░█

 -= SIP Dump =-

optional arguments:
  -h, --help                     show this help message and exit
  -f FILE, --file FILE           PCAP file to analyze
  -o OFILE, --output-file OFILE  Save digest to file in SipCrack format


Extracts SIP Digest authentications from a PCAP file
```

# Example #

```
$ python3 sipdump.py -f ../voipbox/tmp/captura3.pcap -o data.txt

[!] Input file: ../voipbox/tmp/captura3.pcap ...
[!] Output file: data.txt ...


[192.168.2.100->192.168.2.120] test201:8fc3017399843f85624f64b8fe362452
[192.168.2.100->192.168.2.120] test202:4fa59b5fe2127856eda31a4f2dcd41d1

The found data has been saved
```