Welcome to the JinSang wiki!

# Github 사용법

## 용어 설명
| 용어  | 설명 |
| ------------- | ------------- |
| local  | 내 pc상에 있는 (branch들의) 상태  |
| remote  | github 서버상에 있는 (branch 들의) 상태  | 
| checkout | 현재 local 브랜치를 변경 |
| fetch | remote branch의 상태를 확인 (branch 상태가 변경되는 것은 아님) |
| push  | local branch A를 remote branch A에 업로드 |
| pr  | remote branch A를 remote branch B에 반영, 보통은 devel 브랜치를 main 브랜치에 반영함 |
| pull  | remote branch B를 local branch B에 다운로드 |


## github workflow
### 1. 내가 만든 pr이 반영된 후 해야할 일
 
```bash
# 1) local main branch로 checkout
$ git checkout main

# 2) remote main을 pull
$ git pull origin main
# 또는 origin main은 생략가능
$ git pull

# 3) 새로운 devel branch를 생성과 동시에 checkout
$ git checkout -b new_feature

# 4) (optional) 이전에 pr 했던 branch 제거
$ git branch -D jinsu
```

-> new_feature 브랜치에서 작업 시작~

### 2. 새로운 커밋 생성을 위해 해야할 일
1) `git status`를 사용해서 수정사항을 확인
```bash
$ git status
On branch jinsu_new2
Your branch is up to date with 'origin/jinsu_new2'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Assets/CodeScript/EffectManager.cs

no changes added to commit (use "git add" and/or "git commit -a")
```
git status 결과를 잘 읽어보면 `Assets/CodeScript/EffectManager.cs`가 변경되어있고 아직 `not staged` 상태임을 알 수 있음

2) `git add`를 사용해서 commit에 저장할 변경사항들을 stage 상태로 변경
- commit을 남기기위해서 stage 상태로 변경하려면  
  - 방법 1. `git add Assets/CodeScript/EffectManager.cs`로 파일 하나를 stage
  - 방법 2. `git add -u` 기존에 추적하던 모든 파일을 stage
  - 방법 3. `git add -a` 새로운 파일을 포함해서 모든 파일을 stage

3) `git commit`을 사용해서 stage된 파일들을 commit에 저장
```
git commit -m "feat: 새로운 기능 추가"
```

### 3. 새로운 PR 생성을 위해 해야할 일
1) 새로운 커밋이 추가된 new_feature 브랜치를 업로드
```bash
git push origin new_feature
```

2) github 에서 pr 생성  
직접 github 접속해서 진행
- 아래 스크린샷에서 `Compare & pull request` 클릭
![image](https://github.com/user-attachments/assets/c1abb1d1-3bbb-4d21-9159-991e5811772c)
