# 환경설정 경로 바꾸기
  * 아래의 환경설정 변수를 설정해주면 됨

    ```
    export GRADLE_USER_HOME=/extended/gradle
    ``` 
  * 참고링크 : http://stackoverflow.com/questions/12016681/how-to-change-gradle-download-location

# gradle build without test
```
gradle build -x test
```