# Scan
```bash
export IP=192.168.x.x

rustscan -a $IP

Open 192.168.x.x:53
Open 192.168.x.x:88
Open 192.168.x.x:135
Open 192.168.x.x:139
Open 192.168.x.x:389
Open 192.168.x.x:445
etc

awk -F: '{print $2}' rustscan.txt | paste -sd ","

nmap -p 53,88,135,139,389,445 -sC -sV $IP
```