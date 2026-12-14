# 세션 전체 보기와 갤러리 전환

섹션 제목 오른쪽의 **View all**을 누르면 해당 줄이 갤러리로 바뀝니다. 사진을 보고 뒤로 가면 펼쳐 둔 목록과 위치가 복원됩니다. **Close**를 누르면 슬라이드로 돌아갑니다.

대표 사진은 원본 비율로 표시하고 아래에 최대 3장의 미리보기와 남은 장수를 표시합니다. 모델명과 작품·캐릭터 정보를 함께 보여 줍니다. PC는 최대 3열, 980px 이하는 최대 2열이며 세트가 적으면 가운데 정렬합니다.

- `session-view-all` 1.0.0 · 기준 커밋 `c1e54c3`
- 선행 기능 [Photo Zone과 가로 세션 카드](https://github.com/EalZz/moments-kept-in-light/blob/main/updates/modules/photo-zone-rails/README.md) 1.0.0
- 변경 파일 `public/app.js`, `public/session-rail.js`, `public/style.css`, `test/session-view-all.node.mjs`
- 다른 두 세션 업데이트는 선택 사항입니다. DB 마이그레이션은 없습니다.

[ZIP 다운로드](https://github.com/EalZz/moments-kept-in-light/releases/download/feature-updates-2026-12-14/session-view-all-1.0.0.zip) · [사용 예시](https://github.com/EalZz/moments-kept-in-light/blob/main/docs/features/session-view-all.md) · [Codex 요청문](CODEX.md)

## 적용과 확인

ZIP을 프로젝트 밖에 풀고 변경할 파일을 백업하세요. 프로젝트 루트에서 아래 경로를 실제 압축 해제 위치로 바꿔 실행하세요. 이미 적용됐거나 검사가 실패하면 중단하고 기존 수정 사항과 차이를 비교하세요.

```sh
node /ZIP을푼위치/session-view-all/check.mjs .
git apply --check /ZIP을푼위치/session-view-all/update.patch
git apply /ZIP을푼위치/session-view-all/update.patch
node --test test/session-rail.node.mjs test/session-card.node.mjs
node --test test/session-view-all.node.mjs
```

두 섹션을 따로 펼치고 접어 보세요. 상세 화면에서 브라우저와 화면 안의 뒤로가기를 각각 확인하고, 기존 행사 더보기와 사진 순서도 확인하세요.

## 되돌리기

```sh
git apply --reverse --check /ZIP을푼위치/session-view-all/update.patch
git apply --reverse /ZIP을푼위치/session-view-all/update.patch
```
