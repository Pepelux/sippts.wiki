Sipcrack is a remote password cracker for SIP services. Sipcrack can test passwords for several users in different IPs and port ranges.

# Features #
Sipcrack allows us to:
  * Test remotely a list of users and passwords using REGISTER method.
  * Test users and passwords on a network range.
  * Use a prefix for extensions range (maybe user and extension is not the same).
  * Connect over UDP or TCP protocol.
  * Try UDP and TCP at the same time.
  * Resume a previous session.
  * Analyze responses using verbose mode.
  * Allow us to customize the UserAgent.

# Usage #
```
$ perl sipcrack.pl

SipCRACK - by Pepelux <pepeluxx@gmail.com>
--------

Usage: perl sipcrack.pl -h <host> -w wordlist [options]
 
== Options ==
-e  <string>     = Extension (default from 100 to 300)
-cd <string>     = Contact Domain (by default 1.1.1.1)
-d  <string>     = Domain (by default: destination IP address)
-l  <integer>    = Local port (default: 5070)
-r  <integer>    = Remote port (default: 5060)
-p  <string>     = Prefix (for extensions)
-proto <string>  = Protocol (UDP or TCP - By default: UDP)
-ip <string>     = Source IP (by default it is the same as host)
-ua <string>     = Customize the UserAgent
-resume          = Resume last session
-db              = Save results into database (sippts.db)
-w               = Wordlist
-v               = Verbose (trace information)
-vv              = More verbose (more detailed trace)
-version         = Show version and search for updates
```

  * Try to crack extensions from 100 to 1000 on 192.168.0.1 port 5060.
```
perl sipcrack.pl -h 192.168.0.1 -w wordlist
```

  * Try to crack extensions from user100 to user200 on 192.168.0.0 network.
```
perl sipcrack.pl -h 192.168.0.0/24 -e 100-200 -p user -w wordlist
```

# Example #
```
$ perl sipcrack.pl -h 192.168.0.55 -e 100-200 -w dictionary
Found match: 192.168.0.55:5060 - User: 100 - Pass: p3p3lux
Found match: 192.168.0.55:5060 - User: 101 - Pass: p3p3lux

IP address	Port	Proto   Exten	Pass
==========	====	=====   =====	====
192.168.0.55	5060	udp     100	p3p3lux
192.168.0.55	5060	udp     101	p3p3lux
```