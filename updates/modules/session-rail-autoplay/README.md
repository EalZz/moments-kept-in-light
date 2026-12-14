# 세션 슬라이드 동시 자동 재생

Photo Zone과 Personal Sessions에 각각 두 세트가 있으면 PC에서도 두 줄이 함께 움직입니다. 한 줄에 마우스를 올리거나 손가락을 대면 그 줄만 멈춥니다.

화면에 보이는 줄마다 컬렉션이 2개 이상이면 초당 15.4px로 이동합니다. 기존보다 30% 느립니다. 한 세트뿐인 줄은 고정됩니다.

- `session-rail-autoplay` 1.0.0 · 기준 커밋 `c1e54c3`
- 선행 기능 [Photo Zone과 가로 세션 카드](https://github.com/EalZz/moments-kept-in-light/blob/main/updates/modules/photo-zone-rails/README.md) 1.0.0
- 변경 파일 `public/session-rail.js`
- 다른 두 세션 업데이트는 선택 사항입니다. DB 마이그레이션은 없습니다.

[ZIP 다운로드](https://github.com/EalZz/moments-kept-in-light/releases/download/feature-updates-2026-12-14/session-rail-autoplay-1.0.0.zip) · [사용 예시](https://github.com/EalZz/moments-kept-in-light/blob/main/docs/features/session-rail-autoplay.md) · [Codex 요청문](CODEX.md)

## 적용과 확인

ZIP을 프로젝트 밖에 풀고 변경할 파일을 백업하세요. 프로젝트 루트에서 아래 경로를 실제 압축 해제 위치로 바꿔 실행하세요. 이미 적용됐거나 검사가 실패하면 중단하고 기존 수정 사항과 차이를 비교하세요.

```sh
node /ZIP을푼위치/session-rail-autoplay/check.mjs .
git apply --check /ZIP을푼위치/session-rail-autoplay/update.patch
git apply /ZIP을푼위치/session-rail-autoplay/update.patch
node --test test/session-rail.node.mjs test/session-card.node.mjs
```

두 줄의 자동 이동, 마우스·터치·키보드 포커스에 따른 개별 정지, 동작 줄이기 설정을 확인하세요.

## 되돌리기

```sh
git apply --reverse --check /ZIP을푼위치/session-rail-autoplay/update.patch
git apply --reverse /ZIP을푼위치/session-rail-autoplay/update.patch
```
