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