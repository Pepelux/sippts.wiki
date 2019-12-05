Sipexten identifies extensions on a SIP server. Sipexten can check large network and port ranges.

# Features #
Sipexten allows us to:

  * Identify extensions on a SIP server.
  * Scan large ranges of networks.
  * Scan large ranges of extensions.
  * Connect over UDP or TCP protocol.
  * Try UDP and TCP at the same time.
  * It tells you if the extension line requires authentication or not.
  * Analyze responses using verbose mode.
  * Allow us to customize the UserAgent.
  * It is possible to save all operations into a database.
  * It is possible to run it in silent mode.

# Usage #
```
$ perl sipexten.pl 

SipEXTEN - by Pepelux <pepeluxx@gmail.com>
--------

Usage: perl sipexten.pl -h <host> [options]
 
== Options ==
-m  <string>     = Method: REGISTER/INVITE/OPTIONS (default: REGISTER)
-e  <string>     = Extensions (default 100-300)
-fu  <string>    = From User (by default 100)
-fn  <string>    = From Name
-tu  <string>    = To User (by default 100)
-tn  <string>    = To Name
-cd <string>     = Contact Domain (by default 1.1.1.1)
-d  <string>     = Domain (by default: destination IP address)
-r  <integer>    = Remote port (default: 5060)
-p  <string>     = Prefix (for extensions)
-proto <string>  = Protocol (udp, tcp or all (both of them) - By default: ALL)
-ip <string>     = Source IP (by default it is the same as host)
-ua <string>     = Customize the UserAgent
-db              = Save results into database (sippts.db)
                   database path: %PATH%/sippts.db
-nolog           = Don't show anything on the console
-v               = Verbose (trace information)
-vv              = More verbose (more detailed trace)
-version         = Show version and search for updates
```

  * Search for extension range on a specific server.
```
$ perl sipexten.pl -h 192.168.0.1 -e 100-200 -m REGISTER
```
  * Search extensions from 100 to 2000 on a network range with destination port between 5060 and 5080.
```
$ perl sipexten.pl -h 192.168.0.0/24 -e 100-2000 -r 5060-5080
```
  * If you want to save all operations into a database, you can use -db parameter.
```
$ perl sipexten.pl -h 192.168.0.0/24 -e 100-200 -db
```
  * Also you can run it in silent mode.
```
$ perl sipexten.pl -h 192.168.0.0/24 -e 100-200 -db -nolog
```
  * Maybe 'pplsip' is a known UserAgent and the system automatically blocks the SIP messages. You can change it with a -ua parameter.
```
$ perl sipexten.pl -h 192.168.0.0/24 -e 100-200 -ua myUserAgent
```
   * To check extensions user100 and user101 in 192.169.0.100
```
$ perl sipexten.pl -h 192.168.0.100 -e 100-101 -p user
```

# Example #
```
$ perl sipexten.pl -h 192.168.0.55 -e 100-200 -m REGISTER

IP address	Port	Extension	Authentication                  User-Agent
==========	====	=========	==============                  ==========
192.168.0.55	5060	100		No authentication required      Asterisk PBX 16.2.1
192.168.0.55	5060	101		Require authentication          Asterisk PBX 16.2.1
192.168.0.55	5060	102		IP filtered                     Asterisk PBX 16.2.1
```