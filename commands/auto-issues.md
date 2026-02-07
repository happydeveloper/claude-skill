---
name: auto-issues
description: GitHub 이슈를 분석하고 자동 처리 가능한 작업을 sub agent로 실행
---

# GitHub Issue Auto Processor

GitHub 저장소의 open 이슈들을 분석하여 사용자 의사결정 없이 자동으로 처리할 수 있는 작업들을 찾아서 각각 sub agent로 처리합니다.

## 인자 처리

- 인자가 없으면: 모든 open 이슈를 대상으로 처리
- 숫자가 주어지면: 해당 이슈 번호만 처리 (예: `$ARGUMENTS` = "22 21 20")

## 작업 프로세스

### 1. 이슈 목록 가져오기

**레이블 필터링**: 다음 레이블이 있는 이슈는 **자동으로 제외**:
- `auto-issues-need-decision`: 사용자 의사결정이 필요한 이슈
- `auto-issues-need-test`: 수동 테스트가 필요한 이슈

**인자가 없는 경우** 필터링된 open 이슈 조회:
```bash
gh issue list --limit 50 --state open \
  --search "-label:auto-issues-need-decision -label:auto-issues-need-test" \
  --json number,title,labels,body
```

**인자가 있는 경우** (`$ARGUMENTS`에 이슈 번호가 있으면):
- 각 번호에 대해 `gh api repos/:owner/:repo/issues/NUMBER`로 상세 정보 확인
- 레이블 필터는 동일하게 적용 (need-decision, need-test 레이블이 있으면 제외)

각 이슈의 상세 정보는 `gh api repos/OWNER/REPO/issues/NUMBER`로 확인합니다.

### 2. 처리 가능 여부 판단

- 코드베이스 탐색 (필요시 Explore agent 사용)
- 요구사항이 명확하고 구현 방법이 명확한지 판단
- 사용자 의사결정이 필요한 경우 **`auto-issues-need-decision` 레이블 추가** 및 **결정이 필요한 사항을 TODO 형태의 댓글로 추가** 후 건너뛰기:

```bash
gh issue edit NUMBER --add-label "auto-issues-need-decision"
gh api repos/:owner/:repo/issues/NUMBER/comments -f body="## 🚦 의사결정 필요

작업을 진행하기 위해 다음 사항에 대한 결정이 필요합니다:

- [ ] [결정 필요 사항 1]
- [ ] [결정 필요 사항 2]

결정이 끝나면 auto-issues-need-decision 레이블을 제거해주세요.
"
```

### 제외 기준

다음과 같은 이슈는 자동 처리하지 않고 `auto-issues-need-decision` 레이블 추가:
- UI/UX 디자인 결정이 필요한 경우
- 비즈니스 로직에 대한 판단이 필요한 경우
- 요구사항이 불명확한 경우
- 데이터 구조나 API 설계 변경이 필요한 경우
- 복잡한 아키텍처 결정이 필요한 경우
- 테스트 환경 구성이 불가능한 경우

### 3. 각 이슈마다 Sub Agent 생성

Task tool의 general-purpose agent를 사용합니다.
각 agent는 독립적으로 다음 작업을 수행합니다:

a. 코드베이스 분석 및 관련 파일 파악
b. 작업 계획을 이슈에 댓글로 작성
   ```bash
   gh api repos/OWNER/REPO/issues/NUMBER/comments -f body="## 작업 계획..."
   ```
c. 코드 수정 (Read -> Edit/Write)
d. Git 커밋 및 푸시
   ```bash
   git add . && git commit -m "feat/fix: Issue #NUMBER - [내용]

   Link: https://github.com/OWNER/REPO/issues/NUMBER" && git push
   ```
e. **테스트 수행** (아래 테스트 프로세스 참조)
f. 완료 내역을 이슈에 댓글로 기록

### Sub Agent Prompt 템플릿

각 이슈에 대해 다음과 같은 프롬프트로 sub agent를 생성합니다:

```
GitHub Issue #N을 처리해주세요: "[이슈 제목]"

[이슈 본문 또는 요약]

코드베이스 탐색 결과:
- [관련 파일들]
- [현재 구현 상태]

다음 단계를 수행해주세요:

1. **코드 분석**: 관련 파일들을 읽고 현재 구조 파악
2. **작업 계획 작성**: Issue #N에 댓글 작성
   ```bash
   gh api repos/OWNER/REPO/issues/N/comments -f body="## 작업 계획
   1. [수정할 파일들]
   2. [구현 방법]
   3. [테스트 계획]
   4. [검증 계획]"
   ```
3. **코드 수정**: [구체적인 수정 내용]
4. **Git 커밋 및 푸시**:
   - 커밋 메시지: "feat/fix: Issue #N - [작업 내용]"
   - 커밋 본문: "https://github.com/OWNER/REPO/issues/N"
   - main 브랜치에 푸시
5. **테스트 수행**:
   a. 프로젝트의 테스트 문서 확인 (README.md, package.json 등)
   b. 테스트 명령어 실행 (npm test, npm run build 등)
   c. 테스트 결과 확인
   **테스트 성공 시**: 다음 단계로 진행
   **테스트 실패 시**: 코드 수정 후 재시도 (최대 3회)
   **테스트 불가 시**:
   ```bash
   gh issue edit N --add-label "auto-issues-need-test"
   gh api repos/OWNER/REPO/issues/N/comments -f body="## ⚠️ 테스트 불가 및 의사결정 필요
   테스트를 실행할 수 없는 환경이거나 결정이 필요한 사항이 있습니다:
   - [ ] [테스트 불가 사유 또는 결정 필요 사항]
   위 사항이 해결된 후 auto-issues-need-test 레이블을 제거해주세요."
   ```
   그리고 작업 중단
6. **완료 처리**: Issue #N에 완료 레이블 추가 및 메시지 작성
   ```bash
   gh issue edit N --add-label "auto-issues-complete"
   gh api repos/OWNER/REPO/issues/N/comments -f body="## ✅ 작업 완료
   ### 테스트 결과
   - 빌드: ✅ 성공
   - 테스트: ✅ 통과
   ### 커밋
   - 커밋 해시: `HASH`
   - 변경 파일: [파일 목록]
   ### 변경사항
   [요약]"
   ```

IMPORTANT:
- 사용자 의사결정 없이 자율적으로 완료하세요.
- 파일을 읽기 전에 수정하지 마세요.
- gh api를 사용해서 이슈에 댓글을 작성하세요.
- **반드시 테스트를 시도**하고 결과를 기록하세요.
- 테스트를 할 수 없는 경우 `auto-issues-need-test`, 사용자 의사결정이 필요한 경우 `auto-issues-need-decision` 레이블을 추가하고, **관련 사항을 TODO 형태의 댓글로 남기세요.**
```

## 테스트 프로세스

각 이슈 처리 시 반드시 테스트를 시도해야 합니다. 정해진 테스트가 아닌, 이슈의 내용에 맞는 테스트를 직접 작성해서 실행해야 합니다.

1. **테스트 문서 찾기**: 프로젝트 루트의 `README.md`, `TESTING.md` 확인

2. **테스트 결과 처리**

   **테스트 성공 시:**
   - **`auto-issues-complete` 레이블 추가**
   - 완료 댓글에 테스트 결과 포함:
     ```markdown
     ## ✅ 작업 완료
     ### 테스트 결과
     - 빌드: ✅ 성공
     - 테스트: ✅ 통과 (X개 테스트 모두 성공)
     ### 커밋
     - 커밋 해시: `abc1234`
     - 변경 파일: ...
     ```

   **테스트 실패 시:**
   - 테스트를 통과할 때까지 코드 수정 반복
   - 최대 3회 시도 후에도 실패하면 `auto-issues-need-test` 레이블 추가

   **테스트를 실행할 수 없는 경우:**
   - 테스트 환경 설정이 필요한 경우
   - 테스트 데이터베이스나 외부 서비스 의존성이 있는 경우
   - 테스트 명령어를 찾을 수 없는 경우
   - **-> `auto-issues-need-test` 레이블 추가**
     ```bash
     gh issue edit NUMBER --add-label "auto-issues-need-test"
     gh api repos/OWNER/REPO/issues/NUMBER/comments -f body="## ⚠️ 테스트 불가
     테스트를 실행할 수 없는 환경이거나 결정이 필요한 사항이 있습니다:
     - [ ] [테스트 불가 사유 또는 결정 필요 사항]
     위 사항이 해결된 후 auto-issues-need-test 레이블을 제거해주세요.
     "
     ```

## 레이블 관리

이슈 처리 중 레이블 추가:
```bash
# auto-issues-need-decision 레이블 추가 (의사결정 필요)
gh issue edit NUMBER --add-label "auto-issues-need-decision"

# auto-issues-complete 레이블 추가 (작업 완료)
gh issue edit NUMBER --add-label "auto-issues-complete"

# 레이블 확인
gh issue view NUMBER --json labels
```

## 최종 결과 보고

모든 sub agent의 작업이 완료되면 전체 처리 현황을 요약하여 사용자에게 보고합니다.
각 이슈별 처리 결과, 변경사항, 테스트 결과 내용을 하나의 리스트로 통합하여 중복 없이 보고합니다.

### 보고 형식 예시

```
### Issue 처리 결과 보고

**총 작업 수**: 3건 (완료 1, 보류 1)

#### ✅ 완료: [Issue #123: 로그인 버그 수정](https://github.com/OWNER/REPO/issues/123)
- **변경 사항**: 로그인 세션 만료 시간 연장 로직 추가
- **테스트**: ✅ 빌드 성공, 로그인 기능 테스트 통과
- **커밋**: `abc1234`

#### 의사결정 필요: [Issue #124: 설정 페이지 UI 개선](https://github.com/OWNER/REPO/issues/124)
- **사유**: 다크 모드 색상 팔레트 결정 필요
- **조치**: `auto-issues-need-decision` 레이블 추가 및 코멘트 작성

---
모든 자동 처리 가능한 이슈 작업을 마쳤습니다.
```

## 주의사항

- 각 sub agent는 완전히 독립적으로 작동합니다
- 동시에 여러 이슈를 처리하므로 git conflict 가능성이 있습니다
- **테스트는 필수**입니다 - 테스트 없이 완료하지 마세요
- 테스트 실패 시 자동으로 재시도하고 해결 시도합니다
- 테스트 불가능한 경우 `auto-issues-need-test` 레이블로 표시됩니다
- 중요한 변경사항은 수동으로 검토하는 것을 권장합니다
