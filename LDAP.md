Checking the HTB windows Absolute.
OR OSCP WIKI https://github.com/A1vinSmith/OSCP-PWK/wiki/LDAP

***

# ldapsearch
`-Y GSSAPI` to specify Kerberos auth. Also good to install the `libsasl2-modules-gssapi-mit package` with apt to prevent another error. Or install error first then come back later.

```bash
ldapsearch -H ldap://dc.absolute.htb -Y GSSAPI -b "cn=users,dc=absolute,dc=htb" 'user' 'description'
``` 

```bash
ldapsearch -H ldap://support.htb -x -b "dc=support,dc=htb" -D "support\ldap" -w 'nvEfEK16^1aM4$e7AclUf8x$tRWxPWO1%lmz'
```

# CrackMapExec
```bash
crackmapexec ldap $IP -u d.klay -p 'Darkmoonsky248girl' -k --users
faketime '2023-11-20 19:16:00' crackmapexec smb $IP -u svc_smb -p 'AbsoluteSMBService123!' -k
```