<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6c5ce7,100:26A5E4&height=180&section=header&text=Ronny&fontSize=60&fontColor=ffffff&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&center=true&width=500&lines=Backend+developer;Telegram+bots+in+production;Go+%C2%B7+Rust+%C2%B7+Python+%C2%B7+Node.js" />

<img src="https://skillicons.dev/icons?i=go,rust,python,nodejs,mongodb,postgres,linux,js,html,css" alt="Go, Rust, Python, Node.js, MongoDB, PostgreSQL, Linux, JavaScript, HTML, CSS" />

**🌐 Language:** [Español](README.md) · English

</div>

Self-taught backend developer based in Guayaquil, Ecuador. I build, deploy and maintain Telegram bots in production: from the code to the server.

## Stack

- **Go:** Telegram Bot API, `net/http`, MongoDB Go Driver, gg
- **Rust:** Tokio, Frankenstein, Serde, MongoDB Rust Driver
- **Python:** Pyrogram, Kurigram, Telethon, PyTgCalls
- **Node.js:** Telegraf
- **Databases:** MongoDB, PostgreSQL
- **AI:** multiple language model providers, voice (TTS) and transcription (Whisper)
- **Infrastructure:** Linux VPS, deployment, backups and monitoring
- **Cloudflare:** Workers, KV, D1 and Cron Triggers
- **Frontend:** HTML, CSS, JavaScript

## Darkangel Bots
A network of Telegram bots covering moderation, music, games and social interaction. I maintain the bots, the servers and the website on my own.

| Bot | What it does | What I did |
|---|---|---|
| [Akami](https://t.me/AkamiXbot) · [Docs](https://darkangelbots.dev/akami/akami) | Group moderation and administration | Async rewrite of [FallenRobot](https://github.com/AnonymousX1025/FallenRobot) (MIT): per-group roles, antiflood, federations and an AI chatbot |
| [Bocchi Music](https://t.me/BocchiXmusicbot) · [Docs](https://darkangelbots.dev/bocchi/bocchi) | Music and video in group voice chats | Rewrite of [AnonXMusic](https://github.com/AnonymousX1025/AnonXMusic) (MIT): up to 5 assistant accounts, resource limits for a shared VPS, backups and monitoring |
| [Sayomi Whisper](https://t.me/SayomiXwhisperbot) · [Docs](https://darkangelbots.dev/sayomi/sayomi) · [Technical details](PROYECTOS.en.md#sayomi-whisper) | Whispers and privacy in Telegram chats | I rewrote the bot in **Rust** with inline mode, read receipts and view-once messages. |
| [Diosa Moon](https://t.me/Diosamoonbot) · [Docs](https://darkangelbots.dev/diosamoon/diosamoon) | Community with games and birthdays | Quiz-based lineages with rankings, per-timezone birthdays, games that resume after restarts |
| [Moon Confesiones](https://t.me/MoonConfesiones_bot) · [Docs](https://darkangelbots.dev/moonconfesiones/moonconfesiones) | Anonymous confessions with moderation | Admin approval flow, media with quote support, Telegram Stars donations, daily backups |
| [Mephisto Ryu](https://t.me/MephistoRyu_Bot) · [Docs](https://darkangelbots.dev/mephisto/mephisto) | Role-play game with an economy | Economy, 20+ multiplayer games, mini apps, a custom API on a separate server, migration from MongoDB Atlas to a self-hosted server |
| [Vesta](https://t.me/Orusvesta_bot) · [Docs](https://darkangelbots.dev/vesta/vesta) · [Technical details](PROYECTOS.en.md#vesta) | Horoscopes and birth charts | I rewrote the bot and API in **Go**. The four-language mini app uses custom astronomical calculations and includes an AI astrologer. |
| [Puchu](https://t.me/Puchuflusbot) · [Docs](https://darkangelbots.dev/puchu/puchu) | Games and economy | Inherited codebase that I maintain and develop: turn-based games, shop, rankings and World Cup 2026 betting |
| [Vorath](https://t.me/Vorath_bot) | Retro game library | Telegram mini app opened with `/arcade`, lightweight mode for low-end devices, backups and in-chat updates |

> For several bots, the idea and design come from other team members; the programming and the server are mine. I received Puchu already built and I handle its maintenance and improvements.

## Production infrastructure · Heartbeat v2

I designed and operate a distributed monitoring system across four Linux VPS instances. Heartbeat v2 health signals come from real application and Telegram connectivity checks, rather than relying solely on whether a process exists.

```mermaid
flowchart TD
    VPS["4 Linux VPS<br/>Go · Rust · Python · Node.js<br/>PM2 / Screen"]
    V2["8 bots · Heartbeat v2"]
    V1["2 bots · KV status source"]
    GIT["GitHub · reviewed changes"]
    WORKER["Cloudflare Workers · Heartbeat API"]
    D1[("D1 · latest valid observation")]
    KV[("KV · legacy + maintenance")]
    STATE["Hybrid status resolver"]
    WEB["Public status page"]
    CRON["Cron · publishes changes only"]
    TG["Telegram · pinned status message"]
    EDITOR["Premium emoji reconciliation<br/>Same message · rate-limit backoff"]

    VPS --> V2
    VPS --> V1
    V2 --> WORKER
    V1 --> WORKER
    GIT -->|Automatic Worker deploy| WORKER
    WORKER -->|v2| D1
    WORKER -->|v1| KV
    D1 --> STATE
    KV --> STATE
    STATE --> WEB
    STATE --> CRON
    CRON --> TG
    TG -->|"MTProto edit event"| EDITOR
    EDITOR -.-> TG

    classDef runtime fill:#4338ca,stroke:#a5b4fc,color:#fff
    classDef cloud fill:#9a3412,stroke:#fdba74,color:#fff
    classDef data fill:#166534,stroke:#86efac,color:#fff
    classDef output fill:#075985,stroke:#7dd3fc,color:#fff
    classDef control fill:#374151,stroke:#9ca3af,color:#fff
    class VPS,V2,V1 runtime
    class WORKER,STATE,CRON cloud
    class D1,KV data
    class WEB,TG,EDITOR output
    class GIT control
```

| Metric | Implementation |
|---|---|
| Monitoring scope | 10 bots across 4 VPS |
| Heartbeat v2 | 8 migrated bots; 2 remain on legacy KV |
| v2 expiration | 3 min (previously 45 min) |
| Telegram updates | Existing message edited only on a change; 2-min scheduler |

**Reliability:** authenticated heartbeats, atomic D1 upserts with write throttling, explicit unknown states on missing telemetry, maintenance overrides, and persistent Telegram FloodWait backoff. A controlled Sayomi outage and recovery verified the public page, Telegram message, and Premium emoji restoration end to end. The 3-minute expiry is a health threshold, not an end-to-end notification SLA. Legacy signals are retained during the transition to support rollback.

**[Live status page](https://darkangelbots.dev/estado)**

## Highlights
- **Custom monitoring on Cloudflare** (Workers, KV, D1, Cron): restart-loop detection, availability history and a [public status page](https://darkangelbots.dev/estado)
- **Data consistency:** MongoDB transactions, atomic updates and per-user locks to prevent bets, ads and quotas from being charged twice
- **Mini app security:** HMAC verification of Telegram's `initData` and rewards always decided by the server
- **Resilience:** automatic backups, graceful shutdown and games that resume after a restart
- **AI with fallback:** provider chain with key rotation and automatic failover when one goes down
- **Migration from MongoDB Atlas to a self-hosted server** and a separate API on a private network (Mephisto Ryu)

📄 **[Full technical details and solved problems →](PROYECTOS.en.md)**

<div align="center">

<a href="https://darkangelbots.dev/estado"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdarkangelbots.dev%2Fstatus.json&query=%24.activos&label=Active%20bots&color=2ecc71&style=for-the-badge&logo=statuspage&logoColor=white" /></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ronnypro1/ronnypro1/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ronnypro1/ronnypro1/output/snake.svg" />
  <img alt="Animated contribution graph" src="https://raw.githubusercontent.com/ronnypro1/ronnypro1/output/snake.svg" />
</picture>

</div>

> My production code lives in private repositories. If you are a recruiter or evaluating my work, message me and I will give you read access.

## Certifications
<p>
  <a href="https://www.freecodecamp.org/certification/rn_ny/responsive-web-design-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-Responsive%20Web%20Design-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Responsive Web Design Certification from freeCodeCamp" />
  </a>
  <a href="https://www.freecodecamp.org/certification/rn_ny/javascript-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-JavaScript-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="JavaScript Certification from freeCodeCamp" />
  </a>
</p>
<p>
  <a href="https://www.freecodecamp.org/certification/rn_ny/relational-databases-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-Relational%20Database-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Relational Database Certification from freeCodeCamp" />
  </a>
  <a href="https://www.freecodecamp.org/certification/rn_ny/back-end-development-and-apis-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-Back%20End%20Development%20and%20APIs-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Back End Development and APIs Certification from freeCodeCamp" />
  </a>
</p>
<p>
  <a href="https://www.freecodecamp.org/certification/rn_ny/python-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-Python-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Python Certification from freeCodeCamp" />
  </a>
  <a href="https://www.freecodecamp.org/certification/rn_ny/front-end-development-libraries-v9">
    <img src="https://img.shields.io/badge/freeCodeCamp-Front%20End%20Libraries-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Front End Development Libraries Certification from freeCodeCamp" />
  </a>
</p>
<p>
  <a href="https://www.freecodecamp.org/certification/rn_ny/foundational-c-sharp-with-microsoft">
    <img src="https://img.shields.io/badge/freeCodeCamp-Foundational%20C%23%20with%20Microsoft-0a0a23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="Foundational C# Certification with Microsoft from freeCodeCamp" />
  </a>
</p>

### MongoDB
<p>
  <a href="https://www.credly.com/badges/0c81b444-4779-4476-ac05-e5d35d39dc4b/public_url">
    <img src="https://img.shields.io/badge/MongoDB-CRUD%20Operations-00684A?style=for-the-badge&logo=mongodb&logoColor=white" alt="CRUD Operations in MongoDB badge" />
  </a>
  <a href="https://www.credly.com/badges/7ac4082c-173a-44bb-a0f2-c031af288f77/public_url">
    <img src="https://img.shields.io/badge/MongoDB-Relational%20to%20Document%20Model-00684A?style=for-the-badge&logo=mongodb&logoColor=white" alt="From Relational Model (SQL) to MongoDB's Document Model badge" />
  </a>
</p>
<p>
  <a href="https://www.credly.com/badges/0222ca23-4923-4c25-ac6f-367ed5bdc5d3/public_url">
    <img src="https://img.shields.io/badge/MongoDB-Advanced%20Schema%20Design-00684A?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB Advanced Schema Design Patterns and Anti-patterns badge" />
  </a>
  <a href="https://www.credly.com/badges/8713736b-f092-4dfb-9ee3-a6cc08f4ab51/public_url">
    <img src="https://img.shields.io/badge/MongoDB-Aggregation%20Fundamentals-00684A?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB Aggregation Fundamentals badge" />
  </a>
</p>

### Harvard CS50
<p>
  <a href="https://cs50.harvard.edu/certificates/a337edb5-436d-45df-97e0-f5324645d17c">
    <img src="https://img.shields.io/badge/Harvard%20CS50-Cybersecurity-A51C30?style=for-the-badge" alt="Harvard CS50 Cybersecurity Certificate" />
  </a>
</p>

## Contact
<div align="center">

<a href="https://darkangelbots.dev/"><img src="https://img.shields.io/badge/Web-darkangelbots.dev-6c5ce7?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
<a href="https://t.me/darkangeldev"><img src="https://img.shields.io/badge/Telegram-@darkangeldev-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" /></a>
<a href="mailto:contacto@darkangelbots.dev"><img src="https://img.shields.io/badge/Email-contacto@darkangelbots.dev-ea4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer" />

</div>
