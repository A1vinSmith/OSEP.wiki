Checking the HTB windows Absolute.

***

# ldapsearch
`-Y GSSAPI` to specify Kerberos auth. Also good to install the `libsasl2-modules-gssapi-mit package` with apt to prevent another error. Or install error first then come back later.

```bash
ldapsearch -H ldap://dc.absolute.htb -Y GSSAPI -b "cn=users,dc=absolute,dc=htb" 'user' 'description'
``` 

# CrackMapExec