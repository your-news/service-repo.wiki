
> ## issue, pull requests, Projects, Wiki 활용

## branch 전략: git flow
![Untitled](https://user-images.githubusercontent.com/61692282/188093154-8c50b6b4-1c75-4ef8-a439-37525e6b70d7.png)
- main > develop > feature/#<issueNumber>-작업키워드(단어별 `_` 구분)
- branch name 은 소문자로 작성
- feature#12**-**google_login_make_sample_test_mola ← 이런 느낌으로 하면 될 것 같습니다.
- 이슈와 PR은 상세히 작성하며 **양심을 걸고** 꼼꼼하게 작성하도록 한다.
- [참고: github branch naming convention](https://codingsight.com/git-branching-naming-convention-best-practices/)

## 커밋 컨벤션
- 커밋은 기능의 작은 단위로 커밋한다.
```
feat: #3 게시판 작성
부연 설명이 필요한 경우 커밋 내용 포함
커밋의 what과 why를 설명
````
- [참고: git-커밋-컨벤션-설정하기](https://velog.io/@shin6403/Git-git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

- feat, fix, refactoring 등 커밋 컨벤션에 따라서 작성한다. 
- #3 과 같이 작성한 이슈 번호를 작성한다. 이슈와 연결됨.
  - [참고: 협업을-위한-깃허브-이슈-작성하기](https://velog.io/@junh0328/%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B9%83%ED%97%88%EB%B8%8C-%EC%9D%B4%EC%8A%88-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
- 해야할 일을 하나의 단위로 완료 했다면 커밋했던 것들을 모아서 푸시한다.
- 커밋 후에 Pull Request 를 요청한다.

## PR
- PR의 제목은 전체 커밋을 포함할 수 있는 제목을 작성한다.
- PR의 내용은 코드의 이유 등과 같이 팀원분들이 본인의 코드를 좀 더 쉽게, 빠르게 이해할 수 있도록 작성 
- 기존의 코드를 변경했다면 팀원분들이 납득할만한 이유를 공유한다.


## 코드리뷰 컨벤션
1. **왜 개선이 필요한지 이유를 충분한 설명해 주세요.**
2. **답을 알려주기보다는 스스로 고민하고 개선 방법을 선택할 수 있게 해주세요.**
3. **코드를 클린 하게 유지하고, 일관되게 구현하도록 안내해 주세요.**
4. **리뷰 과정이 숙제검사가 아닌 학습과정으로 느낄 수 있게 리뷰해 주세요.**
5. **리뷰를 위한 리뷰를 하지 마세요. 피드백 할 게 없으면 칭찬해 주세요.**
- [참고: 효과적인 코드리뷰를 위한 리뷰어의 자세](https://tech.kakao.com/2022/03/17/2022-newkrew-onboarding-codereview/)