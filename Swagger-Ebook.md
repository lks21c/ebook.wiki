# 프로세스
swagger editor -> swagger ui

# 기능
* swagger editor : API 문서 개발 및 테스트, server/client 코드 생성
* swagger ui : API 문서 사이트

# Cross Origin Issue
* 가장 간단한 해결책은 서버에 CORS를 허용하는 Response Header를 추가하는 것이다.

  (회사의 개발기 서버의 경우 무난히 적용가능할듯 하다.)
* https://github.com/swagger-api/swagger-editor/blob/master/docs/cors.md

# Sample Swagger YAML
```yaml
swagger: '2.0'
info:
  title: Test API
  description: Test Api description
  version: 2016.1.12
host: lks21c.blogspot.com
schemes:
  - http
produces:
  - application/json
paths:
  /info.json:
    get:
      summary: summary
      description: |
        description
      parameters:
        - name: Cookie
          in: header
          type: string
          required: true
          description: "Cookie"
          default: "Cookie"
        - name: User-Agent
          in: header
          type: string
          description: "User Agent"
          required: true
          default: "UA"
        - name: v
          in: query
          description: "Protocol Version"
          required: true
          type: string
          default: "4.0"
        - name: key
          in: query
          description: "key"
          required: true
          type: string
          default: "defaultKey"
        - name: type
          in: query
          description: "type"
          required: true
          type: number
          format: int
          default: 1
        - name: uid
          in: query
          description: "uid"
          required: true
          type: number
          format: int
          default: 4016085
      tags:
        - Tag1
      responses:
        '200':
          description: An array of products
          schema:
            type: array
            items:
              $ref: '#/definitions/response'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
definitions:
  response:
    type: object
    properties:
      INFO:
        type: object
        properties:
          KEY1:
            type: string
          KEY2:
            type: string
          ARR:
            type: array
            items:
              properties:
                ARRKEY1:
                  type: string
                ARRKEY2:
                  type: string
      RESULT:
        type: string
  Error:
    type: object
    properties:
      code:
        type: integer
        format: int32
      message:
        type: string
      fields:
        type: string
```

# Sample Server using Spring Boot
로컬에서 띄운다면 아래와 같이 접근 가능
```
swagger-editor : http://localhost:7979/index.html
swagger-ui : http://localhost:7979/swagger-ui/index.html
```

# 단점
swagger-editor, swagger-ui에서 Ajax 방식으로 Rest API를 호출하여 헤더값 변경이 불가능함