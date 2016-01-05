## Git ID/PW 저장해놓고 PUSH 하기
```bash
$ git config credential.helper store
```

## Github fork repository, upstream 설정
https://help.github.com/articles/configuring-a-remote-for-a-fork/
```
$ git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
```

## Github, sync repo
https://help.github.com/articles/syncing-a-fork/
```
$ git fetch upstream
$ git merge upstream/master
```

## Github, create remote branch
```
$ git push origin branch_name
```