# Bypass execution policy
```cmd
powershell -exec bypass

-enc or ps1
```

* `-ExecutionPolicy` is the abbr of `-exec`
* https://book.hacktricks.xyz/windows-hardening/basic-powershell-for-pentesters

```powershell
PS C:\Users\Offsec> Get-ExecutionPolicy
Bypass
PS C:\Users\Offsec> cd C:\Tools\
PS C:\Tools> Import-Module .\PowerView.ps1
```

# Add RDP Admin
* https://github.com/A1vinSmith/PEN-300/blob/main/18/18.2/README.md#create-another-rdp-admin-is-much-easier
* https://www.tutorialspoint.com/how-to-add-the-user-to-the-local-administrators-group-using-powershell

### Enable RDP if needed (cmd tho)
* https://pureinfotech.com/enable-remote-desktop-command-prompt-windows-10/

# Others
OSEP-Snippets repo provides the process of hollowing which for me, is mainly used together with powershell.