More like GUI vs command line. They're both fine.

```bash
rdesktop 192.168.x.x -d domain -u user -p password -g 100% -x 0x80
```

### Prefer
I'd go with `rdesktop` since the `-d domain` parameter has better handler than Remmina. Sometimes, Remmina won't work with the short version domain but have to go with `domain.example01.com`.