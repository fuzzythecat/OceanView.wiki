# 개발을 시작할 때

##1. 소스코드를 받습니다
```bash
git clone https://github.com/fuzzythecat/OceanView.git
cd AwesomeTitle
```
깃의 기본 설정입니다. 아래의 명령을 한번도 쳐 본 기억이 없다면, (새 컴퓨터에서 작업을 하신다면,) 아래의 명령을 쳐주세요.
```bash
git config --global user.name "자신의 이름을 영어로"
git config --global user.email "자신의 Github이메일"
git config --global core.editor vim
```

##2. leJOS 개발환경을 설치합니다
이 부분은 eclass에 올라온 공지사항을 따라주세요!

# 개발하는 법
## 1. 개발하고 싶은 일감을 이슈에 적습니다.
### [무엇을 개발해야 될지 모르겠다면! (쉬울 이슈 리스트)](https://github.com/minhoryang/AwesomeTitle/issues?q=is%3Aissue+is%3Aopen+label%3A%22%EB%A7%A1%EC%9D%80+%EA%B0%9C%EB%B0%9C%EC%9E%90%EA%B0%80+%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4%21%22+label%3A%22%EC%89%AC%EC%9A%B8+%EC%9D%B4%EC%8A%88%3F%22)
## 2. 자신이 가지고 있는 코드를 최신 코드로 업데이트 합니다.
```bash
git checkout master
git pull origin master
```

(기존에 작업하고 있던 코드가 있을 경우, 업데이트에서 에러가 날 수 있습니다. 깨끗한 상태로 만드시고 진행해주세요.)

```bash
git checkout -- . 
```


## 3. 작업할 브랜치를 만듭니다.
```bash
git branch issue_no_10
git checkout issue_no_10
```

## 4. 브랜치에 개발을 진행합니다.

### 4-1. 커밋을 하기 전에, 개발을 끝내기 전에, 잘 돌아가는지 확인해봅시다!
### 4-2. 혹시 다른 개발자에게 알려야 할 일이 있을 경우, README.md를 수정합시다.
mac에서는 macdown프로그램을 추천합니다.

## 5. 커밋메세지에 자신이 작업한 Issue의 번호와 이름을 기록합니다.
```bash
git add 작업한 파일들
git commit -m "Issue #10, '오늘 하루도 수고하셨습니다.'라고 추가하고싶습니다."
git push origin issue_no_10
```

## 6. 조원을 괴롭힙니다.
Issue에 조원을 소환한 후, 코드리뷰를 받습니다.


## 7. 완료 후 master 브랜치에 머지를 합니다.
```bash
git checkout master
git merge issue_no_10
git push origin master
```
이 때 문제가 일어날 수 있으니 주의합시다!

