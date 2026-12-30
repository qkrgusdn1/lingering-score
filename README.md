# 이별 미련 수치 판독기 · Lingering Score

**2027년에 보내면 안 되는 그 말** — 결국 못 보낸 한 줄을 영수증처럼 숫자로 읽어 주는 정적 웹툴.

- 라이브: https://lingering-score.netlify.app/
- 100% 브라우저 로컬 처리 · 서버 0 · API 키 0 · 추적 0
- `main` 브랜치에 푸시하면 Netlify가 자동으로 다시 배포합니다.
- 한국어(KR) / English(EN) — 브라우저 언어 자동 감지 + 헤더 토글

## 무엇을 해 주나요

한 줄을 붙여넣고 **미련 수치 판독하기**를 누르면:

- **미련 지수** (0–100)와 **미련 상위 %**
- 5가지 유형 중 하나 (예: 새벽 2시 읽씹 대기형, 사과인 척 재접속 시도형)
- 진단 3줄 + 하위 지표 4개 (답장 기대치 · 후회 농도 · 회피·자존심 방어 · 밤 11시 위험도)
- **지금 보내면 내일 아침 후회할 확률**
- 헤어진 지 얼마나 됐는지(1주 미만 / 1개월 / 3개월+ / 1년+)를 고르면 점수와 진단이 조금씩 달라집니다.

결과는 **영수증 카드 이미지(PNG, 1080×1920)** 로 저장하거나 **텍스트 요약**으로 복사해서 공유할 수 있어요.

## 개인정보

- 입력한 문장은 브라우저 밖으로 전송되지 않습니다. 서버 저장은 0%.
- 결과 카드에 전화번호·이메일 형태가 들어가면 자동으로 마스킹됩니다.
- 쿠키·분석 도구·광고 스크립트는 기본으로 꺼져 있습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 앱 전체 (HTML + CSS + vanilla JS, 외부 라이브러리 0) |
| `assets/jalga_preview_10s.m4a` | MOKIV 「잘 가 (Feat. Yyul)」 10초 미리듣기 |
| `og_image.png` | 1200×630 Open Graph 썸네일 |

## 미리듣기 · 음원 링크

- Spotify: https://open.spotify.com/track/5c3n27oRpoJnlCScvHHCHu
- YouTube Music: https://music.youtube.com/watch?v=XVTSJY_4B-0
- Melon: https://www.melon.com/album/detail.htm?albumId=15250106

## 로컬에서 열기

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## 광고 슬롯

`index.html` 상단 `AD_CONFIG` 한 곳으로만 붙습니다. 기본값 `provider: null` 이면 아무것도 렌더링되지 않으며, 광고는 결과 카드 아래 페이지 맨 끝에만 나옵니다 (PNG 영수증에는 들어가지 않음).

```js
var AD_CONFIG = {
  provider: null,   // 'adsense' | 'adfit'
  clientId: '',
  slotId: ''
};
```

---

재미와 정리용 판독이에요. 실제 관계 결정은 차분한 낮에 하세요.

© MOKIV · 「잘 가 (Feat. Yyul)」
