```bash
sudo apt install samba
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.old
sudo nano /etc/samba/smb.conf
```

```conf
[visualstudio]
 path = /home/kali/data
 browseable = yes
 read only = no
```