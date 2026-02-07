# Claude Code Skills

Claude Code에서 사용할 수 있는 커스텀 스킬(슬래시 커맨드) 모음입니다.

## Skills

### `/auto-issues`

GitHub 이슈를 분석하고 자동 처리 가능한 작업을 sub agent로 실행합니다.

- Open 이슈를 자동 분석하여 처리 가능 여부 판단
- 각 이슈마다 독립적인 sub agent 생성하여 병렬 처리
- 코드 수정, 테스트, 커밋, 이슈 댓글까지 자동 수행
- 의사결정이 필요한 이슈는 레이블로 분류하여 보류

**사용법:**
```
/auto-issues          # 모든 open 이슈 처리
/auto-issues 22 21    # 특정 이슈만 처리
```

## 설치

`commands/` 디렉토리의 `.md` 파일들을 `~/.claude/commands/`에 복사하세요:

```bash
cp commands/*.md ~/.claude/commands/
```

## 라이선스

MIT
