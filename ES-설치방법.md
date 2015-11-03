# 설치버전
* 2.0기준 설치방법임
* 1.x 버전은 [여기](http://socurites.com:8088/melon-helloes-0.0.1-SNAPSHOT/developer/install) 잘나와 있음

# 설치 스크립트
```bash
$ wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.0.0/elasticsearch-2.0.0.tar.gz
$ tar xzvf elasticsearch-2.0.0.tar.gz
$ bin/plugin install mobz/elasticsearch-head
```

# Marvel 설치방법
https://www.elastic.co/downloads/marvel
```bash
$ bin/plugin install license
$ bin/plugin install marvel-agent
$ bin/kibana plugin --install elasticsearch/marvel/latest #kibana 사용시
```
http://localhost:5601/app/marvel 접속