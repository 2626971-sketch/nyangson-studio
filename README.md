# 🐱 냥손 스튜디오 (Nyangson Studio)

**한국 커미션 작가를 위한 무료 웹 툴 5가지** — 가입도, 로그인도, 설치도 없이 브라우저에서 바로 씁니다.

**Five free browser tools for Korean commission illustrators** — no sign-up, no login, no install.

[![무료](https://img.shields.io/badge/%EB%AC%B4%EB%A3%8C-free-2D7EEA)](https://creator-studio.bizfund.workers.dev/)
[![로그인 없음](https://img.shields.io/badge/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%97%86%EC%9D%8C-2D7EEA)](https://creator-studio.bizfund.workers.dev/)
[![한국어](https://img.shields.io/badge/%EC%96%B8%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4-0D243C)](https://creator-studio.bizfund.workers.dev/)

👉 **바로 쓰기: <https://creator-studio.bizfund.workers.dev>**

---

## 한국어

### 냥손 스튜디오란

커미션(그림 주문·판매)을 하는 한국 일러스트레이터가 모집글을 쓰고, 가격을 정하고, 작업 진행을 알리고, 수수료와 세금을 계산할 때 쓰는 웹 툴 모음입니다. 전부 무료이고 회원가입·로그인이 없습니다. 그림 파일은 서버로 보내지 않고 브라우저 안에서만 처리합니다.

### 핵심 기능 5가지

| # | 기능 | 주소 | 무엇을 해 주나 |
|---|---|---|---|
| 1 | **커미션 가격표 만들기** | [`/`](https://creator-studio.bizfund.workers.dev/) | 닉네임·X 아이디와 그림 종류별(두상·반신·전신·SD 등) 가격만 넣으면 1200×900 가격표 이미지가 완성됩니다. 남은 슬롯(고양이 칸)과 `신청받는 중 · 마감 · 예약받는 중` 배지, 수정 횟수·허용 용도·빠른 마감 조건까지 카드에 들어가고, PNG로 저장해 X 모집글·프로필에 그대로 붙입니다. |
| 2 | **커미션 수수료 계산기** | [`/fee`](https://creator-studio.bizfund.workers.dev/fee) | 크레페·아트머그·크티·윗치폼·포스타입·크몽·BOOTH **7곳**의 플랫폼 수수료·PG 수수료·부가세를 빼고 실수령액을 한 화면에서 비교합니다. 받고 싶은 금액을 넣으면 **올려야 할 판매가를 역산**하고, 할인율·해외 결제(PayPal·Wise)까지 반영합니다. |
| 3 | **작업 현황 보드** | [`/board`](https://creator-studio.bizfund.workers.dev/board) | 입금확인 → 러프 → 선화 → 채색 → 완성, 5단계를 누르면 진행률이 올라가고 **손님용 링크**에 바로 반영됩니다. 손님은 로그인 없이 진행 상황을 보고, 작가는 진행률 카드를 이미지로 저장해 모집글·프로필에 올립니다. |
| 4 | **AI 학습 금지 워터마크** | [`/watermark`](https://creator-studio.bizfund.workers.dev/watermark) | `@내 아이디`·`SAMPLE`·무단 사용 금지·AI 학습 금지 문구를 골라 진하기를 조절해 겹쳐 찍습니다. 한 번에 최대 10장까지 처리하고 ZIP으로 저장합니다. **이미지는 브라우저에서만 처리되고 서버로 전송되지 않습니다.** |
| 5 | **그림러 세금·정산 가이드** | [`/tax`](https://creator-studio.bizfund.workers.dev/tax) | 3.3% 원천징수(소득세 3% + 지방소득세 0.3%)를 언제 떼는지, 5월 종합소득세 신고 순서, 경비율, 세금계산서 발행 시점, 신고 전 준비 체크리스트를 순서대로 정리했습니다. |

### 이런 분에게

- 커미션 모집글·가격표를 매번 새로 만들던 일러스트레이터
- "지금 어디까지 그렸어요?" DM에 답하느라 작업이 끊기는 작가
- 플랫폼을 옮길 때 수수료가 얼마나 빠지는지 계산이 안 되던 분
- 그림 도용·AI 학습이 걱정돼 워터마크를 넣고 싶은 분
- 첫 종합소득세 신고를 앞두고 순서를 모르는 프리랜서

### FAQ

**Q. 정말 무료인가요?**
A. 다섯 기능 모두 무료입니다. 결제·구독·체험 기간이 없고, 유료 기능도 두지 않았습니다.

**Q. 회원가입이나 로그인이 필요한가요?**
A. 없습니다. 작업 현황 보드도 링크를 공유하는 방식이라 손님 쪽도 로그인 없이 열립니다.

**Q. 그림 파일이 서버로 올라가나요?**
A. 올라가지 않습니다. 워터마크는 브라우저 안에서만 처리하고 결과도 내 기기에 저장됩니다.

**Q. 수수료 숫자는 어디서 나온 값인가요?**
A. 2026년 11월 각 플랫폼 공식 안내 문서 기준입니다. 플랫폼 정책에 따라 바뀔 수 있어, 화면마다 공식 안내 링크와 기준 시점을 함께 표시하고 요율을 직접 고칠 수 있게 했습니다.

**Q. 세금 가이드대로 신고하면 되나요?**
A. 일반 정보입니다. 실제 신고·납부는 홈택스 안내와 세무사 상담으로 확인하세요.

**Q. 모바일에서도 되나요?**
A. 됩니다. iPhone·Android 브라우저에서 가로 넘침 없이 동작하도록 맞췄습니다. 카드 저장은 모바일 브라우저의 이미지 저장을 씁니다.

### 만든 이유

가격표 양식, 수수료 계산, 진행 상황 공유, 워터마크, 세금 정리 — 커미션 한 건에 필요한 서류 작업이 다섯 가지 도구에 흩어져 있어서, 한 화면에서 끝나게 만들었습니다. 저장한 카드 아래에는 작은 `🐱 냥손 스튜디오` 서명이 함께 들어갑니다.

---

## English

**Nyangson Studio** is a set of five free, no-login web tools for Korean commission illustrators — artists who take drawing commissions (두상/반신/전신/SD price tiers) and publish their slots on X.

| Tool | URL | What it does |
|---|---|---|
| Commission price sheet | [`/`](https://creator-studio.bizfund.workers.dev/) | Fill in nickname, handle and per-type prices → a ready-to-post 1200×900 price card with open/closed badges and remaining slots. |
| Platform fee calculator | [`/fee`](https://creator-studio.bizfund.workers.dev/fee) | Compares net payout across 7 Korean commission platforms (Crepe, Artmerg, Ctee, Witcheer, Postype, Kmong, BOOTH), including PG fees and VAT. Reverse-calculates the list price needed for a target payout. |
| Work status board | [`/board`](https://creator-studio.bizfund.workers.dev/board) | Five pipeline stages (payment → rough → line art → color → done). Clients follow progress through a shared link, no account needed. |
| Anti-AI watermark | [`/watermark`](https://creator-studio.bizfund.workers.dev/watermark) | Overlays handle, SAMPLE, "no reuse" and "no AI training" notices with adjustable opacity, up to 10 images at once. Runs entirely in the browser. |
| Tax & settlement guide | [`/tax`](https://creator-studio.bizfund.workers.dev/tax) | Korean freelancer taxes in order: 3.3% withholding, the May comprehensive income tax filing, expense rates, and when to issue an invoice. |

**Notes for English readers:** the UI and the guides are in Korean, because the fee schedules and tax rules are Korean. The calculators and the price-sheet generator work in any browser without an account. Fee figures are as published by each platform in November 2026 and may change; tax content is general information, not advice.

---

## 링크

- 웹 앱: <https://creator-studio.bizfund.workers.dev>
- 사용법 가이드(티스토리): <https://biz-fund.tistory.com/entry/냥손-스튜디오-사용법>
- X(트위터): [@bizfund_note](https://x.com/bizfund_note)

## 주제

`commission` · `illustrator` · `korean` · `calculator` · `free-tools-online`

_깃허브 Topics 에 실제로 지정된 태그입니다. 그 밖에 이 저장소가 다루는 말: free tool, watermark, freelancer, artist tools._

## 만든 사람

냥손 스튜디오 (Nyangson Studio) — 커미션러들의 손이 되어주는 무료 툴.
