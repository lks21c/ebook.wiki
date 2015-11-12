# Log Tailing
```bash
find /logdata/domail/ -name  "*log\.`date +%Y%m%d*`" -type f -print | xargs tail -n 0 -f
```