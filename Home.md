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

### 2. 새로운 pr 생성을 위해 해야할 일

1) new_feature 브랜치를 업로드
```bash
git push origin new_feature
```

2) github 에서 pr 생성  
직접 github 접속해서 진행
- 아래 스크린샷에서 `Compare & pull request` 클릭
![image](https://github.com/user-attachments/assets/c1abb1d1-3bbb-4d21-9159-991e5811772c)
