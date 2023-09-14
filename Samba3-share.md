# Start
### At Kali as server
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

```bash
sudo smbpasswd -a kali(username for kali)
sudo systemctl start smbd
sudo systemctl start nmbd

mkdir /home/kali/data
chmod -R 777 /home/kali/data
```

### At Windows as client
```
run

\\10.x.x.x\
```

# Shutdown
```bash
sudo systemctl stop smbd nmbd
```