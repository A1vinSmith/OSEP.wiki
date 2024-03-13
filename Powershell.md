# Bypass execution policy
```cmd
powershell -exec bypass
```

```powershell
PS C:\Users\Offsec> Get-ExecutionPolicy
Bypass
PS C:\Users\Offsec> cd C:\Tools\
PS C:\Tools> Import-Module .\PowerView.ps1
```

# Add RDP Admin
* https://github.com/A1vinSmith/PEN-300/blob/main/18/18.2/README.md#create-another-rdp-admin-is-much-easier
* https://www.tutorialspoint.com/how-to-add-the-user-to-the-local-administrators-group-using-powershell