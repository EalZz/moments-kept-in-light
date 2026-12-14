# 큰 화면 세로선에 맞춘 슬라이드 페이드

넓은 화면에서 옆 카드가 화면 끝까지 반복되어 보일 때 사용합니다. 양쪽 세로선 안쪽 80px부터 카드가 흐려지고 선에서 완전히 사라집니다.

가이드가 표시되는 화면 너비 1320px 이상에서만 적용됩니다. 선 밖의 투명한 카드는 클릭되지 않습니다. 카드 크기와 이동 속도는 유지됩니다.

- `session-rail-fade` 1.0.0 · 기준 커밋 `c1e54c3`
- 선행 기능 [Photo Zone과 가로 세션 카드](https://github.com/EalZz/moments-kept-in-light/blob/main/updates/modules/photo-zone-rails/README.md) 1.0.0
- 변경 파일 `public/style.css`
- 다른 두 세션 업데이트는 선택 사항입니다. DB 마이그레이션은 없습니다.

[ZIP 다운로드](https://github.com/EalZz/moments-kept-in-light/releases/download/feature-updates-2026-12-14/session-rail-fade-1.0.0.zip) · [사용 예시](https://github.com/EalZz/moments-kept-in-light/blob/main/docs/features/session-rail-fade.md) · [Codex 요청문](CODEX.md)

## 적용과 확인

ZIP을 프로젝트 밖에 풀고 변경할 파일을 백업하세요. 프로젝트 루트에서 아래 경로를 실제 압축 해제 위치로 바꿔 실행하세요. 이미 적용됐거나 검사가 실패하면 중단하고 기존 수정 사항과 차이를 비교하세요.

```sh
node /ZIP을푼위치/session-rail-fade/check.mjs .
git apply --check /ZIP을푼위치/session-rail-fade/update.patch
git apply /ZIP을푼위치/session-rail-fade/update.patch
node --test test/session-rail.node.mjs test/session-card.node.mjs
```

1920px에서 두 섹션 모두 선 밖에 카드가 보이지 않는지 확인하세요. 1200px과 모바일에서는 기존 페이드가 유지되는지 확인하세요.

## 되돌리기

```sh
git apply --reverse --check /ZIP을푼위치/session-rail-fade/update.patch
git apply --reverse /ZIP을푼위치/session-rail-fade/update.patch
```
