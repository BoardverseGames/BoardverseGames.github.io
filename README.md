# BoardVerse Games 웹사이트

GitHub Pages로 공개되는 BoardVerse 공식 페이지입니다.

- 주소: https://boardversegames.github.io/
- 장기 개인정보처리방침: https://boardversegames.github.io/janggi/privacy/ (`janggi/privacy/index.html`, 그림·스타일은 `assets/`)
- 체스 개인정보처리방침: https://boardversegames.github.io/chess/privacy/ (`chess/privacy/index.html`, 2026-12-22 장기 디자인으로 다시 씀 · 아이콘 `assets/chess-icon.png`)
- 바둑 개인정보처리방침: https://boardversegames.github.io/baduk/privacy/ (`baduk/privacy/index.html`, 장기 디자인 · 아이콘 `assets/baduk-icon.png`)
- `/app-ads.txt`: AdMob 인증용 (플레이 스토어 개발자 웹사이트를 이 사이트 주소로 둘 것)
- `/google24625ade64330531.html`: Google Search Console 사이트 소유 확인 파일. **지우거나 이름·내용을 바꾸지 말 것** (지우면 확인이 풀림)

## 규칙

- 이 저장소는 **공개**입니다. 비밀번호, 서명 키, 개인 연락처, 사업자등록번호 같은 정보는 넣지 않습니다.
- 개인정보처리방침을 바꿀 때는 시행일을 함께 바꾸고, 커밋 메시지에 무엇을 바꿨는지 적습니다.
- `app-ads.txt`에 새 AdMob 줄이 필요하면(예: 장기 1.1 광고) 콘솔이 주는 줄을 그대로 한 줄 추가합니다. 기존 줄은 지우지 않습니다.

## 개인정보처리방침 디자인 규칙 (2026-12-02 대표 결정)
- 앞으로 **모든 게임**의 개인정보처리방침은 **장기 디자인**으로 만든다: `janggi/privacy/index.html`을 본떠
  `assets/site.css` · 위쪽 BoardVerse 로고(홈으로) · `한국어 / English` 이동 버튼 · `PRIVACY POLICY` 금색 머리글 ·
  한국어 섹션(`#ko`, h2) 다음 영어 섹션(`#en`, h3) · 아래 `© 2026 HYKOREA(하이코리아) · BoardVerse`.
- 예전 어두운 디자인(`/style.css`)은 새로 쓰지 않는다 (체스 페이지도 2026-12-22 장기 디자인으로 바꿈).
- 각 게임 카드는 홈페이지 index.html에 아이콘(`assets/<게임>-icon.png`, 256px)과 함께 넣는다.

## BoardVerse 대표 음악 (2026-12-02 대표 결정)
- 인트로 음악 `bgm_intro.ogg`(Suno "두뇌 게임 인트로", 12초)는 회사 대표 음악이다. 모든 게임의 시작 화면 인트로 음악으로 계속 쓴다. 기록: 각 게임의 `Assets/BoardVerse/Common/Audio/Music/SOURCE.md`.
