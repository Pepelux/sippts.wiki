SIP Digest Crack is a tool to crack the digest authentications within the SIP protocol.

# Usage #
```
$ python3 sipcrack.py -h

optional arguments:
  -h, --help                        show this help message and exit
  -w WORDLIST, --wordlist WORDLIST  Wordlist for bruteforce
  -bf, --bruteforce                 Bruteforce password (config in lib/pplsip.cfg)
  -p PREFIX, --prefix PREFIX        Prefix for passwords
  -s SUFFIX, --suffix SUFFIX        Suffix for passwords
  -v, --verbose                     Increase verbosity
  -f FILE, --file FILE              SipCrack format file with SIP Digest hashes
  -charset CHARSET                  Charset for bruteforce (default: printable)
  -min MIN, --min_length MIN        Min length for bruteforce (default: 1)
  -max MAX, --max_length MAX        Max length for bruteforce (default: 8)
```