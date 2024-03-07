* https://medium.com/r3d-buck3t/domain-escalation-with-token-impersonation-bc577db55a0f
* https://xedex.gitbook.io/internalpentest/internal-pentest/active-directory/post-compromise-attacks/token-impersonation
* https://juggernaut-sec.com/lateral-movement-token-impersonation/
* https://hunter2.gitbook.io/darthsidious/privilege-escalation/token-impersonation

```bash msf
load incognito
list_tokens -u
```

`ps & migrate` if needed