# TIL

> 2025년 12월 17일 수요일

## Why Git & Github?
![Git 로고](https://user-images.githubusercontent.com/49775540/168756716-68f9aebb-380f-4897-8141-78d8403f6113.png)

### Git
분산 버전 관리 프로그램
백업, 복구, 협업을 위해 사용

[Git 공식문서](https://git-scm.com/book/ko/v2)


### Github
Git을 사용하는 프로젝트의 협업을 위한 웹호스팅 서비스
포트폴리오를 자랑할 수 있는 공간
1일 1커밋 하기

[이동욱님 Github 계정](https://github.com/jojoldu)


## CLI
CLI (Command Line Interface, 커맨드 라인 인터페이스)는 터미널을 통해 사용자와 컴퓨터가 상호 작용하는 방식을 뜻한다.

### 터미널 명령어 정리
| 명령어 |              설명               |
| :----: | :-----------------------------: |
| mkdir  |            폴더 생성            |
| touch  |            파일 생성            |
|   ls   |   현재 폴더의 파일 목록 출력    |
|   cd   |        다른 폴더로 이동         |
|   rm   | 파일 삭제 / 폴더 삭제 (-r 옵션) |


### 예시
``` bash
$ mkdir test

$ touch a.txt

$ ls
$ ls -a

$ cd ..
$ cd test

$ rm a.txt
$ rm -r test
```

## Visual Studio Code
> Visual Studio Code (비주얼 스튜디오 코드)는 마이크로소프트에서 개발한 텍스트 에디터의 한 종류이다.

### 장점
- Windows, Mac, Linux 운영체제를 모두 지원한다.
- 기존 개발 도구보다 빠르고 가볍다.
- Extension을 통해 다양한 기능을 설치할 수 있어서, 무한한 확장성을 가진다.
- 무료로 사용 가능하다.

### Git Bash 연동하기
1. 터미널을 연다. (Ctrl + `)

2. 화살표를 누르고 Select Default Profile을 클릭한다.

3. Git Bash를 선택한다.
4. 휴지통을 눌러서 터미널을 종료하고, 재시작한다.

   - 휴지통은 Kill Terminal 로써, 터미널 자체를 아예 종료한다.

   - 닫기는 Close Terminal 로써, 터미널을 종료하지 않고 창만 보이지 않게 만든다.

5. 기본 터미널이 Git Bash로 열리는지 확인한다.

## Markdown
> Markdown (마크다운)은 일반 텍스트 기반의 경량 Markup (마크업) 언어이다.

### Markup (마크업) 이란?

- 마크(Mark)로 둘러싸인 언어를 뜻한다. 마크란 글의 역할을 지정하는 표시이다.
- HTML도 마크업 언어인데, 글에 제목의 역할을 부여할 때 `<h1>제목1</h1>` 과 같이 작성한다.

### 마크다운의 장점과 단점
1. 장점    
   - 문법이 직관적이고 쉽다.
   - 지원 가능한 플랫폼과 프로그램이 다양하다.

2. 단점   
   - 표준이 없어서 사용자마다 문법이 상이하다.
   - 모든 HTML의 기능을 대신하지는 못한다.



### 주의사항    
- 마크다운의 본질은 글에 역할을 부여하는 것이다.

- 반드시 역할에 맞는 마크다운 문법을 작성한다. 글씨를 키우고 싶다고 해서 본문에 제목의 역할을 부여하면 안된다.


### 참고 자료
- [Markdown Guide](https://www.markdownguide.org/basic-syntax/)

- [마크다운 문법 정리](https://gist.github.com/ihoneymon/652be052a0727ad59601
)

## Git 기초
### 1. Git 초기 설정
> 최초 한 번만 설정합니다. 매번 Git을 사용할 때마다 설정할 필요가 없습니다.
> 
1. 누가 커밋 기록을 남겼는지 확인할 수 있도록 이름과 이메일을 설정합니다.
   작성자를 수정하고 싶을 때에는 이름, 메일 주소만 다르게 하여 동일하게 입력합니다.
```bash
$ git config --global user.name "이름"
$ git config --global user.email "메일 주소"
$ git config --global init.defaultBranch main
```

2. 작성자가 올바르게 설정되었는지 확인 가능합니다.
 ```bash
$ git config --global -l

또는

$ git config --global --list
```

### 2. Git 기본 명령어
**한 눈에 보는 명령어**
![Git과 Github 구조](https://img.notionusercontent.com/s3/prod-files-secure%2Ff2678325-6f7b-4a25-b188-86c42030d6d5%2Fc86c667a-616f-45b6-892e-15da6a3c494e%2FUntitled.png/size/?exp=1766046767&sig=_qHvtEh1h6sDLu-6kqubXj2I1Xx_PHhnh8vNi8isKT0&id=2cb611ac-3a00-80e9-bdf6-cfe94d27be85&table=block&userId=d68ac33f-19be-45e9-b502-de4ede91b0cb)

log 창을 종료할 때는 'q'를 누르면 된다


## Github
### Github에 업로드 절차
1. Github에서 원격 저장소 생성
2. 로컬 저장소와 원격 저장소 연결
3. 원격 저장소에 업로드
   
### 각 절차별 명령어
1. Github에서 원격 저장소 생성
![](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2Ff2678325-6f7b-4a25-b188-86c42030d6d5%2F55e28914-796f-487f-9ce1-972cf15cc1d1%2F%25EA%25B7%25B8%25EB%25A6%25BC3.png%3FspaceId%3Df2678325-6f7b-4a25-b188-86c42030d6d5?table=block&id=2cb611ac-3a00-80c1-b4f8-e1700de6cb3c&cache=v2)

화면 오른쪽 상단 더하기(+) 버튼을 누르고 New repository를 클릭합니다.

![](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2Ff2678325-6f7b-4a25-b188-86c42030d6d5%2F40d4c341-35df-4cf7-8586-83afe060d56c%2F%25EA%25B7%25B8%25EB%25A6%25BC4.png%3FspaceId%3Df2678325-6f7b-4a25-b188-86c42030d6d5?table=block&id=2cb611ac-3a00-800c-b964-ffc0d0aa78fa&cache=v2)
저장소의 이름, 설명, 공개 여부를 선택하고 Create repository를 클릭합니다. (체크 박스는 건드리지 않습니다!)

2. 로컬 저장소와 원격 저장소 연결
![](https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2Ff2678325-6f7b-4a25-b188-86c42030d6d5%2F798d21e0-9c40-4995-b5ed-fc77b9e75bb1%2F%25EA%25B7%25B8%25EB%25A6%25BC5.png%3FspaceId%3Df2678325-6f7b-4a25-b188-86c42030d6d5?table=block&id=2cb611ac-3a00-8010-915d-e1299e768c30&cache=v2)
원격 저장소가 잘 생성되었는지 확인 후, 저장소의 주소를 복사합니다.

- git init을 통해 TIL 폴더를 로컬 저장소로 만들어줍니다.
```bash
kyle@KYLE MINGW64 ~/TIL
$ git init
Initialized empty Git repository in C:/Users/kyle/TIL/.git/
```
- git remote
  - 등록 : git remote add
  - 조회 : git remote -v
  - 삭제 : git remote rm

3. 원격 저장소에 업로드
> 파일을 업로드하는 것이 아니라 커밋을 업로드 하는 것

- git push
  - ``git push <저장소 이름> <브랜치 이름>`` 형식으로 작성합니다.

  - ``-u`` 옵션을 사용하면, 두 번째 커밋부터는 ``저장소 이름, 브랜치 이름``을 생략 가능합니다.

