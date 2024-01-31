# Start
### At Kali as server
```bash
sudo apt install samba
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.old
sudo nano /etc/samba/smb.conf
```

##### Standard approach
```conf
[visualstudio]
 path = /home/kali/data
 browseable = yes
 read only = no
```

##### Guest approach, mainly for nc.exe
```conf
[Public]
	path = /home/alvin/Public
	writable = no
	guest ok = yes
	guest only = yes
	read only = yes
	create mode = 0777
	directory mode = 077
	force user = <user>
```

##### Start the service after set up conf
```bash
sudo smbpasswd -a kali(password for the active user, default is kali)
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