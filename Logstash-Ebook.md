* Official Manual
  * https://www.elastic.co/guide/en/logstash/current/introduction.html
* 설정파일 예제
  ```javascript
  input {
    file {
      path => ["/tmp/muid/*", "/tmp/muid/**/*"]
      codec => plain {
                          charset => "EUC-KR"
      }
    }
  }
  filter {
    grok {
  	match => {
  	"message" => "%{MUID_DATE:date}\s+%{LOGLEVEL:level}\s\W%{JAVACLASS:class}\W\s\w+,MEMBER_ID=%{USERNAME:id},CHANNEL=%{WORD:pocId},IP=%{IP:ip},EXPIRE_USER=%{WORD:expireUser},RESULT_CODE=%{NUMBER:resultCode},ERROR_CODE=%{WORD:errorCode}\W+,ERROR_MESG=%{DATA:errorMsg},MEMBER_KEY=%{WORD:memberKey}"
  }
  }
    date {
      match => [ "date", "YYYY-MM-dd HH:mm:ss,SSS" ]
    }
  if "_grokparsefailure" in [tags] { drop {} }
  }
  output {
        elasticsearch {
                hosts => "127.0.0.1:9200"
                index => "muid-%{+YYYY.MM.dd}"
                workers => 4
        }
        stdout { codec => rubydebug }
  }
  ```  <br />
* 실행방법
  ```bash
  bin/logstash -f /extended/es/sample/logstash-simple.conf
  ```
* Input Plugin
  * File Input Plugin
    * https://www.elastic.co/guide/en/logstash/current/plugins-inputs-file.html
    * 최적화 내용
      * 재귀 디렉토리 지원
      * 로그파일 인코딩 EUC-KR 지원  <br />
      ```javascript
      input {
        file {
          path => ["/tmp/muid/*", "/tmp/muid/**/*"]
          codec => plain {
                              charset => "EUC-KR"
          }
        }
      }
      ```
* Filter Plugin
  * Grok
    * [Grok 로그패턴 생성기](http://grokdebug.herokuapp.com/)
    * [Oniguruma 정규표현식](https://github.com/kkos/oniguruma/blob/master/doc/RE)
    * [Grok 패턴](https://github.com/logstash-plugins/logstash-patterns-core/tree/master/patterns)
    * Custom Pattern 등록하기
      1. patterns 디렉토리 생성
      2. 아래의 형태로 패턴 지정  <br />
        ```javascript
        filter {
          grok {
            patterns_dir => "./patterns"
            match => { "message" => "%{SYSLOGBASE} %{POSTFIX_QUEUEID:queue_id}: %{GREEDYDATA:syslog_message}" }
          }
        }
        ```
      3. 아래의 형태로 패턴사용

        ```javascript
        filter {
            grok {
          	match => {
          	   "date" => "%{MUID_DATE:date}"
            }
          }
        }
        ```
 * Date Plugin
   * 하단의 match 패턴은 [JODA TIME](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html)을 이용함  <br />
      ```javascript
      filter {
        date {
          match => [ "date", "YYYY-MM-dd HH:mm:ss,SSS" ]
        }
      }
      ```
* Output Plugin
  * Elastic Search Plugin
    * https://www.elastic.co/guide/en/logstash/current/plugins-outputs-elasticsearch.html
    * 최적화 내용
      * index명 변경
      * 워커 쓰레드수 변경
      ```
  output {
        elasticsearch {
                hosts => "127.0.0.1:9200"
                index => "muid-%{+YYYY.MM.dd}"
                workers => 4
        }
        stdout { codec => rubydebug }
  }
      ```
  * Std Plugin
    * 디버깅에 용이함 <br />
      ```
stdout { codec => rubydebug }
      ```
* Reference
  * http://www.slideshare.net/renzotoma39/scaling-an-elk-stack-at-bolcom-39412550
  * http://www.slideshare.net/AmazeeAG/2014-0422-loggingwithlogstashbastianwidmercampusbern
