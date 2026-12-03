<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=DISCORD%20JUDGE%20BOT&fontSize=44&fontColor=00F5D4&desc=An%20AI%20judge%20that%20rules%20on%20real%20law%20%C2%B7%20educational%20bot&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="DISCORD JUDGE BOT" width="100%" />

# ⚖️ Discord Judge Bot

**Report → attendance → evidence → defence → AI verdict → timeout enforcement. A full trial inside Discord.**

<img src="https://img.shields.io/badge/Python-00F5D4?style=for-the-badge&logo=python&logoColor=000000" alt="Python" />
<img src="https://img.shields.io/badge/discord.py-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="discord.py" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/Status-Final-9B5DE5?style=for-the-badge&labelColor=000000" alt="Final" />

</div>

---

## 📌 About

**Judge Bot** is an educational bot that lets a community **feel how serious online abuse actually is**.

Insults, exclusion, threats, fraud and hacking do not end as a joke — they are crimes that leave a real victim behind. This bot reproduces that weight inside a server: when it detects a problem message, an **AI judge applies real articles of Korean criminal law to write a verdict**, and once guilt is confirmed it **enforces a Discord timeout automatically**.

> **Punishment is not the point.**
> The point is to let people experience, first hand, what their words and actions online turn into.

---

## ⚠️ How online abuse is actually punished

| Type | Law | Maximum penalty |
|---|---|---|
| Insults / defamation of character | Criminal Act Art. 311 | Up to 1 year in prison or a 2 million KRW fine |
| Defamation | Information and Communications Network Act Art. 70 | Up to 3 years or a 30 million KRW fine |
| Threats | Criminal Act Art. 283 | Up to 3 years |
| Hacking / privacy violation | Information and Communications Network Act Art. 49 | Up to 5 years or a 50 million KRW fine |
| Fraud | Criminal Act Art. 347 | Up to 10 years |
| Illegal gambling | National Sports Promotion Act | Up to 5 years |

Even where anonymity is guaranteed, **the law holds you responsible all the same.**

---

## ✨ Main features

- **AI report detection** — even without the word "report", the LLM judges the intent of a message and opens a trial.
- **Five-step trial** — name the defendant → attendance check (30s) → evidence submission (120s) → defence (60s) → final verdict.
- **Image evidence** — screenshots are base64-encoded and sent to a multimodal model along with the case.
- **Appeal & jury vote** — type `!항소` within 30 seconds of a verdict and the whole server votes with ⚖️/✅ reactions.
- **Repeat-offence escalation** — penalty counts are recorded in `offenders.json` and each repeat doubles the timeout (30 → 60 → 120 minutes…).
- **Chat lockdown during trial** — anything said by someone other than plaintiff or defendant is deleted.

---

## 🧠 How it works

### The flow of one trial

```mermaid
sequenceDiagram
    autonumber
    actor P as Plaintiff
    actor D as Defendant
    participant B as Judge Bot
    participant G as Groq LLM
    participant S as Discord server

    P->>B: writes the report in the court channel
    B->>G: is this a report? (YES / NO)
    G-->>B: YES
    B->>S: [report received] mention the defendant
    P->>B: mentions @defendant
    B->>S: trial opened · case number · 30s attendance
    P->>B: I am present
    D->>B: I am present
    B->>S: 120s evidence window starts
    P->>B: attaches evidence image (base64)
    P->>B: !판결
    B->>S: 60s defence window starts
    D->>B: statement / counter-evidence image
    B->>G: case summary + evidence images + defence
    G-->>B: verdict (order · facts · reasoning · articles applied · sentence)
    B->>S: posts the verdict · 30s appeal window
    alt no appeal
        B->>S: verdict final → timeout enforced
    else plaintiff or defendant types !항소
        B->>S: 60s jury vote (⚖️ guilty / ✅ not guilty)
        B->>S: majority decision → sentence or acquittal
    end
```

### Trial state machine

The bot keeps one `active_trials[channel_id]` per channel and changes which actions it accepts according to the state.

```mermaid
stateDiagram-v2
    [*] --> waiting_for_defendant: report intent detected
    waiting_for_defendant --> attendance: defendant mentioned
    attendance --> waiting_for_evidence: both present or 30s passed
    waiting_for_evidence --> defense_time: !판결 or 120s passed
    defense_time --> appeal_window: !최종판결 or 60s passed
    appeal_window --> executed: no appeal within 30s
    appeal_window --> jury: !항소 received
    jury --> executed: majority decision
    executed --> [*]: timeout enforced or acquitted
```

### Timers drive the flow

A trial proceeds even if nobody stays to the end. Each step has an `asyncio` timer, so if no one speaks the trial moves on by itself.

| Step | Wait | When it expires |
|---|---|---|
| Attendance | 30s | Record as absent, go to evidence |
| Evidence | 120s | Move to the defence |
| Defence | 60s | Sentencing runs automatically |
| Appeal | 30s | Verdict final, sentence enforced |
| Jury vote | 60s | Majority decides |

### How a verdict becomes "guilty"

1. The prompt carries **whether plaintiff and defendant attended, the repeat-offence count, how many evidence images, the defence statement, and how many counter-evidence images**.
2. A judge persona is fixed in the system prompt — cold tone, real verdict format, mitigation rules, references to actual statutes.
3. In the response, **if "유죄" (guilty) appears and no "무죄" (not guilty) appears before it**, the verdict is guilty.
4. On guilt, `record_offense()` increments the count and `member.timeout()` is called for `BASE_TIMEOUT_MINUTES × 2^prior offenses`.

---

## 🗂️ Structure

```text
Discord-Judge-Bot/
├── README.md              # this document
└── 판사봇/
    ├── judge_bot.py       # all bot logic (config · AI calls · trial state · commands)
    ├── offenders.json     # repeat-offence records (written on each offence)
    └── README.md          # note for the folder
```

---

## 🚀 Setup

### 1. Install packages

```bash
pip install discord.py groq aiohttp
```

### 2. Fill in the config

Edit the config block at the top of `판사봇/judge_bot.py`.

```python
DISCORD_TOKEN = "your_discord_bot_token"
GROQ_API_KEY  = "your_groq_api_key"
COURT_CHANNEL_NAME = "재판소"   # channel where trials open
BASE_TIMEOUT_MINUTES = 30       # timeout for a first offence
```

### 3. Prepare the Discord bot

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Copy the token from the **Bot** tab.
3. Enable `MESSAGE CONTENT INTENT` and `SERVER MEMBERS INTENT` under **Privileged Gateway Intents**.
4. Build an invite link under **OAuth2 → URL Generator** with these permissions:
   - `Read Messages / View Channels`
   - `Send Messages`
   - `Manage Messages`
   - `Add Reactions`
   - `Moderate Members` ⚠️ *required to enforce timeouts*

### 4. Groq API key

Sign up at the [Groq Console](https://console.groq.com/), then create one under **API Keys**. The free tier is enough.

### 5. Run

```bash
cd 판사봇
python judge_bot.py
```

If you see `⚖️ 판사봇 '...' 개정 준비 완료!`, it is up.

---

## 📖 Commands

| What you want | How |
|---|---|
| Start a report | Write freely in the `재판소` channel (at least 5 characters) |
| Name the defendant | Mention `@user` |
| Submit evidence | Attach a screenshot (png · jpg · jpeg · webp · gif) |
| Finish evidence | `!판결` |
| Verdict right away | `!최종판결` |
| Contest a verdict | `!항소` within 30 seconds |
| Force-cancel a trial *(admin)* | `!재판취소` |
| Look up offence records *(admin)* | `!누범조회` |

---

## 📅 Project info

- **First written:** 22 February 2026
- **Author:** bigad2007
- **Maintenance:** ⛔ **Released as a finished project. No further updates or bug fixes are planned.**

> Bug reports, feature requests and pull requests are not accepted.
> The code is free to read and learn from for educational and reference purposes.

---

## ⚠️ Caveats

- This bot is an **educational demonstration**. It cannot be the basis of a real legal judgment or punishment.
- AI verdicts are probabilistic. The same case can come out differently depending on phrasing.
- A timeout cannot be undone, so test on a test server before applying it to a public one.
- `offenders.json` stores the **Discord IDs and display names** of punished users. Retain and delete it according to your server's policy.

---

<div align="center">

**⚖️ What you say and do online has consequences in the real world.**

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · educational and research purposes</sub>

</div>
