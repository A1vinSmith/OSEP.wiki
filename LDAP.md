Checking the HTB windows Absolute.

***

# ldapsearch
`-Y GSSAPI` to specify Kerberos auth. Also good to install the `libsasl2-modules-gssapi-mit package` with apt to prevent another error. Or install error first then come back later.

```bash
ldapsearch -H ldap://dc.absolute.htb -Y GSSAPI -b "cn=users,dc=absolute,dc=htb" 'user' 'description'
``` 

# CrackMapExec
```bash
crackmapexec ldap $IP -u d.klay -p 'Darkmoonsky248girl' -k --users
faketime '2023-11-20 19:16:00' crackmapexec smb $IP -u svc_smb -p 'AbsoluteSMBService123!' -k
```