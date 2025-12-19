# git 기초 Quiz
1. git의 사전적 정의는 "(중앙) 버전 관리 프로그램"이다.
    - 답 : x
    - 이유 : git은 분산 버전 관리 프로그램이다
      - 중앙집권 : 중앙 서버 컴퓨터에 버전이 모여 있는 형태
      - 분산 : 중앙 서버 / 각각의 컴퓨터 모두에 버전이 있는 상태
  
  
2. git의 3공간은 working directory, staging area, repository 이다.
    - 답 : o
    - 이유 : commit들이 담겨 있는 공간인 repository(.git/)가 있다.
3. github 에 버전을 저장하기 위해 git commit 명령어를 쓴다.
    - 답 : x
    - 이유 : github는 버전 관리 호스팅 서비스
    - git commit은 **변경사항의 기록**을 남기는 역할 (저장하는 것이 아님)
  
4. git log 를 통해 버전 기록들의 목록을 확인할 수 있다.
   - 답 : o
   - 이유 : commited 된 이전 버전들을 확인 가능하다
   - 변경사항의 내역은 육하원칙에 따라 정리되어 있기 때문에,
   - 보편적으로 `git log --oneline` 옵션을 함께 사용
5. 버전을 기록하는 프로세스는 git add -> git commit 이다.
   - 답 : o
   - 이유 : add로 staging area에 올리고 commit으로 repository에 기록한다.
6. 변경사항은 6하원칙에 따라 직접 남겨야 한다.
    - 답 : x
    - 이유 : "왜"에 해당하는 메시지만 남겨주면 나머지는 git이 자동으로 저장해준다.