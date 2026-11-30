<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=DISCORD%20JUDGE%20BOT&fontSize=44&fontColor=00F5D4&desc=%ED%8C%90%EC%82%AC%EB%B4%87%20%C2%B7%20AI%20%ED%8C%90%EC%82%AC%EA%B0%80%20%EC%8B%A4%EC%A0%9C%20%EB%B2%95%EB%A5%A0%EB%A1%9C%20%ED%8C%90%EA%B2%B0%ED%95%98%EB%8A%94%20%EA%B5%90%EC%9C%A1%EC%9A%A9%20%EB%B4%87&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="DISCORD JUDGE BOT" width="100%" />

# ⚖️ Discord Judge Bot — 판사봇

**신고 → 출석 → 증거 → 반론 → AI 판결 → 타임아웃 집행까지, 재판 한 판을 디스코드 안에서.**

<img src="https://img.shields.io/badge/Python-00F5D4?style=for-the-badge&logo=python&logoColor=000000" alt="Python" />
<img src="https://img.shields.io/badge/discord.py-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="discord.py" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/상태-배포_완료-9B5DE5?style=for-the-badge&labelColor=000000" alt="Final" />

</div>

---

## 📌 프로젝트 소개

**판사봇**은 온라인 커뮤니티에서 일어나는 **사이버 폭력의 심각성을 직접 체험하게 하는 교육용 봇**입니다.

욕설, 따돌림, 협박, 사기, 해킹 같은 행위는 장난으로 끝나지 않고 **실제 피해자에게 남는 범죄 행위**입니다. 이 봇은 서버 안에서 그 무게를 그대로 재현합니다. 문제 메시지를 감지하면 **AI 판사가 대한민국의 실제 법률 조항을 적용해 판결문을 쓰고**, 유죄가 확정되면 **디스코드 타임아웃(격리)을 자동으로 집행**합니다.

> **처벌이 목적이 아닙니다.**
> 온라인에서의 말과 행동이 어떤 결과로 돌아오는지 몸으로 겪게 하는 것이 목적입니다.

---

## ⚠️ 온라인 폭력의 실제 처벌 수준

| 유형 | 관련 법률 | 최대 처벌 |
|---|---|---|
| 욕설 / 모욕 | 형법 제311조 | 징역 1년 또는 벌금 200만원 |
| 명예훼손 | 정보통신망법 제70조 | 징역 3년 또는 벌금 3,000만원 |
| 협박 | 형법 제283조 | 징역 3년 |
| 해킹 / 개인정보 침해 | 정보통신망법 제49조 | 징역 5년 또는 벌금 5,000만원 |
| 사기 | 형법 제347조 | 징역 10년 |
| 불법 도박 | 국민체육진흥법 위반 | 징역 5년 |

익명이 보장되는 공간에서도 **법 앞에서는 똑같이 책임을 집니다.**

---

## ✨ 주요 기능

- **AI 신고 의도 감지** — "신고"라는 단어가 없어도, 메시지의 의도를 LLM이 판단해 재판을 개시합니다.
- **5단계 재판 진행** — 피고 지목 → 출석 확인(30초) → 증거 제출(120초) → 피고 반론(60초) → 최종 판결.
- **이미지 증거** — 스크린샷 첨부를 base64로 변환해 멀티모달 모델에 함께 전달합니다.
- **항소 & 배심원 투표** — 판결 후 30초 안에 `!항소`를 입력하면 서버 멤버 전체가 ⚖️/✅ 리액션으로 투표합니다.
- **누범 가중처벌** — 처벌 횟수를 `offenders.json`에 기록하고, 재범마다 타임아웃을 2배로 늘립니다 (30 → 60 → 120분…).
- **재판 중 잡담 차단** — 원고·피고 외의 발언은 자동 삭제됩니다.

---

## 🧠 작동 원리

### 재판 한 판의 흐름

```mermaid
sequenceDiagram
    autonumber
    actor P as 원고
    actor D as 피고
    participant B as 판사봇
    participant G as Groq LLM
    participant S as Discord 서버

    P->>B: 재판소 채널에 신고 내용 작성
    B->>G: 신고 의도 판단 요청 (YES / NO)
    G-->>B: YES
    B->>S: [신고 접수] 피고를 멘션하세요
    P->>B: @피고 멘션
    B->>S: 재판 개시 · 사건번호 발급 · 출석 확인 30초
    P->>B: 출석합니다
    D->>B: 출석합니다
    B->>S: 증거 제출 120초 시작
    P->>B: 증거 이미지 첨부 (base64 변환)
    P->>B: !판결
    B->>S: 피고 반론 60초 시작
    D->>B: 반론 진술 / 반증 이미지
    B->>G: 사건 개요 + 증거 이미지 + 반론 전달
    G-->>B: 판결문 (주문 · 사실관계 · 판단 · 적용 법조 · 선고)
    B->>S: 최종 판결문 게시 · 항소 안내 30초
    alt 항소 없음
        B->>S: 판결 확정 → 타임아웃 집행
    else 피고 또는 원고가 !항소
        B->>S: 배심원 투표 60초 (⚖️ 유죄 / ✅ 무죄)
        B->>S: 과반수 평결 → 형 집행 또는 무죄 확정
    end
```

### 재판 상태 기계

봇은 채널별로 `active_trials[channel_id]` 하나를 들고, 상태값에 따라 받아들이는 행동을 바꿉니다.

```mermaid
stateDiagram-v2
    [*] --> waiting_for_defendant: 신고 의도 감지
    waiting_for_defendant --> attendance: 피고 멘션 확인
    attendance --> waiting_for_evidence: 양측 출석 또는 30초 경과
    waiting_for_evidence --> defense_time: !판결 또는 120초 경과
    defense_time --> appeal_window: !최종판결 또는 60초 경과
    appeal_window --> executed: 30초 내 항소 없음
    appeal_window --> jury: !항소 접수
    jury --> executed: 과반수 평결
    executed --> [*]: 타임아웃 집행 또는 무죄 확정
```

### 타이머가 흐름을 굴립니다

재판은 사람이 끝까지 참여하지 않아도 진행됩니다. 각 단계마다 `asyncio` 타이머가 걸려 있어, 아무도 말하지 않으면 시간이 지나 다음 단계로 자동 전환됩니다.

| 단계 | 대기 시간 | 시간이 지나면 |
|---|---|---|
| 출석 확인 | 30초 | 불출석으로 기록하고 증거 제출로 진행 |
| 증거 제출 | 120초 | 피고 반론 시간으로 전환 |
| 피고 반론 | 60초 | 자동 선고 |
| 항소 접수 | 30초 | 판결 확정 및 형 집행 |
| 배심원 투표 | 60초 | 과반수로 평결 |

### 판결은 어떻게 "유죄"로 판정되나

1. 프롬프트에 **원고·피고의 출석 여부, 누범 횟수, 증거 이미지 장수, 피고 진술, 반증 이미지 장수**를 모두 넣습니다.
2. 판사 페르소나(냉철한 말투, 실제 판결문 형식, 정상참작 규칙, 실제 법조문 참고)를 시스템 프롬프트로 고정합니다.
3. 응답 텍스트에 **"유죄"가 있고 그 앞에 "무죄"가 없으면 유죄**로 판정합니다.
4. 유죄면 `record_offense()`로 횟수를 올리고 `BASE_TIMEOUT_MINUTES × 2^누범횟수` 만큼 `member.timeout()`을 호출합니다.

---

## 🗂️ 구조

```text
Discord-Judge-Bot/
├── README.md              # 이 문서
└── 판사봇/
    ├── judge_bot.py       # 봇 전체 로직 (설정 · AI 호출 · 재판 상태 · 명령어)
    ├── offenders.json     # 누범 기록 저장소 (누범 발생 시 갱신)
    └── README.md          # 폴더 안 안내문
```

---

## 🚀 설치 및 실행

### 1. 패키지 설치

```bash
pip install discord.py groq aiohttp
```

### 2. 설정 입력

`판사봇/judge_bot.py` 상단의 설정 구역을 수정합니다.

```python
DISCORD_TOKEN = "여기에_디스코드_봇_토큰_입력"
GROQ_API_KEY  = "여기에_GROQ_API_키_입력"
COURT_CHANNEL_NAME = "재판소"   # 재판이 열릴 채널 이름
BASE_TIMEOUT_MINUTES = 30       # 첫 처벌 기준 시간
```

### 3. 디스코드 봇 준비

1. [Discord Developer Portal](https://discord.com/developers/applications)에서 애플리케이션을 만듭니다.
2. **Bot** 탭에서 토큰을 복사합니다.
3. **Privileged Gateway Intents**에서 `MESSAGE CONTENT INTENT`, `SERVER MEMBERS INTENT`를 켭니다.
4. **OAuth2 → URL Generator**에서 아래 권한으로 초대 링크를 만듭니다.
   - `Read Messages / View Channels`
   - `Send Messages`
   - `Manage Messages`
   - `Add Reactions`
   - `Moderate Members` ⚠️ *타임아웃 집행에 필수*

### 4. Groq API 키

[Groq Console](https://console.groq.com/) 가입 → **API Keys**에서 생성합니다. 무료 티어로도 충분히 돌아갑니다.

### 5. 실행

```bash
cd 판사봇
python judge_bot.py
```

`⚖️ 판사봇 '...' 개정 준비 완료!` 가 찍히면 성공입니다.

---

## 📖 사용법

| 하고 싶은 것 | 방법 |
|---|---|
| 신고 시작 | `재판소` 채널에 신고 내용을 자유롭게 작성 (5자 이상) |
| 피고 지정 | `@유저명` 멘션 |
| 증거 제출 | 스크린샷 이미지 첨부 (png · jpg · jpeg · webp · gif) |
| 증거 제출 끝내기 | `!판결` |
| 바로 선고 | `!최종판결` |
| 판결에 불복 | 판결 후 30초 안에 `!항소` |
| 재판 강제 종료 *(관리자)* | `!재판취소` |
| 누범 기록 조회 *(관리자)* | `!누범조회` |

---

## 📅 프로젝트 정보

- **최초 작성일:** 2026년 2월 22일
- **개발자:** bigad2007
- **유지보수 상태:** ⛔ **완성된 상태로 배포되었습니다. 이후 업데이트·버그 수정 계획은 없습니다.**

> 버그 수정, 기능 추가, Pull Request는 받지 않습니다.
> 코드는 교육 및 참고 목적으로 자유롭게 읽고 활용하실 수 있습니다.

---

## ⚠️ 주의

- 이 봇은 **교육 시연용**입니다. 실제 법적 판단이나 처벌의 근거가 될 수 없습니다.
- AI 판결은 확률적입니다. 같은 사건도 표현에 따라 결과가 달라질 수 있습니다.
- 타임아웃은 되돌릴 수 없으니, 공개 서버에 그대로 적용하기 전에 테스트 서버에서 먼저 확인하세요.
- `offenders.json`에는 처벌받은 유저의 **디스코드 ID와 표시 이름**이 저장됩니다. 서버 운영 정책에 맞게 보관·삭제하세요.

---

<div align="center">

**⚖️ 온라인에서의 말과 행동은 현실에서 책임을 집니다.**

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 교육 및 연구 목적</sub>

</div>

<details>
<summary><b>🇺🇸 English</b></summary>

### Discord Judge Bot

An educational Discord bot that lets a server **experience the real weight of online abuse**. It detects a report in the court channel, runs a timed 5-step trial (attendance → evidence → defense → verdict → appeal), and has an AI judge apply **actual Korean criminal law** before enforcing a Discord timeout.

**Trial flow** — AI detects report intent → plaintiff mentions the defendant → 30s attendance → 120s evidence (screenshots are base64-encoded and sent to a multimodal model) → 60s defense → verdict written in real Korean court format → 30s appeal window → if appealed, a 60s server-wide jury vote (⚖️ guilty / ✅ not guilty) decides.

**Penalties** — a guilty verdict applies `30 minutes × 2^(prior offenses)` of timeout and records the offense in `offenders.json`.

| Action | Command |
|---|---|
| Start a report | Type freely in the court channel |
| Designate defendant | Mention `@user` |
| Submit evidence | Attach images |
| Finish evidence | `!판결` |
| Immediate verdict | `!최종판결` |
| Appeal | `!항소` within 30s |
| Force-cancel *(admin)* | `!재판취소` |
| Offense records *(admin)* | `!누범조회` |

**Setup** — `pip install discord.py groq aiohttp`, fill `DISCORD_TOKEN` / `GROQ_API_KEY` / `COURT_CHANNEL_NAME` at the top of `judge_bot.py`, enable Message Content + Server Members intents, grant `Moderate Members`, then `python judge_bot.py`.

> Educational demonstration only. AI verdicts are probabilistic and carry no legal force. This project is final and unmaintained.

</details>
