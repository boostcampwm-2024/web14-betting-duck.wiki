### 들어가며
Github에서는 커밋 메세지에 이슈 번호를 언급하면 해당 커밋이 이슈와 자동으로 링크 된다.

하지만 매번 커밋 메세지 뒤에 이슈 번호를 추가하는 것은 번거롭고 실수가 발생할 수도 있다. 이를 자동화하면 더 편리하게 관리할 수 있다.

이 글에서 커밋 메세지 뒤에 자동으로 해당 이슈 번호를 붙이도록 하는 방법에 대해 알아보자.

### 브랜치 생성 규칙
이슈 번호 기준으로 브랜치를 생성하고, 커밋 메세지에 자동으로 해당 번호를 붙이는 것이 가장 일반적이다.

이를 위해 `feature/issue-123`과 같은 형식으로 브랜치를 생성할 수 있다.

- `feature/issue-123`: 새로운 기능을 개발할 때
- `fix/issue-123`: 버그 수정할 때
- `hotfix/issue-123`: 긴급한 수정이 필요할 때
- `chore/issue-123`: 코드 리팩토링이나 유지보수 작업일 때
### 커밋 메세지에 이슈 번호 자동 추가
커밋 메세지 뒤에 자동으로 이슈 번호를 추가하려면 Git Hook 중 `prepare-commit-msg` 스크립트를 사용하면 된다.
> [!TIP]
> Git hooks는 **특정 이벤트가 발생할 때 Git이 자동으로 실행하는 스크립트**다. Git 저장소의 `.git/hooks` 디렉터리에 있으며 기본적으로 예제 파일 형태로 존재한다. 필요한 경우에 이 파일들을 수정해 커스터마이징 할 수 있다. 이 중에서 우리가 사용할 `prepare-commit-msg`는 커밋 메시지를 입력하기 전에 실행되는 hooks로, **자동으로 커밋 메시지에 이슈 번호나 템플릿을 추가할 때** 사용된다.

1. Git Hook 폴더로 이동: 프로젝트의 `.git/hooks` 디렉터리로 이동한다.
2. `.git/hooks/prepare-commit-msg` 파일을 생성하고 아래 내용을 추가한다.
```bash
#!/bin/sh

# 1. 브랜치 이름 가져오기
BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD)

# 2. 브랜치 이름에 'issue-' 뒤의 번호를 추출
ISSUE_NUMBER=$(echo $BRANCH_NAME | grep -o 'issue-[0-9]*' | sed 's/issue-//')

# 3-1. 이슈 번호가 없으면 스크립트 종료
if [ -z "$ISSUE_NUMBER" ]; then
    exit 0
fi

# 3-2. 이슈 번호가 있다면 커밋 메시지 파일에 이슈 번호를 추가
echo "[#$ISSUE_NUMBER] " >> "$1"
```
3. 스크립트 권한 부여: 실행 권한을 추가해줘야 한다.
```bash
chmod +x .git/hooks/prepare-commit-msg
```
이제 commit message에 자동으로 issue 번호가 추가되는 것을 알 수 있다.
<img width="708" alt="image" src="https://github.com/user-attachments/assets/5d2564be-50b1-4c1f-9e1d-058ca9af7886">



### 하지만 이 수정사항은 git에 push를 못함!!
`.git/hooks` 폴더 내의 **Git Hook 파일은 Git의 버전 관리에 포함되지 않는다.** 따라서 이렇게 열심히(?) Git Hook 파일을 수정해봤자 나 혼자만의 싸움이 된다.
이를 해결하기 위한 일반적인 방법이 두 가지 있는데, `husky` 라이브러리를 사용하는 것과 `.githooks` 폴더를 만들어서 저장하는 방법이다. 후자는 팀원들이 이 설정을 수동으로 적용해야 한다는 단점이 있으니 `husky`에 대해 알아보자.

#### `husky` 라이브러리 사용
`husky`는 Git Hook을 코드베이스와 함께 관리할 수 있도록 도와주는 라이브러리다. `husky`를 사용하면 Git Hook 설정이 코드베이스에 포함되어 팀원 모두가 동일한 설정을 적용받을 수 있다.