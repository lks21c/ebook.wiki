# 설치버전
* 2.0기준 설치방법임

# 설치 스크립트
```bash
$ wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.0.0/elasticsearch-2.0.0.tar.gz
$ tar xzvf elasticsearch-2.0.0.tar.gz
$ bin/plugin install mobz/elasticsearch-head
$ bin/plugin install elasticsearch/marvel/latest # => 이것 설치 안됨 해결해야함..
```