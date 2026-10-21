# 협업 규칙

fs14-team3의 모든 저장소(moving-fe, moving-be)에 적용됩니다.

## 브랜치

| 브랜치      | 용도                                                          |
| ----------- | ------------------------------------------------------------- |
| `main`      | 운영 환경 배포 (helpisa.com)                                  |
| `develop`   | 통합 브랜치, PR의 기본 대상. 개발 환경 배포 (dev.helpisa.com) |
| 작업 브랜치 | 최신 `develop`에서 생성, 머지 후 삭제                         |

두 환경 모두 프론트엔드는 Amplify, 백엔드는 EC2에 배포됩니다.

작업 브랜치 이름은 `타입/설명` 형식입니다. 예: `feat/mover-search`, `fix/refresh-cookie`

`main`과 `develop`에는 직접 push하지 않습니다.

## 커밋 메시지

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) 형식을 사용하며, commitlint가 커밋할 때 검사합니다.

```text
타입(스코프): 설명
```

- 타입: `feat` `fix` `refactor` `test` `docs` `style` `chore` `ci` `perf`
- 스코프는 선택이며 소문자로 씁니다. 예: `auth`, `quote`, `review`

```text
feat(auth): 카카오 로그인 추가
fix(quote): 견적 5개 초과 시 409 반환
docs: README 실행 방법 수정
```

## Pull Request

- 대상은 `develop`입니다. PR 제목도 커밋 메시지 형식을 따릅니다.
- **Squash merge**로 머지합니다. PR 제목이 그대로 `develop`의 커밋 메시지가 됩니다.
- 운영 배포는 `develop` → `main` PR로 하고, 이 PR만 **Merge commit**으로 머지합니다.
- 본문에 `Closes #이슈번호`를 적어 이슈를 자동으로 닫습니다.
- 리뷰 승인 1명 이상, CI 통과, 리뷰 코멘트 모두 resolve 후 머지합니다.
- `develop`은 최신 상태의 브랜치만 머지할 수 있으므로, 머지 전에 최신 `develop`을 반영합니다.
- PR은 작게 유지합니다.
- **API 변경**: `moving-be`의 `docs/api/openapi.yaml`을 같은 PR에서 수정합니다.
- **환경 변수 추가**: `.env.example`과 README의 환경 변수 표를 같은 PR에서 수정합니다.

## 마일스톤

`M1`–`M8`은 기본 기능, `E1`부터는 추가 기능입니다.

- 추가 기능은 기능 하나를 마일스톤 하나로 만들고, `E번호. 기능 이름` 형식으로 이름을 붙입니다. 예: `E3. 이사 예상 비용 안내`
- 기능을 맡은 사람이 마일스톤을 만들고 설명과 마감일을 정합니다.
- 프론트엔드와 백엔드 작업이 모두 있으면 두 저장소에 같은 이름과 설명으로 만들고, 한쪽 작업만 있으면 그 저장소에만 만듭니다.
- 설명은 `**목표:**` 한 문장, 동작을 풀어 쓴 문단, `**범위**` 목록 순서로 씁니다.

## 이슈

- 마일스톤 담당자가 마일스톤 설명의 범위를 보고 직접 작성합니다.
- 제목 앞에 `[FE]` 또는 `[BE]`를 붙입니다. 예: `[BE] 예상 비용 조회 API`
- 템플릿(기능 · 작업 / 버그 제보)으로 작성하고, 담당자, 라벨, 마일스톤, 마감일을 지정합니다. 템플릿으로 만든 이슈만 프로젝트 보드에 자동으로 추가됩니다.
- 라벨: `feat` `bug` `refactor` `docs` `test` `chore`
- 선행 작업이 있으면 이슈의 Relationships에서 "blocked by"로 연결합니다.
