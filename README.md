<!-- 파일명: README.md -->
# DeckCraft 정적 자산

이 저장소는 `moduai-dev`에서 사용하는 DeckCraft의 대용량 WebAssembly 파일을 별도 제공하기 위한 저장소다. 앱 HTML·JavaScript는 `moduai-dev/public/apps/deckcraft/`에 유지하고, 브라우저가 아래 WASM을 GitHub raw에서 직접 가져오도록 연결한다.

## 자산

- `deckcraft-web-b7062431f3e98058_bg.wasm` — DeckCraft web 빌드 산출물. 한글 UI 관련 변경이 반영된 배포용 바이너리다.
- 현재 SHA-256: `316b0d4b40adacf322f2a58e12c99f0b8844d24d1c5cfa0a81b413d8a7dc018c`
- 자산 커밋: `593802284baa1127dfe9aad2ad434bc8c9aa7bdf`

## 사용 경로 규칙

- 서비스 HTML의 WASM URL은 `main`이 아닌 검증된 커밋 SHA를 고정해 `raw.githubusercontent.com/xtx9/deckcraft/<commit-sha>/deckcraft-web-b7062431f3e98058_bg.wasm` 형태로 사용한다.
- 새 WASM을 올리면 새 커밋 SHA를 검증한 다음 서비스 HTML의 WASM URL과 preload URL을 함께 갱신한다.
- WASM 본문은 애플리케이션 서버가 중계하지 않는다. 브라우저가 공개 raw URL에서 직접 내려받는다.

## 라이선스와 출처

- DeckCraft는 MIT 또는 Apache-2.0 중 선택 가능한 조건으로 제공된다. 해당 고지 파일을 이 저장소에 함께 포함한다.
- 이 배포 산출물은 `moduai-dev/public/apps/deckcraft/`의 동일 파일에서 복사했다. 업스트림 및 수정 이력은 `moduai-dev` 작업 기록을 참조한다.
- 관련 파일: `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`.
