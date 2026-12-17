# SERVICE-ENUMERATION-LAB-REPORT
Lab report on Network &amp; Service Enumeration covering 30 challenges (Nmap, NetBIOS, DNS, SNMP, SMB, NFS, NTP, FTP, Wireshark, and IKE scan)
# Network & Service Enumeration Lab Report

## Challenge 1: NetBIOS Enumeration
![Challenge 1](Screenshot%202026-12-15%20232755.png)

**Command Executed:** `nmblookup -A 10.0.2.15`

**Observed Output:** Looking up status of 10.0.2.15 / No reply from 10.0.2.15

**Explanation:** This command checks the NetBIOS name table of the target IP over UDP port 137. There was no reply from 10.0.2.15, which means NetBIOS or SMB name services are turned off or blocked on this host.

## Challenge 2: Fast Nmap Scan
![Challenge 2](Screenshot%202026-12-15%20232811.png)

**Command Executed:** `nmap -F 10.0.2.15`

**Observed Output:** Host is up. All 100 scanned ports on 10.0.2.15 are in ignored states. Not shown: 100 filtered tcp ports (no-response)

**Explanation:** A fast Nmap scan (-F) checks the top 100 most common TCP ports. Even though the host is online, all 100 ports gave no reply and showed as filtered, which means a firewall or NAT rule is blocking the packets.

## Challenge 3: DNS Records Enumeration
![Challenge 3](Screenshot%202026-12-15%20232855.png)

**Command Executed:** `nslookup example.com && dig ANY example.com +noall +answer && dig MX example.com +noall +answer && dig NS example.com +noall +answer`

**Observed Output:** Resolved IPv4 (A) addresses (172.66.147.243, 104.20.23.154), IPv6 (AAAA) addresses, Name Servers (elliott.ns.cloudflare.com, hera.ns.cloudflare.com), and MX records.

**Explanation:** Using nslookup and dig helps us view different DNS records such as A, AAAA, NS, MX, and RRSIG. This makes it easy to find out the website's IP addresses, name servers, and mail server setup.

## Challenge 4: SNMP Enumeration (SNMPwalk)
![Challenge 4](Screenshot%202026-12-15%20233009.png)

**Command Executed:** `snmpwalk -v1 -c public 10.0.2.15`

**Observed Output:** Timeout: No Response from 10.0.2.15

**Explanation:** SNMPwalk tries to read system information from the target over UDP port 161 using the default 'public' community string. Since UDP does not wait for a connection handshake, no active SNMP service on 10.0.2.15 simply causes a timeout.

## Challenge 5: TTL OS Fingerprinting
![Challenge 5](Screenshot%202026-12-15%20233050.png)

**Command Executed:** `ping -c 4 example.com`

**Observed Output:** 64 bytes from 172.66.147.243: icmp_seq=1..4 ttl=255

**Explanation:** We can estimate the target's operating system by looking at the Time-To-Live (TTL) value in ping replies (usually 64 for Linux, 128 for Windows, and 255 for network devices or edge servers). Seeing ttl=255 shows that the reply came from a network device or CDN edge server with a starting TTL of 255.

## Challenge 6: Anonymous LDAP Query
![Challenge 6](Screenshot%202026-12-15%20233536.png)

**Command Executed:** `ldapsearch -x -H ldap://10.0.2.15 -b "dc=example,dc=com"`

**Observed Output:** ldap_sasl_bind(SIMPLE): Can't contact LDAP server (-1)

**Explanation:** This command tries to connect anonymously (-x) to an LDAP directory service on TCP port 389. The error confirms that no LDAP server is running on 10.0.2.15.

## Challenge 7: SMTP VRFY / EXPN Enumeration
![Challenge 7](Screenshot%202026-12-15%20233553.png)

**Command Executed:** `printf "VRFY root\r\nEXPN admin\r\nQUIT\r\n" | nc -w 3 10.0.2.15 25`

**Observed Output:** (UNKNOWN) [10.0.2.15] 25 (smtp) : Connection refused

**Explanation:** The SMTP commands VRFY and EXPN are used to check if usernames or mailing lists exist on a mail server. The 'Connection refused' message means TCP port 25 is closed and no mail service is running on 10.0.2.15.

## Challenge 8: NTP Enumeration
![Challenge 8](Screenshot%202026-12-15%20234056.png)

**Command Executed:** `ntpq -p 127.0.0.1 && ntpq -p 10.0.2.15 (after installing and starting ntpsec)`

**Observed Output:** Displayed the active NTP peer table on 127.0.0.1 (including stratum 2 and stratum 3 peers, delay, offset, and jitter), followed by '***Request timed out' for 10.0.2.15.

**Explanation:** The ntpq -p command lists the time servers synced with an NTP service. After starting ntpsec locally, 127.0.0.1 showed its active NTP peers, while 10.0.2.15 timed out because no NTP service is open on that IP.

## Challenge 9: FTP Banner Grabbing
![Challenge 9](Screenshot%202026-12-15%20234354.png)

**Command Executed:** `nc -w 3 127.0.0.1 21`

**Observed Output:** 220 (vsFTPd 3.0.5)

**Explanation:** Connecting to TCP port 21 with Netcat shows the FTP welcome banner. Because vsftpd is running locally on 127.0.0.1, the server replied with '220 (vsFTPd 3.0.5)', which tells us the exact FTP software and version.

## Challenge 10: Anonymous FTP Login
![Challenge 10](Screenshot%202026-12-15%20235121.png)

**Command Executed:** `printf "USER anonymous\r\nPASS test@example.com\r\nQUIT\r\n" | nc -w 3 127.0.0.1 21`

**Observed Output:** 220 (vsFTPd 3.0.5) / 331 Please specify the password. / 230 Login successful. / 221 Goodbye.

**Explanation:** By default, vsftpd blocks anonymous logins. After turning on 'anonymous_enable=YES' in /etc/vsftpd.conf and restarting the service, the server allowed anonymous login ('230 Login successful.'). The setting was changed back to 'anonymous_enable=NO' afterward to keep the system safe.

## Challenge 11: SMB NSE Enumeration
![Challenge 11](Screenshot%202026-12-16%20000804.png)

**Command Executed:** `nmap --script smb-os-discovery -p445 10.0.2.15 && nmap --script smb-enum-users -p445 10.0.2.15`

**Observed Output:** Host is up. 445/tcp filtered microsoft-ds (for both smb-os-discovery and smb-enum-users scans).

**Explanation:** These Nmap scripts try to find the operating system details and user accounts through SMB on TCP port 445. Both scans showed port 445 as filtered, which means no SMB service is open or a firewall is blocking it on 10.0.2.15.

## Challenge 12: Enum4linux SMB/NetBIOS Enumeration
![Challenge 12](Screenshot%202026-12-16%20001527.png)

**Command Executed:** `enum4linux -a 10.0.2.15`

**Observed Output:** [E] Can't find workgroup/domain / No reply from 10.0.2.15 / [E] Server doesn't allow session using username '', password ''. Aborting remainder of tests.

**Explanation:** Enum4linux automatically checks a target for SMB shares, NetBIOS names, and user accounts. Because 10.0.2.15 has no active Samba service and does not allow blank (null) logins, the tool stopped the rest of the checks.

## Challenge 13: NFS Exports Enumeration
![Challenge 13](Screenshot%202026-12-16%20024753.png)

**Command Executed:** `showmount -e 10.0.2.15`

**Observed Output:** clnt_create: RPC: Unable to receive

**Explanation:** The showmount -e command checks if the target is sharing any Network File System (NFS) folders. Getting 'RPC: Unable to receive' means no RPC or NFS server service is running on 10.0.2.15.

## Challenge 14: SNMP NSE Enumeration
![Challenge 14](Screenshot%202026-12-16%20024829.png)

**Command Executed:** `nmap -sU -p161 --script snmp-sysdescr 10.0.2.15 && nmap -sU -p161 --script snmp-processes 10.0.2.15`

**Observed Output:** Host is up. 161/udp closed snmp (for both snmp-sysdescr and snmp-processes scans).

**Explanation:** Using a UDP scan (-sU) on port 161, these Nmap scripts try to read system details and running processes via SNMP. Since port 161/udp is closed, no SNMP service is running on 10.0.2.15.

## Challenge 15: DNS Zone Transfer (AXFR)
![Challenge 15](Screenshot%202026-12-16%20024921.png)

**Command Executed:** `dig axfr zonetransfer.me @nsztm1.digi.ninja`

**Observed Output:** Full zone transfer succeeded, returning 53 DNS records (SOA, DNSKEY, MX, A, NS, CERT, HINFO, PTR, LOC, and TXT records) for zonetransfer.me.

**Explanation:** A DNS zone transfer (AXFR) copies all DNS records from a name server. Here, the server allowed the request and leaked 53 records, including subdomains, IP addresses, and mail servers, which is a security risk if left open on real servers.

## Challenge 16: Service Version Detection
![Challenge 16](Screenshot%202026-12-16%20025014.png)

**Command Executed:** `nmap -sV 127.0.0.1`

**Observed Output:** 21/tcp open ftp vsftpd 3.0.5 | Service Info: OS: Unix (Not shown: 999 closed tcp ports (reset)).

**Explanation:** The -sV flag tells Nmap to check open ports and find the exact software version running on them. On localhost (127.0.0.1), Nmap found vsftpd 3.0.5 running on TCP port 21.

## Challenge 17: Operating System Detection
![Challenge 17](Screenshot%202026-12-16%20025054.png)

**Command Executed:** `sudo nmap -O 127.0.0.1`

**Observed Output:** Device type: general purpose | Running: Linux 2.6.X|5.X | OS details: Linux 2.6.32, Linux 5.0 - 6.2 | Network Distance: 0 hops

**Explanation:** Running sudo nmap -O checks network packets to guess the target's operating system. Scanning 127.0.0.1 correctly detected a Linux system with a network distance of 0 hops because it is the local machine.

## Challenge 18: Banner Grabbing
![Challenge 18](Screenshot%202026-12-16%20025202.png)

**Command Executed:** `nc 127.0.0.1 21`

**Observed Output:** 220 (vsFTPd 3.0.5)

**Explanation:** Banner grabbing uses Netcat (nc) to connect directly to an open port and read its welcome message. Connecting to port 21 on 127.0.0.1 showed '220 (vsFTPd 3.0.5)', confirming the FTP server version.

## Challenge 19: HTTP Enumeration
![Challenge 19](Screenshot%202026-12-16%20025243.png)

**Command Executed:** `nmap -p80 --script http-enum,http-title 127.0.0.1`

**Observed Output:** Host is up. 80/tcp closed http

**Explanation:** The http-enum and http-title scripts look for web pages and folders on TCP port 80. Since port 80 is closed, there is no web server running on 127.0.0.1.

## Challenge 20: DNSSEC Enumeration
![Challenge 20](Screenshot%202026-12-16%20025320.png)

**Command Executed:** `dig +dnssec DNSKEY zonetransfer.me @nsztm1.digi.ninja`

**Observed Output:** status: NOERROR | flags: qr aa rd; OPT PSEUDOSECTION: flags: do | ANSWER SECTION: zonetransfer.me. 7200 IN DNSKEY 256 3 7 ...

**Explanation:** Using +dnssec with dig checks if a domain uses DNSSEC security and shows its public signing key. The output returned NOERROR with the 'do' (DNSSEC OK) flag and displayed the DNSKEY record for zonetransfer.me.

## Challenge 21: LDAP Enumeration with Windapsearch
![Challenge 21](Screenshot%202026-12-16%20033514.png)

**Command Executed:** `python3 windapsearch.py -d domain.local -u user -p pass --groups`

**Observed Output:** [+] No DC IP provided. Will try to discover via DNS lookup. / [!] Unable to locate domain controller IP through host lookup. Please provide manually

**Explanation:** Windapsearch checks Active Directory for users and groups. Since there is no Domain Controller set up in this local Kali lab, the tool could not find a server IP.

## Challenge 23: DNS Cache Snooping
![Challenge 23](Screenshot%202026-12-16%20040645.png)

**Command Executed:** `cat /etc/resolv.conf && dig example.com @192.168.100.1 +norecurse`

**Observed Output:** nameserver 192.168.100.1 / ;; communications error to 192.168.100.1#53: timed out / ;; no servers could be reached

**Explanation:** Adding +norecurse asks the DNS server if a domain is already saved in its cache. The request timed out, meaning 192.168.100.1 blocks external cache snooping queries.

## Challenge 24: Wireshark OS Detection
![Challenge 24](Screenshot%202026-12-16%20041031.png)

**Command Executed:** Display Filter: tcp.flags.syn == 1 && tcp.flags.ack == 1 (triggered via sudo systemctl start vsftpd && sudo nmap -sS -p 21 127.0.0.1)

**Observed Output:** Frame 18: 127.0.0.1 -> 127.0.0.1 | TCP 60 | 21 -> 41922 [SYN, ACK] Seq=0 Ack=1 Win=65495 Len=0 MSS=65495 | Time to Live: 64

**Explanation:** Looking at TCP [SYN, ACK] packets in Wireshark helps guess the OS using TTL and Window size. Frame 18 shows TTL=64 and Win=65495, which are standard values for a Linux system.

## Challenge 25: IKE Scan VPN Fingerprinting
![Challenge 25](Screenshot%202026-12-17%20183021.png)

**Command Executed:** `sudo ike-scan 10.0.2.15`

**Observed Output:** 10.0.2.15 Main Mode Handshake returned HDR=(CKY-R=0000000000000000) (8 transforms) / Ending ike-scan 1.9.6: 1 hosts scanned in 0.006 seconds. 1 returned handshake

**Explanation:** The ike-scan tool checks UDP port 500 to find IPsec VPN services. Getting a Main Mode handshake back confirms that an IKE/VPN service is running on 10.0.2.15.

## Challenge 26: Full Enumeration Profile
![Challenge 26](Screenshot%202026-12-17%20183051.png)

**Command Executed:** `sudo nmap -sS -sV -O --top-ports 100 127.0.0.1 && rpcinfo -p 127.0.0.1`

**Observed Output:** 21/tcp open ftp vsftpd 3.0.5 | OS details: Linux 2.6.32, Linux 5.0 - 6.2 | 127.0.0.1: RPC: Remote system error - Connection refused

**Explanation:** Running Nmap with -sS, -sV, and -O scans open ports, service versions, and the OS together. It found vsftpd 3.0.5 on Linux, while rpcinfo showed that no RPC services are running.

## Challenge 27: IPv6 Discovery
![Challenge 27](Screenshot%202026-12-17%20183111.png)

**Command Executed:** `ip -6 a && sudo nmap -6 -O ::1`

**Observed Output:** lo: inet6 ::1/128 | eth0: inet6 fd17:625c:f037:2:cb08:4b70:3587:9c0e/64 & fe80::a00:27ff:fee0:b723/64 | Nmap scan report for localhost (::1): 21/tcp open ftp | OS details: Linux 3.7 - 4.15

**Explanation:** The ip -6 a command shows the machine's IPv6 addresses, and nmap -6 scans them. The scan confirmed that FTP on port 21 is also open over IPv6 on Linux.

## Challenge 28: NTP Trace
![Challenge 28](Screenshot%202026-12-17%20183127.png)

**Command Executed:** `sudo systemctl start ntpsec && ntptrace 127.0.0.1`

**Observed Output:** localhost: stratum 3, offset 0.009277, synch distance 0.030125

**Explanation:** The ntptrace command checks the time server chain for an NTP service. After starting ntpsec, localhost showed up as a stratum 3 time server with a tiny time offset.

## Challenge 29: SMTP Enumeration via Nmap
![Challenge 29](Screenshot%202026-12-17%20183143.png)

**Command Executed:** `nmap -p25 --script smtp-enum-users 10.0.2.15 && nmap -p25 --script smtp-open-relay 10.0.2.15`

**Observed Output:** PORT STATE SERVICE / 25/tcp filtered smtp

**Explanation:** These Nmap scripts check TCP port 25 for mail usernames and open mail relays. Both scans showed port 25 as filtered, meaning a firewall is blocking SMTP traffic on 10.0.2.15.

## Challenge 30: Final CTF Enumeration
![Challenge 30](Screenshot%202026-12-17%20183159.png)

**Command Executed:** `sudo nmap -sC -sV -O 127.0.0.1 && sudo nmap -sC -sV 10.0.2.15`

**Observed Output:** 127.0.0.1: 21/tcp open ftp vsftpd 3.0.5 (999 closed tcp ports) | 10.0.2.15: 21/tcp open ftp vsftpd 3.0.5 (999 filtered tcp ports)

**Explanation:** Using -sC, -sV, and -O runs default scripts, version checks, and OS detection at once. Both 127.0.0.1 and 10.0.2.15 have vsftpd 3.0.5 open on port 21, while all other scanned ports are closed or filtered.
