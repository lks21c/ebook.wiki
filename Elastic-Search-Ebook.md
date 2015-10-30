# Logstash
* Official Manual
  * https://www.elastic.co/guide/en/logstash/current/introduction.html
* 설정파일 예제

      ```bash
        input {
          file {
            path => "/tmp/muid/*"
          }
        }
        filter {
          grok {
            match => { "message" => "%{YEAR}-%{MONTHNUM}-%{MONTHDAY}\s%{HOUR}:?%{MINUTE}(?::?%{SECOND})\s+%{LOGLEVEL:level}\s\W%{JAVACLASS:class}\W\s\w+,MEMBER_ID=%{USERNAME:id},CHANNEL=%{WORD:pocId},IP=%{IP:ip},EXPIRE_USER=%{WORD:expireUser},RESULT_CODE=%{NUMBER:resultCode},ERROR_CODE=%{WORD:errorCode}\W+,ERROR_MESG=%{DATA:errorMsg},MEMBER_KEY=%{WORD:memberKey}" }
          }
        }
        output {
          elasticsearch { host => "localhost:9200" }
        }
      ```
* 실행방법

  ```bash
  bin/logstash -f /extended/es/sample/logstash-simple.conf
  ```
* Plugin
  * Grok
    * [Grok 로그패턴 생성기](http://grokdebug.herokuapp.com/)
    * [Oniguruma 정규표현식](https://github.com/kkos/oniguruma/blob/master/doc/RE)
* Reference
  * http://www.slideshare.net/renzotoma39/scaling-an-elk-stack-at-bolcom-39412550
  * http://www.slideshare.net/AmazeeAG/2014-0422-loggingwithlogstashbastianwidmercampusbern

# Kibana

# Head
* 설치방법

```bash
enable cors by add http.cors.enabled: true in elasticsearch configuration
git clone git://github.com/mobz/elasticsearch-head.git
cd elasticsearch-head
npm install
grunt server
```
[Grunt 설치법 참고](https://github.com/lks21c/ebook/wiki/Npm-Ebook)
* [HEAD 로컬실행](http://localhost:9100)

# Elastic Search
  * [ES 데몬 실행방법](ES-데몬-실행방법)
  * [Sense 로컬실행](http://localhost:9200/_plugin/marvel/sense/index.html)