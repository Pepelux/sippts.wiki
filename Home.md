# **Suite of tools for penetration test over SIP protocol**

Sippts is a suite of tools to audit VoIP servers and devices using SIP protocol. Sippts is programmed in Perl script and it consists of:

**_Sipscan_**

Fast scanner for SIP services that uses multithread. Sipscan can check several IPs and port ranges and it works with UDP, TCP and TLS.

[Click here to read more about SIPscan](https://github.com/Pepelux/sippts/wiki/SIPscan)

**_Sipexten_**

Identifies extensions on a SIP server. Also tells you if the extension line requires authentication or not. Sipexten uses multithread and can check several IPs and port ranges.

[Click here to read more about SIPexten](https://github.com/Pepelux/sippts/wiki/SIPexten)

**_Sipcracker_**

Remote password cracker. Sipcrack uses multithread and can test passwords for several users in different IPs and port ranges.

[Click here to read more about SIPcracker](https://github.com/Pepelux/sippts/wiki/SIPcracker)

**_Sipreport_**

All tools can save results into a SQLite database. With Sipreport it is possible to extract info from the database.

[Click here to read more about SIPreport](https://github.com/Pepelux/sippts/wiki/SIPreport)

**_Sipinvite_**

Checks if a server allow us to make calls without authentication. If the SIP server has a bad configuration, it will allow us to make calls to external numbers. Also it can allow us to transfer the call to a second external number.

[Click here to read more about SIPinvite](https://github.com/Pepelux/sippts/wiki/SIPinvite)

**_Sipsniff_**

Simple sniffer for SIP protocol that allows us to filter by SIP method type.

[Click here to read more about SIPsniff](https://github.com/Pepelux/sippts/wiki/SIPsniff)

**_Sipspy_**

Simple sip server that show us digest auth requests and responses.

[Click here to read more about SIPspy](https://github.com/Pepelux/sippts/wiki/SIPspy)

**_SipDigestLeak_**

SipDigestLeak exploits the vulnerability discovered by Sandro Gauci that affects a large number of hardware and software devices.

[Click here to read more about SIPDigestLeak](https://github.com/Pepelux/sippts/wiki/SIPDigestLeak)
