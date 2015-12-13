# Working Copy 롤백하기
```bash
$ svn merge -r 제일마지막리비전:롤백되고자하는리비전 .
```

예를 들어 아래와 같은 svn history가 있다면 아래와 같은 명령어 입력 시
1 버전으로 working copy가 돌아간다. 즉 2~3번 수정사항이 날아간다.
```
$ svn merge -r 3:1 .
```

[Svn History]

3 최신 리비전

2 수정 사항

1 초기버전
