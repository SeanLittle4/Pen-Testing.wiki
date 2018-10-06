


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
![](/Users/seanlittle/Desktop/Screen Shot 2018-10-05 at 2.35.26 PM.png)