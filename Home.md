
__nmap__  - used for host discovery on local network
* nmap  -sn [ip network] » Host discovery ping scan
* nmap -sT [target host] » TCP connect scan
* nmap -sS [target host] » TCP SYN scan
* nmap -sU [target host] » UDP port scan
* nmap -sV [target IP address] » port scan with service detection
* nmap -sV -O [target IP address] » port scan with service and OS detection
* nmap -A [target IP address] » aggressive scan
* nmap -p 1-100 [target host] » scanning port ranges
* nmap -sU -sS -p U:137-139,T:137-139,445 [target host] 
* nmap --script=[scriptname] [target host] » executes scripts
* nmap -vv -Pn --script [key words] [target ip] - scans target for vulnerabilities based on key words

__For SMB exploits (ports 135, 139, 445):__
*  enum4linux [target host] » Enumeration
*  nmap -vv -Pn --script smb-vuln* [target ip] » returns known vulnerabilities with system
*  Search metasploit for scripts for those vulnerabilities
*  Add payloads » use show payloads in metasploit, reverse tcp shell is most reliable
