# Log Tailing
```bash
find /logdata/domail/ -name  "*log\.`date +%Y%m%d*`" -type f -print | xargs tail -n 0 -f
```

# Go 설치
```bash
sudo apt-get install golang
```

# cannot download, $GOPATH not set
http://stackoverflow.com/questions/20628918/cannot-download-gopath-not-set