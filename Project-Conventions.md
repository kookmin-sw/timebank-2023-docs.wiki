 이 문서에서는 2023 국민대학교 시간은행 프로젝트와 관련된 모든 저장소에 대한 공통 규칙을 설명합니다.

## Commit

### 커밋 메세지 기본 규칙
- 커밋 제목과 본문은 빈 행으로 구분한다.
- 제목은 50글자 이내로 작성한다.
- 제목의 첫 글자는 대문자로 작성한다.
- 제목 끝에는 마침표를 포함하지 않는다.

### 기본 커밋 메세지 구조
```
태그: 제목 // Header

본문 // Body

바닥글 // Footer
```
Header는 필수적으로 작성하며 커밋에 대한 간결한 설명을 포함한다. <br>
태그는 각 커밋의 성격을 나타내며 아래 중 하나에 포함되어야 한다.

> 한 커밋이 여러 개의 태그를 포함하는 경우에는 가장 큰 단위의 태그를 사용한다.


|태그 이름|설명|
|--------|----|
|Feat|새로운 기능을 추가|
|Fix|버그 수정|
|Design|User Interface 디자인 변경(CSS 등)|
|Refactor|코드 리팩토링|
|Style|코드 포매팅 변경|
|Docs|문서 수정|
|Test|테스트 관련 코드 추가|
|Chore|빌드 업부, 패키지 매니저 관련 수정|
|Rename|파일, 디렉토리 명칭 수정 및 이동 작업|
|Remove|파일 삭제 작업|


Body는 커밋에 대한 상세한 내용을 포함하며 Header에서 충분히 표현한 경우에는 생략한다.

Footer는 관련 Issue, PR과 같은 참조 정보들을 추가하는 용도로 사용하며 생략 가능하다.


### 작성 예시

```bash
git commit -m "Fix: `iOS`에서 로그인 미동작 오류 수정

- iOS 환경에서 토큰 미발급 현상으로 인하여 로그인 기능이 동작하지 않던 오류 수정

resolves: #13
"
```
---
## Issue

### 이슈 기본 규칙
- GitHub 이슈는 하나의 작업(task) 단위로 설정한다.
- 모든 이슈는 [시간은행 GitHub Projects](https://github.com/orgs/kookmin-sw/projects/29/views/1)에 등록 되어있어야 한다.
- 이슈의 용도는 아이디어 공유, 피드백, 태스크, 버그 관리 등에 사용한다.

### 이슈 템플릿

- 2023 국민대학교 시간은행 프로젝트의 이슈 템플릿은 Feature Request, Bug Report 두 가지 유형의 이슈를 다룬다. <br/>
- 필요와 협의에 따라 추가적으로 이슈 템플릿을 확장 할 수 있다.
- 2023 국민대학교 시간은행 프로젝트 관련 저장소들은 아래 템플릿 양식을 공통으로 적용한다.

**Feature Request(기능 요청)**
```markdown
---
name: "Feature request (기능 요청)"
about: 프로젝트에 필요한 기능에 대한 아이디어를 제시합니다.
title: ''
labels: enhancement
assignees: ''

---

**Main idea**
추가하거나 개선하고자 하는 사항에 대하여 설명해주세요.

**Alternative ideas**
Main idea에 대한 대안 아이디어나 방향이 있는 경우에 설명해주세요.

**Anything else?**
기능 요청에 대한 부가 설명이 필요한 경우에 작성해주세요.
```


**Bug Report(버그 보고)**
```markdown
---
name: "Bug report (버그 보고)"
about: 프로젝트 진행 과정에서 발생한 버그를 보고합니다.
title: ''
labels: bug
assignees: ''

---

**Describe the bug**
버그(문제 상황)에 대한 설명을 간결하게 작성해주세요.
(문제 상황 이해를 돕기 이한 스크린샷 및 영상 첨부도 가능합니다.)

**To Reproduce**
문제 상황을 재현하는 방법에 대하여 작성해주세요.
Ex)
1. `Start iOS Simulator` 버튼을 클릭한다.
2. `Home` 페이지로 이동하여...

**Anything else?**
기능 요청에 대한 부가 설명이 필요한 경우에 작성해주세요.
```

각 저장소의 루트 디렉토리에 `.github/ISSUE_TEMPLATE` 디렉토리를 생성한 뒤, `.md` 확장자 파일로 템플릿을 등록하여 적용할 수 있다.

GitHub.com에서 이슈 템플릿을 생성하고자 하는 저장소에 들어가서 "Settings" 탭에서 직접 추가할 수도 있다([Creating issue template](https://docs.github.com/ko/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository#creating-issue-forms)).

---

## Pull Request

### PR 기본 규칙
- PR 제목은 "타입: 제목"의 형태로 작성하며 작업 단위인 하위 이슈와 동일한 타입을 갖도록 한다.
- 작업이 진행 중인 PR은 `draft` 상태로 변경하며 작업이 완료된 경우, 리뷰어를 지정한 뒤 `open` 상태로 변경한다.
- PR이 리뷰 중인 경우 하위 이슈들의 상태를 [국민대학교 시간은행 프로젝트](https://github.com/orgs/kookmin-sw/projects/29/views/5) 상에서 "👀리뷰중"으로 변경한다.

### PR 템플릿
```
### Description

변경 사항에 대한 요약과 어떤 문제가 해결되었는지 설명에 포함해주세요. 또한 PR의 관련 동기와 맥락에 대한 설명도 설명해주세요.

Fixes # (issue)

### Type of change

해당 PR이 만족하는 유형을 모두 체크해주세요.

- [ ] 버그 수정
- [ ] 새로운 기능 개발
- [ ] 문서 변경
- [ ] 문서 변경이 필요한 변경 사항


### Screeenshots(필요한 경우)


### Other information

PR에 대한 추가 설명이 필요한 경우에 작성해주세요.
```