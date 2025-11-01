## 📌 변경 사항

main, develop 브랜치에는 PR(Pull Request) 없이 직접 push가 불가능하도록 보호 규칙이 적용되었습니다.  
이제부터는 모든 변경 사항은 Pull Request를 통해서만 병합할 수 있습니다.

## 🧱 적용된 보호 규칙 요약

| 항목 | 적용 내용 |
| :--- | :--- |
| 대상 브랜치 | main, develop |
| 직접 push (git push) | ❌ 금지됨 |
| 강제 push (--force) | ❌ 금지됨 |
| 브랜치 삭제 | ❌ 금지됨 |
| PR 승인 필요 | ✅ 최소 1인 이상의 Review 승인 필요 |
| 병합 방식 | Merge, Squash, Rebase 가능 |

## ✅ 자유롭게 작업 가능한 브랜치

`feature/`, `bugfix/`, `hotfix/` 등의 브랜치에는 현재 브랜치 보호 규칙이 적용되지 않았습니다.  
따라서 다음 작업은 자유롭게 가능합니다:

- 직접 커밋
- 직접 push
- 강제 push (`--force`)도 현재는 가능 (⚠️ 비추천)

팀 내 규칙에 따라 추후 별도의 보호 규칙이 적용될 수도 있습니다.

## ✅ 권장 작업 흐름

```sh
# 1. 기능 브랜치 생성
git checkout -b feature/login-ui

# 2. 작업 및 커밋
git commit -m "✨ Feat. 로그인 화면 UI 구성"

# 3. 커밋 푸시
git push origin feature/login-ui

# 4. GitHub에서 PR 생성