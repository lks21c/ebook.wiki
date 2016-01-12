# 프로세스
swagger editor -> swagger ui

# 기능
* swagger editor : API 문서 개발 및 테스트, server/client 코드 생성
* swagger ui : API 문서 사이트

# Cross Origin Issue
* 가장 간단한 해결책은 서버에 CORS를 허용하는 Response Header를 추가하는 것이다.

  (회사의 개발기 서버의 경우 무난히 적용가능할듯 하다.)
* https://github.com/swagger-api/swagger-editor/blob/master/docs/cors.md