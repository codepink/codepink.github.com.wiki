### git 기본 기능
```git
git add . // git add [파일명]
git commit -m "메세지"
git pull
git push
```
### log 확인
```
git reflog
git log
```

### branch
```git
git branch
git checkout [브랜치명]
git checkout -t origin/[remote 브랜치명]
git checkout -b [삭제된 브랜치명] HEAD@{?}
```