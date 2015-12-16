# 환경설정 경로 바꾸기
  * IDE_HOME\bin\idea.properties에서 2개 프로퍼티 바꿔주면 됨

    ```
    idea.config.path=/extended/idea-IU-141.1010.3/.IntelliJIdea/config
    idea.system.path=/extended/idea-IU-141.1010.3/.IntelliJIdea/system
    ``` 
  * 참고링크 : https://intellij-support.jetbrains.com/hc/en-us/articles/206827407-Changing-IDE-default-directories-used-for-config-plugins-and-caches-storage

# Plugin 설치
 * presentation Assistant
 * Eclipse Formatter

# 최적화
 * tab 없애기 -> 인텔리J는 키보드에 최적화 되어 있는 툴
 * 모든 탭 숨기기 -> shift + ctrl + F12
 * 탭 크기 조절 -> alt + 1 -> shift + ctrl + Left
 * 코드 한줄 위아래로 이동 -> shift + ctrl + Up, Down
 * ctrl + x는 커서 지정 없이도 가능
 * ctrl + shift + v -> 저장된 클립보드 리스트 출력
 * 줄 삭제 -> ctrl + y
 * 줄 복제 -> ctrl + d
 * language injection -> 따옴표 사이에서 alt + enter 입력 -> 정규표현식 입력 및 테스트 가능
```java
String a = "";
```
 * smart 자동완성 -> ctrl + shift + space
 * statement 자동완성 -> ctrl + shift + enter -> 세미콜론, if문등이 가능
 * 파라미터 정보 -> ctrl + p
 * 단어 추측 완성 -> alt + /
 * 객체 자동완성중에 notnull 항목을 선택하면 null 체크문의 자동으로 생성됨
 * ctrl + shift + a -> 액션 찾기
 * help -> productive guid
 * help -> default keymap reference
 * help -> tip of the day