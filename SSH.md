```bash victim
pwd
/root
mkdir .ssh
ssh-keygen -q -t rsa -N '' -C 'pam'
Enter file in which to save the key (/root/.ssh/id_rsa): 
ls .ssh
id_rsa
id_rsa.pub
cp .ssh/id_rsa.pub .ssh/authorized_keys
chmod 600 .ssh/authorized_keys 
```

```bash kali
touch id_rsa
chmod 600 id_rsa
export IP=192.168.180.164
ssh -i id_rsa root@$IP
```

# Tunneling
I sense it's better to use ligolo-ng first then port-forwarding if needed.

* https://github.com/A1vinSmith/OSCP-PWK/wiki/SSH-&-Chisel-&-Pivoting

# Spying
Spying on ssh password using `strace`. 
* https://medium.com/@deboj88/spaying-on-ssh-password-using-strace-7465ede0a5cc