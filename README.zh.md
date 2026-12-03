<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=DISCORD%20JUDGE%20BOT&fontSize=44&fontColor=00F5D4&desc=%E7%94%A8%E7%9C%9F%E5%AE%9E%E6%B3%95%E5%BE%8B%E5%88%A4%E5%86%B3%E7%9A%84AI%E6%B3%95%E5%AE%98%20%C2%B7%20%E6%95%99%E8%82%B2%E7%94%A8%E6%9C%BA%E5%99%A8%E4%BA%BA&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="DISCORD JUDGE BOT" width="100%" />

# ⚖️ Discord Judge Bot

**举报 → 出庭 → 证据 → 辩护 → AI 判决 → 禁言执行，一场完整审判都在 Discord 里完成。**

<img src="https://img.shields.io/badge/Python-00F5D4?style=for-the-badge&logo=python&logoColor=000000" alt="Python" />
<img src="https://img.shields.io/badge/discord.py-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="discord.py" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E5%B7%B2%E5%AE%8C%E6%88%90-9B5DE5?style=for-the-badge&labelColor=000000" alt="Final" />

</div>

---

## 📌 项目介绍

**法官机器人**是一个教育用机器人，让人**亲身感受网络暴力有多严重**。

辱骂、孤立、威胁、诈骗、黑客攻击这些行为不会止于玩笑，而是**会留在真实受害者身上的犯罪行为**。这个机器人把那份重量原样还原在服务器里：检测到问题消息后，**AI 法官援引韩国真实法律条文写出判决书**，一旦有罪确定就**自动执行 Discord 禁言**。

> **处罚不是目的。**
> 目的是让人亲身经历，网络上的言行会变成什么结果回来。

---

## ⚠️ 网络暴力的真实处罚水平

| 类型 | 相关法律 | 最高刑罚 |
|---|---|---|
| 辱骂 / 侮辱 | 刑法第 311 条 | 1 年以下有期徒刑或 200 万韩元以下罚金 |
| 名誉毁损 | 信息通信网法第 70 条 | 3 年以下有期徒刑或 3000 万韩元以下罚金 |
| 威胁 | 刑法第 283 条 | 3 年以下有期徒刑 |
| 黑客 / 侵害个人信息 | 信息通信网法第 49 条 | 5 年以下有期徒刑或 5000 万韩元以下罚金 |
| 诈骗 | 刑法第 347 条 | 10 年以下有期徒刑 |
| 非法赌博 | 违反国民体育振兴法 | 5 年以下有期徒刑 |

即使在保证匿名的空间里，**在法律面前也一样要负责**。

---

## ✨ 主要功能

- **AI 举报意图识别** — 没有"举报"两个字，LLM 也能判断消息意图并开庭。
- **五步审判** — 指定被告 → 出庭确认（30 秒）→ 提交证据（120 秒）→ 被告辩护（60 秒）→ 最终判决。
- **图片证据** — 截图转成 base64 一起送进多模态模型。
- **上诉与陪审团投票** — 判决后 30 秒内输入 `!항소`，全服成员用 ⚖️/✅ 反应投票。
- **累犯加重** — 处罚次数记录在 `offenders.json`，每次再犯禁言时间翻倍（30 → 60 → 120 分钟…）。
- **审判中禁止闲聊** — 原告、被告以外的人发言会被自动删除。

---

## 🧠 工作原理

### 一场审判的流程

```mermaid
sequenceDiagram
    autonumber
    actor P as 原告
    actor D as 被告
    participant B as 法官机器人
    participant G as Groq LLM
    participant S as Discord 服务器

    P->>B: 在法庭频道写下举报内容
    B->>G: 判断是否为举报 (YES / NO)
    G-->>B: YES
    B->>S: [举报受理] 请 @ 被告
    P->>B: 提及 @被告
    B->>S: 开庭 · 生成案号 · 出庭确认 30 秒
    P->>B: 我已出庭
    D->>B: 我已出庭
    B->>S: 证据提交 120 秒开始
    P->>B: 附上证据图片（转 base64）
    P->>B: !판결
    B->>S: 被告辩护 60 秒开始
    D->>B: 辩护陈述 / 反证图片
    B->>G: 案件概要 + 证据图片 + 辩护
    G-->>B: 判决书（主文 · 事实关系 · 判断 · 适用条文 · 宣判）
    B->>S: 发布判决书 · 上诉提示 30 秒
    alt 无上诉
        B->>S: 判决确定 → 执行禁言
    else 被告或原告输入 !항소
        B->>S: 陪审团投票 60 秒 (⚖️ 有罪 / ✅ 无罪)
        B->>S: 多数决 → 执行刑罚或无罪确定
    end
```

### 审判状态机

机器人按频道保存一个 `active_trials[channel_id]`，根据状态值改变接受哪些行为。

```mermaid
stateDiagram-v2
    [*] --> waiting_for_defendant: 检测到举报意图
    waiting_for_defendant --> attendance: 确认被告被提及
    attendance --> waiting_for_evidence: 双方出庭或 30 秒过去
    waiting_for_evidence --> defense_time: !판결 或 120 秒过去
    defense_time --> appeal_window: !최종판결 或 60 秒过去
    appeal_window --> executed: 30 秒内无上诉
    appeal_window --> jury: 收到 !항소
    jury --> executed: 多数决
    executed --> [*]: 执行禁言或无罪确定
```

### 计时器推动流程

即使没人陪到最后，审判也会继续。每个阶段都挂着一个 `asyncio` 计时器，没人说话，时间一到就自动进入下一阶段。

| 阶段 | 等待 | 时间到了之后 |
|---|---|---|
| 出庭确认 | 30 秒 | 记为缺席，进入证据提交 |
| 证据提交 | 120 秒 | 转入被告辩护 |
| 被告辩护 | 60 秒 | 自动宣判 |
| 上诉受理 | 30 秒 | 判决确定并执行刑罚 |
| 陪审团投票 | 60 秒 | 按多数决 |

### 判决怎么判成"有罪"

1. 提示词里带上**原告与被告是否出庭、累犯次数、证据图片张数、被告陈述、反证图片张数**。
2. 用系统提示词固定法官人格（冷静口吻、真实判决书格式、酌量规则、引用真实法条）。
3. 如果回复里有 **"유죄"（有罪），且它前面没有"무죄"（无罪）** ，就判为有罪。
4. 有罪时用 `record_offense()` 增加次数，并按 `BASE_TIMEOUT_MINUTES × 2^累犯次数` 调用 `member.timeout()`。

---

## 🗂️ 目录结构

```text
Discord-Judge-Bot/
├── README.md              # 本文档
└── 판사봇/
    ├── judge_bot.py       # 机器人全部逻辑（配置 · AI 调用 · 审判状态 · 命令）
    ├── offenders.json     # 累犯记录（有再犯时更新）
    └── README.md          # 文件夹内说明
```

---

## 🚀 安装与运行

### 1. 安装依赖

```bash
pip install discord.py groq aiohttp
```

### 2. 填写配置

修改 `판사봇/judge_bot.py` 顶部的配置区。

```python
DISCORD_TOKEN = "这里填 Discord 机器人令牌"
GROQ_API_KEY  = "这里填 Groq API 密钥"
COURT_CHANNEL_NAME = "재판소"   # 开庭的频道名
BASE_TIMEOUT_MINUTES = 30       # 首次处罚的基准时间
```

### 3. 准备 Discord 机器人

1. 在 [Discord Developer Portal](https://discord.com/developers/applications) 创建应用。
2. 在 **Bot** 页面复制令牌。
3. 在 **Privileged Gateway Intents** 里打开 `MESSAGE CONTENT INTENT`、`SERVER MEMBERS INTENT`。
4. 在 **OAuth2 → URL Generator** 里用以下权限生成邀请链接。
   - `Read Messages / View Channels`
   - `Send Messages`
   - `Manage Messages`
   - `Add Reactions`
   - `Moderate Members` ⚠️ *执行禁言必需*

### 4. Groq API 密钥

注册 [Groq Console](https://console.groq.com/) → 在 **API Keys** 创建。免费额度就够用。

### 5. 运行

```bash
cd 판사봇
python judge_bot.py
```

看到 `⚖️ 판사봇 '...' 개정 준비 완료!` 就成功了。

---

## 📖 用法

| 想做的事 | 方法 |
|---|---|
| 开始举报 | 在 `재판소` 频道自由写下举报内容（5 字以上） |
| 指定被告 | 提及 `@用户名` |
| 提交证据 | 附上截图（png · jpg · jpeg · webp · gif） |
| 结束证据提交 | `!판결` |
| 立即宣判 | `!최종판결` |
| 不服判决 | 判决后 30 秒内 `!항소` |
| 强制结束审判 *(管理员)* | `!재판취소` |
| 查询累犯记录 *(管理员)* | `!누범조회` |

---

## 📅 项目信息

- **初版日期：** 2026 年 2 月 22 日
- **开发者：** bigad2007
- **维护状态：** ⛔ **以完成状态发布，之后没有更新或修 bug 的计划。**

> 不接受 bug 修复、功能追加和 Pull Request。
> 代码可自由阅读，用于教育和参考目的。

---

## ⚠️ 注意

- 这个机器人是**教育演示用**，不能作为真实法律判断或处罚的依据。
- AI 判决是概率性的，同样的事件换个说法结果也可能不同。
- 禁言无法撤销，在公开服务器上使用前请先在测试服务器确认。
- `offenders.json` 会保存被处罚用户的 **Discord ID 和显示名**，请按服务器运营方针保管和删除。

---

<div align="center">

**⚖️ 网络上的言行，在现实里是要负责的。**

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 教育与研究目的</sub>

</div>
