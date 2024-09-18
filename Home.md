# Set of tools for penetration testing on the SIP protocol #

Sippts is a set of tools to audit VoIP servers and devices using SIP protocol. Sippts is programmed in Python script and the tools are:
  * _**Sipscan**_ is a fast scanner for SIP services that uses multithread. Sipscan can check several IPs and port ranges and it can work over UDP or TCP.
https://github.com/Pepelux/sippts/wiki/Command-rtpbleedinject
[Click here to read more about SIPscan](https://github.com/Pepelux/sippts/wiki/Command-scan)

  * _**Sipexten**_ identifies extensions on a SIP server. Also tells you if the extension line requires authentication or not. Sipexten can check several IPs and port ranges.

[Click here to read more about SIPexten](https://github.com/Pepelux/sippts/wiki/Command-exten)

  * _**Siprcrack**_ is a remote password cracker. Siprcrack can test passwords for several users in different IPs and port ranges.

[Click here to read more about SIPRcrack](https://github.com/Pepelux/sippts/wiki/Command-rcrack)

  * _**Sipinvite**_ checks if a server allow us to make calls without authentication. If the SIP server has a bad configuration, it will allow us to make calls to external numbers. Also it can allow us to transfer the call to a second external number.

[Click here to read more about SIPinvite](https://github.com/Pepelux/sippts/wiki/Command-invite)

  * _**SipDigestLeak**_ Exploits the SIP digest leak vulnerability discovered by Sandro Gauci that affects a large number of hardware and software devices.

[Click here to read more about SIPDigestLeak](https://github.com/Pepelux/sippts/wiki/Command-leak)

  * _**SipFlood**_ Send unlimited messages to the target.

[Click here to read more about SIPFlood](https://github.com/Pepelux/sippts/wiki/Command-flood)

  * _**SipSend**_ Allow us to send a customized SIP message and analyze the response.

[Click here to read more about SIPSend](https://github.com/Pepelux/sippts/wiki/Command-send)

  * _**WsSend**_ Allow us to send a customized SIP message over WebSockets and analyze the response.

[Click here to read more about WsSend](https://github.com/Pepelux/sippts/wiki/Command-wssend)

  * _**SipEnumerate**_ Enumerate available methods of a SIP service/server.

[Click here to read more about SIPEnumerate](https://github.com/Pepelux/sippts/wiki/Command-enumerate)

  * _**SipDump**_ Extracts SIP Digest authentications from a PCAP file.

[Click here to read more about SIPDump](https://github.com/Pepelux/sippts/wiki/Command-dump)

  * _**SipCrack**_ Cracking tool to crack the digest authentications within the SIP protocol.

[Click here to read more about SIPCrack](https://github.com/Pepelux/sippts/wiki/Command-dcrack)

  * _**RTPBleed**_ is a known bug that affects several versions of Asterisk and RTPProxy.

[Click here to read more about RTPBleed](https://github.com/Pepelux/sippts/wiki/Command-rtpbleed)

[Click here to read more about RTCPBleed](https://github.com/Pepelux/sippts/wiki/Command-rtcpbleed)

[Click here to read more about RTPBleedFlood](https://github.com/Pepelux/sippts/wiki/Commmand-rtpbleedflood)

[Click here to read more about RTPBleedInject](https://github.com/Pepelux/sippts/wiki/Command-rtpbleedinject)
