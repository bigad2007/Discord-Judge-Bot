<div align="center">

[English](README.md) · [한국어](README.ko.md) · **日本語** · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=DISCORD%20JUDGE%20BOT&fontSize=44&fontColor=00F5D4&desc=%E5%AE%9F%E3%81%AE%E6%B3%95%E5%BE%8B%E3%81%A7%E5%88%A4%E6%B1%BA%E3%81%99%E3%82%8BAI%E5%88%A4%E4%BA%8B%20%C2%B7%20%E6%95%99%E8%82%B2%E7%94%A8%E3%83%9C%E3%83%83%E3%83%88&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="DISCORD JUDGE BOT" width="100%" />

# ⚖️ Discord Judge Bot

**通報 → 出廷 → 証拠 → 反論 → AI判決 → タイムアウト執行まで、裁判一回を Discord の中で。**

<img src="https://img.shields.io/badge/Python-00F5D4?style=for-the-badge&logo=python&logoColor=000000" alt="Python" />
<img src="https://img.shields.io/badge/discord.py-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="discord.py" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9-%E5%85%AC%E9%96%8B%E6%B8%88-9B5DE5?style=for-the-badge&labelColor=000000" alt="Final" />

</div>

---

## 📌 プロジェクトについて

**判事ボット**は、オンラインコミュニティで起きる**サイバー暴力の深刻さを実際に体験させる教育用ボット**です。

暴言、仲間外れ、脅迫、詐欺、ハッキングといった行為は冗談では済まず、**実際の被害者に残る犯罪行為**です。このボットはその重さをサーバーの中でそのまま再現します。問題のあるメッセージを検知すると、**AI判事が韓国の実際の法律条文を適用して判決文を書き**、有罪が確定すれば**Discord のタイムアウト（隔離）を自動で執行**します。

> **処罰が目的ではありません。**
> オンラインでの言葉と行動がどんな結果になって返ってくるかを、体で経験させることが目的です。

---

## ⚠️ オンライン暴力の実際の処罰レベル

| 類型 | 関連法 | 最大刑 |
|---|---|---|
| 暴言 / 侮辱 | 刑法第311条 | 懲役1年または罰金200万ウォン |
| 名誉毀損 | 情報通信網法第70条 | 懲役3年または罰金3,000万ウォン |
| 脅迫 | 刑法第283条 | 懲役3年 |
| ハッキング / 個人情報侵害 | 情報通信網法第49条 | 懲役5年または罰金5,000万ウォン |
| 詐欺 | 刑法第347条 | 懲役10年 |
| 違法賭博 | 国民体育振興法違反 | 懲役5年 |

匿名が保証される空間でも、**法の前では同じように責任を負います。**

---

## ✨ 主な機能

- **AIによる通報意図の検知** — 「通報」という言葉がなくても、メッセージの意図を LLM が判断して裁判を開始します。
- **5段階の裁判** — 被告の指定 → 出廷確認（30秒）→ 証拠提出（120秒）→ 被告の反論（60秒）→ 最終判決。
- **画像証拠** — スクリーンショットを base64 に変換し、マルチモーダルモデルへ一緒に渡します。
- **控訴と陪審員投票** — 判決後30秒以内に `!항소` と入力すると、サーバーメンバー全員が ⚖️/✅ のリアクションで投票します。
- **累犯の加重処罰** — 処罰回数を `offenders.json` に記録し、再犯ごとにタイムアウトを2倍にします（30 → 60 → 120分…）。
- **裁判中の雑談ブロック** — 原告・被告以外の発言は自動で削除されます。

---

## 🧠 仕組み

### 裁判一回の流れ

```mermaid
sequenceDiagram
    autonumber
    actor P as 原告
    actor D as 被告
    participant B as 判事ボット
    participant G as Groq LLM
    participant S as Discord サーバー

    P->>B: 法廷チャンネルに通報内容を書く
    B->>G: 通報意図の判断を依頼 (YES / NO)
    G-->>B: YES
    B->>S: [通報受理] 被告をメンションしてください
    P->>B: @被告 をメンション
    B->>S: 裁判開始・事件番号発行・出廷確認30秒
    P->>B: 出廷します
    D->>B: 出廷します
    B->>S: 証拠提出120秒開始
    P->>B: 証拠画像を添付（base64変換）
    P->>B: !판결
    B->>S: 被告反論60秒開始
    D->>B: 反論の陳述 / 反証画像
    B->>G: 事件概要＋証拠画像＋反論を渡す
    G-->>B: 判決文（主文・事実関係・判断・適用条文・宣告）
    B->>S: 判決文を投稿・控訴案内30秒
    alt 控訴なし
        B->>S: 判決確定 → タイムアウト執行
    else 被告または原告が !항소
        B->>S: 陪審員投票60秒 (⚖️ 有罪 / ✅ 無罪)
        B->>S: 過半数の評決 → 刑の執行または無罪確定
    end
```

### 裁判の状態機械

ボットはチャンネルごとに `active_trials[channel_id]` を1つ持ち、状態値によって受け付ける行動を変えます。

```mermaid
stateDiagram-v2
    [*] --> waiting_for_defendant: 通報意図を検知
    waiting_for_defendant --> attendance: 被告のメンションを確認
    attendance --> waiting_for_evidence: 両者の出廷または30秒経過
    waiting_for_evidence --> defense_time: !판결 または120秒経過
    defense_time --> appeal_window: !최종판결 または60秒経過
    appeal_window --> executed: 30秒以内に控訴なし
    appeal_window --> jury: !항소 受理
    jury --> executed: 過半数の評決
    executed --> [*]: タイムアウト執行または無罪確定
```

### タイマーが流れを進めます

裁判は人が最後まで参加しなくても進みます。各段階に `asyncio` のタイマーが掛かっていて、誰も話さなければ時間が過ぎて次の段階へ自動的に移ります。

| 段階 | 待ち時間 | 時間が過ぎると |
|---|---|---|
| 出廷確認 | 30秒 | 不出廷として記録し、証拠提出へ |
| 証拠提出 | 120秒 | 被告の反論時間へ |
| 被告反論 | 60秒 | 自動で宣告 |
| 控訴受付 | 30秒 | 判決確定と刑の執行 |
| 陪審員投票 | 60秒 | 過半数で評決 |

### 判決がどう「有罪」になるか

1. プロンプトに**原告・被告の出廷有無、累犯回数、証拠画像の枚数、被告の陳述、反証画像の枚数**をすべて入れます。
2. 判事ペルソナ（冷静な口調、実際の判決文の形式、情状酌量のルール、実在の法条文の参照）をシステムプロンプトに固定します。
3. 応答テキストに **「유죄」があり、その前に「무죄」がなければ有罪** と判定します。
4. 有罪なら `record_offense()` で回数を増やし、`BASE_TIMEOUT_MINUTES × 2^累犯回数` だけ `member.timeout()` を呼びます。

---

## 🗂️ 構成

```text
Discord-Judge-Bot/
├── README.md              # この文書
└── 판사봇/
    ├── judge_bot.py       # ボット全体のロジック（設定・AI呼び出し・裁判状態・コマンド）
    ├── offenders.json     # 累犯記録の保存先（累犯発生時に更新）
    └── README.md          # フォルダ内の案内
```

---

## 🚀 インストールと実行

### 1. パッケージのインストール

```bash
pip install discord.py groq aiohttp
```

### 2. 設定の入力

`판사봇/judge_bot.py` 上部の設定ブロックを書き換えます。

```python
DISCORD_TOKEN = "Discord ボットのトークン"
GROQ_API_KEY  = "Groq API キー"
COURT_CHANNEL_NAME = "재판소"   # 裁判を開くチャンネル名
BASE_TIMEOUT_MINUTES = 30       # 初回処罰の基準時間
```

### 3. Discord ボットの準備

1. [Discord Developer Portal](https://discord.com/developers/applications) でアプリケーションを作成します。
2. **Bot** タブでトークンをコピーします。
3. **Privileged Gateway Intents** で `MESSAGE CONTENT INTENT`、`SERVER MEMBERS INTENT` をオンにします。
4. **OAuth2 → URL Generator** で次の権限の招待リンクを作ります。
   - `Read Messages / View Channels`
   - `Send Messages`
   - `Manage Messages`
   - `Add Reactions`
   - `Moderate Members` ⚠️ *タイムアウト執行に必須*

### 4. Groq API キー

[Groq Console](https://console.groq.com/) に登録し、**API Keys** で作成します。無料枠でも十分動きます。

### 5. 実行

```bash
cd 판사봇
python judge_bot.py
```

`⚖️ 판사봇 '...' 개정 준비 완료!` と出れば成功です。

---

## 📖 使い方

| やりたいこと | 方法 |
|---|---|
| 通報を始める | `재판소` チャンネルに通報内容を自由に書く（5文字以上） |
| 被告を指定 | `@ユーザー名` をメンション |
| 証拠を提出 | スクリーンショットを添付（png · jpg · jpeg · webp · gif） |
| 証拠提出を終える | `!판결` |
| すぐ宣告 | `!최종판결` |
| 判決に不服 | 判決後30秒以内に `!항소` |
| 裁判を強制終了 *(管理者)* | `!재판취소` |
| 累犯記録の照会 *(管理者)* | `!누범조회` |

---

## 📅 プロジェクト情報

- **初回作成日:** 2026年2月22日
- **開発者:** bigad2007
- **メンテナンス状態:** ⛔ **完成した状態で公開済み。今後の更新・バグ修正の予定はありません。**

> バグ修正、機能追加、Pull Request は受け付けません。
> コードは教育・参照目的で自由に読んで活用していただけます。

---

## ⚠️ 注意

- このボットは**教育デモ用**です。実際の法的判断や処罰の根拠にはなりません。
- AI の判決は確率的です。同じ事件でも表現によって結果が変わることがあります。
- タイムアウトは元に戻せないので、公開サーバーにそのまま適用する前にテストサーバーで確認してください。
- `offenders.json` には処罰されたユーザーの**Discord ID と表示名**が保存されます。サーバーの運営方針に合わせて保管・削除してください。

---

<div align="center">

**⚖️ オンラインでの言葉と行動は、現実で責任を負います。**

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 教育・研究目的</sub>

</div>
