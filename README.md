<div align="center">

<!-- ═══════════════════════ HEADER ═══════════════════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:030712,45:0b0b24,100:2a0a3d&height=230&section=header&text=Majid%20Shahbaz&fontSize=64&fontColor=FFFFFF&fontAlignY=36&desc=AI%20Security%20%C2%B7%20On-Device%20LLMs%20%C2%B7%20Edge%20Cloud%20%C2%B7%20Mobile&descAlignY=57&descSize=18&descColor=22D3EE&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=22D3EE&center=true&vCenter=true&width=720&height=52&lines=Teaching+models+to+spot+prompt+injection;LoRA+from+scratch+in+PyTorch;LLMs+that+keep+working+offline;Deep+RL+agents+that+move+pods+before+they+fail;AI+agents+with+eyes+inside+live+apps;Rust+vaults+%C2%B7+AES-256-GCM+%C2%B7+Argon2;500K%2B+downloads+on+Google+Play" alt="Typing SVG" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-22D3EE?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0a0a1a)](https://portfolio-two-bay-56.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Majid%20Shahbaz-0a0a1a?style=for-the-badge&logo=linkedin&logoColor=0A66C2&labelColor=030712)](https://www.linkedin.com/in/majid-shahbaz-2042b317b/)
[![Medium](https://img.shields.io/badge/Medium-8K%2B%20readers-0a0a1a?style=for-the-badge&logo=medium&logoColor=22D3EE&labelColor=030712)](https://medium.com/@majidshahbaz75)
[![Play Store](https://img.shields.io/badge/Play%20Store-500K%2B%20Downloads-0a0a1a?style=for-the-badge&logo=googleplay&logoColor=34A853&labelColor=030712)](https://play.google.com/store/apps/details?id=com.boys.Wallpaper.Walls.and.Papers)

</div>

<br/>

<table>
<tr>
<td width="58%" valign="top">

### `> whoami`

I'm a **software engineer turned AI-systems researcher**, based in **Dublin** 🇮🇪.

I build AI that is **fast, private and hard to fool**: language models that run *on the device*, agents that act on live software, and detectors that catch the attacks aimed at them.

- 🎓 **MSc Cloud Computing** (NCI Dublin): deep-RL agent for proactive pod migration on Amazon EKS. A paper is in preparation.
- 🛡️ **AI security:** prompt-injection detection with LoRA fine-tuning. Detectors look great in-distribution, then flag ~89% of harmless prompts on unseen data. Finding *that* is the fun part.
- 📱 **2.5 years shipping Android**, including penetration-tested security apps and a 500K+ download app.
- ✍️ **Seven articles, 8K+ readers**, on Compose, AI agents and LLM engineering.

</td>
<td width="42%" valign="top">

### `> now`

```yaml
researching:
  - prompt injection in tool-using agents
  - on-device & hybrid LLM security
  - robustness of learned agents
building:
  - Nox: privacy-first night-out app
  - GlassKit: Liquid Glass for CMP
off-screen:
  - table tennis 🏓
```

</td>
</tr>
</table>

<div align="center">

| 🛡️ AI Security | 🧠 On-Device AI | ☸️ Edge Cloud + RL | 📱 Mobile | 🦀 Systems |
|:---:|:---:|:---:|:---:|:---:|
| Prompt injection · LoRA · PyTorch | LiteRT · Gemma · Offline-first | PPO · Kubernetes · EKS | Compose · CMP · Flutter | Rust · AES-GCM · Fuzzing |

</div>

<!-- ═══════════════════════ FEATURED RESEARCH ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20Research%20%26%20AI%20Security&fontSize=22&fontColor=22D3EE&fontAlign=50&fontAlignY=55" />

### 🛡️ [Prompt-Injection Detection with LoRA](https://github.com/Majid460/prompt-injection-lora)
> `PyTorch` · `LoRA (from scratch)` · `Transformers` · `pandas` · `5-seed evaluation`

Can a model fine-tuned on **0.11 % of its weights** catch prompt-injection attacks, and does it hold up on attacks it has never seen?

<table>
<tr>
<td width="55%" valign="top">

- **LoRA implemented from scratch** in plain PyTorch, with unit tests for init, gradients and weight merging
- Compared with **TF-IDF**, **frozen-encoder transfer learning** and **full fine-tuning**
- LoRA reaches **F1 0.945** vs **0.963** for full fine-tuning, with a **0.6 MB** adapter instead of a ~540 MB model
- On an **unseen jailbreak dataset**, *every* detector drops to ~0.70 F1. Error analysis traces this to a length shortcut.

</td>
<td width="45%" valign="top">

| Method | Trainable | F1 |
|---|---:|---:|
| TF-IDF + LogReg | 12K | 0.903 |
| Frozen encoder | 1.5K | 0.923 |
| **LoRA (r=8)** | **149K** | **0.945** |
| Full fine-tune | 134.7M | 0.963 |

</td>
</tr>
</table>

![PyTorch](https://img.shields.io/badge/PyTorch-LoRA-0a0a1a?style=flat-square&logo=pytorch&logoColor=EE4C2C&labelColor=030712)
![HF](https://img.shields.io/badge/Transformers-DistilBERT-0a0a1a?style=flat-square&logo=huggingface&logoColor=FFD21E&labelColor=030712)
![Security](https://img.shields.io/badge/AI%20Security-Prompt%20Injection-0a0a1a?style=flat-square&labelColor=030712&color=F43F5E)

---

### ☸️ [Proactive Hardware-Aware Pod Migration with Deep RL](https://github.com/Majid460/proactive-pod-migration-drl) · *MSc thesis*
> `Python` · `TensorFlow/Keras` · `PPO` · `Amazon EKS` · `Prometheus` · `pandas`

A **PPO actor-critic agent** that watches node and pod telemetry and moves latency-sensitive pods to a better node **before** they hit a bottleneck. It runs live in-cluster behind guardrails: confidence thresholds, SLA checks, cooldowns and rule-based overrides.

```mermaid
flowchart LR
    P["📈 Prometheus<br/>node + pod metrics"] --> D["🧹 pandas pipeline<br/>clean · scale · encode"]
    D --> A["🧠 PPO agent<br/>actor-critic"]
    A --> G{"🛡️ Guardrails<br/>confidence · SLA · cooldown"}
    G -- MIGRATE --> E["🚚 Executor<br/>best-fit node"]
    G -- STAY --> S(("✓"))
    E --> K["☸️ Amazon EKS"]
    K --> P
    style P fill:#0b0b24,stroke:#22D3EE,color:#fff
    style D fill:#0b0b24,stroke:#22D3EE,color:#fff
    style A fill:#2a0a3d,stroke:#A78BFA,color:#fff
    style G fill:#2a0a3d,stroke:#F43F5E,color:#fff
    style E fill:#0b0b24,stroke:#22D3EE,color:#fff
    style K fill:#0b0b24,stroke:#326CE5,color:#fff
    style S fill:#030712,stroke:#34D399,color:#34D399
```

Reported in the thesis evaluation: **−67.8 % response time**, **−90 % migration downtime** and **−63.8 % SLA violations** vs the Kubernetes default. Source code will be released with the paper. [▶ Demo video](https://youtu.be/hhR3-A6RFAE)

<!-- ═══════════════════════ ON-DEVICE AI ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20On-Device%20AI%20%26%20Agents&fontSize=22&fontColor=A78BFA&fontAlign=50&fontAlignY=55" />

### 🧠 [Memo: Offline-Resilient LLM Caching Layer](https://github.com/Majid460/memo-cache-android)
> `Kotlin` · `LiteRT-LM` · `Gemma` · `Room` · `JitPack`

A drop-in layer between any Android app and any LLM API. Repeated prompts return instantly from a SHA-256 + TTL cache. When the network drops, Memo falls back to a **quantized Gemma model running on the device**, choosing the model size from the phone's RAM and storage.

```mermaid
graph LR
    App["📱 Your app<br/>memo.resolve()"] --> C{"⚡ Cache hit?"}
    C -- yes --> R["Instant answer"]
    C -- no --> N{"🌐 Online?"}
    N -- yes --> Cloud["☁️ Any LLM API"]
    N -- no --> Local["🧠 On-device Gemma<br/>sized to RAM"]
    style App fill:#0b0b24,stroke:#A78BFA,color:#fff
    style C fill:#2a0a3d,stroke:#22D3EE,color:#fff
    style N fill:#2a0a3d,stroke:#22D3EE,color:#fff
    style Cloud fill:#0b0b24,stroke:#22D3EE,color:#fff
    style Local fill:#0b0b24,stroke:#34D399,color:#fff
    style R fill:#030712,stroke:#34D399,color:#34D399
```

[![JitPack](https://img.shields.io/badge/JitPack-1.0.0-0a0a1a?style=flat-square&labelColor=030712&color=A78BFA)](https://jitpack.io/#Majid460/memo-cache-android)
![Provider](https://img.shields.io/badge/Bring%20your%20own-OpenAI%20·%20Gemini%20·%20Claude%20·%20Groq-0a0a1a?style=flat-square&labelColor=030712&color=22D3EE)

<table>
<tr>
<td width="50%" valign="top">

#### 👁️ [AI Agent Inside a Live App](https://github.com/Majid460/ComposeHotReloadDemo)
`MCP` · `Python` · `Compose Desktop`

An MCP server and a Python bridge that let an AI agent **screenshot, read the UI tree, click, type and hot-reload** a running app, so it can check its own changes.
<br/>📝 *[I Gave My AI Agent Eyes Inside a Real Compose App](https://medium.com/@majidshahbaz75)*

</td>
<td width="50%" valign="top">

#### 🔐 [VaultCLI](https://github.com/Majid460/VaultCli)
`Rust` · `AES-256-GCM` · `Argon2` · `Ollama`

An encrypted file vault with a CLI and a terminal UI. Confidential files sit behind a separate PIN and are securely wiped on delete. Its AI assistant runs on a **local LLM**, so your vault never leaves the machine.

</td>
</tr>
</table>

<!-- ═══════════════════════ BUILDING ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20Systems%2C%20Mobile%20%26%20Products&fontSize=22&fontColor=34D399&fontAlign=50&fontAlignY=55" />

<table>
<tr>
<td width="50%" valign="top">

#### 🦀 [avif-shootout](https://github.com/Majid460/avif-shootout)
`C` · `Rust` · `Android NDK` · `Fuzzing`

Memory-unsafe C vs memory-safe Rust image decoding on a real phone. I found that CPU clock drift skews naive benchmarks by up to 3.4×, so I built an interleaved harness that does a fair comparison. The result was a tie (0.995×). I also ran 100,000-mutant fuzzing on each decoder.

</td>
<td width="50%" valign="top">

#### ✨ [GlassKit](https://github.com/Majid460/glasskit)
`Kotlin Multiplatform` · `Compose` · `iOS 26`

The native iOS 26 **Liquid Glass** tab bar for Compose Multiplatform, with Material 3 on Android. It has one Kotlin back stack, Navigation 3 built in, and no Swift.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌙 Nox *(in development)*
`Compose Multiplatform` · `Privacy by design`

Go out together, get home together. Friends share their location **only until a chosen end time**, and can pick approximate location. A "home safe" ping goes out on arrival, and the server deletes everything within 24 hours.

</td>
<td width="50%" valign="top">

#### 📲 [Walls & Papers](https://play.google.com/store/apps/details?id=com.boys.Wallpaper.Walls.and.Papers)
`Kotlin` · `Jetpack Compose`

The app that started it all: **500K+ downloads**. I tuned its image pipeline to cut **startup time by 50 %** and **frozen frames by 40 %**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 💜 NovaHer AI
`Compose Multiplatform` · `Android + iOS`

A women's health companion: cycle tracking, fertility-window prediction and personal insights. Health data is encrypted, and about 90 % of the code is shared across platforms.

</td>
<td width="50%" valign="top">

#### 🪪 CryptoID
`Compose` · `Ktor` · `JWT` · `AWS DynamoDB`

Create, own and share digital identity profiles, with QR and deep-link sharing. Its Ktor backend uses JWT auth and WebSockets.

</td>
</tr>
</table>

<details>
<summary><b>☁️ Cloud projects</b> (click to expand)</summary>
<br/>

| Project | Stack | Highlights |
|---|---|---|
| **Project Tracker Backend** | Lambda · DynamoDB · S3 | Serverless, auto-scaling, CI/CD via GitHub Actions |
| **Funds Management System** | DynamoDB · S3 · SNS · EC2 · CloudWatch · Lambda | Real-time alerts, automated reconciliation, full monitoring |
| **CI/CD Pipelines** | GitHub Actions · Jenkins · Docker | Microservices deployment automation |

</details>

<!-- ═══════════════════════ STACK ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20Toolbox&fontSize=22&fontColor=22D3EE&fontAlign=50&fontAlignY=55" />

<div align="center">

**AI / ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-0a0a1a?style=for-the-badge&logo=pytorch&logoColor=EE4C2C&labelColor=030712)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0a0a1a?style=for-the-badge&logo=tensorflow&logoColor=FF6F00&labelColor=030712)
![HuggingFace](https://img.shields.io/badge/Transformers-0a0a1a?style=for-the-badge&logo=huggingface&logoColor=FFD21E&labelColor=030712)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0a0a1a?style=for-the-badge&logo=scikitlearn&logoColor=F7931E&labelColor=030712)
![pandas](https://img.shields.io/badge/pandas-0a0a1a?style=for-the-badge&logo=pandas&logoColor=E70488&labelColor=030712)
![LiteRT](https://img.shields.io/badge/LiteRT--LM-0a0a1a?style=for-the-badge&logo=google&logoColor=22D3EE&labelColor=030712)
![Ollama](https://img.shields.io/badge/Ollama-0a0a1a?style=for-the-badge&logo=ollama&logoColor=FFFFFF&labelColor=030712)

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-0a0a1a?style=for-the-badge&logo=python&logoColor=3776AB&labelColor=030712)
![Kotlin](https://img.shields.io/badge/Kotlin-0a0a1a?style=for-the-badge&logo=kotlin&logoColor=7F52FF&labelColor=030712)
![Rust](https://img.shields.io/badge/Rust-0a0a1a?style=for-the-badge&logo=rust&logoColor=CE422B&labelColor=030712)
![Java](https://img.shields.io/badge/Java-0a0a1a?style=for-the-badge&logo=openjdk&logoColor=E34F26&labelColor=030712)
![C++](https://img.shields.io/badge/C%2B%2B-0a0a1a?style=for-the-badge&logo=cplusplus&logoColor=00599C&labelColor=030712)
![TypeScript](https://img.shields.io/badge/TypeScript-0a0a1a?style=for-the-badge&logo=typescript&logoColor=3178C6&labelColor=030712)
![Dart](https://img.shields.io/badge/Dart-0a0a1a?style=for-the-badge&logo=dart&logoColor=0175C2&labelColor=030712)

**Mobile**<br/>
![Android](https://img.shields.io/badge/Android-0a0a1a?style=for-the-badge&logo=android&logoColor=34A853&labelColor=030712)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-0a0a1a?style=for-the-badge&logo=jetpackcompose&logoColor=4285F4&labelColor=030712)
![KMP](https://img.shields.io/badge/Compose%20Multiplatform-0a0a1a?style=for-the-badge&logo=kotlin&logoColor=A78BFA&labelColor=030712)
![Flutter](https://img.shields.io/badge/Flutter-0a0a1a?style=for-the-badge&logo=flutter&logoColor=02569B&labelColor=030712)
![React Native](https://img.shields.io/badge/React%20Native-0a0a1a?style=for-the-badge&logo=react&logoColor=61DAFB&labelColor=030712)

**Cloud & DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS-0a0a1a?style=for-the-badge&logo=amazonaws&logoColor=FF9900&labelColor=030712)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0a0a1a?style=for-the-badge&logo=kubernetes&logoColor=326CE5&labelColor=030712)
![Docker](https://img.shields.io/badge/Docker-0a0a1a?style=for-the-badge&logo=docker&logoColor=2496ED&labelColor=030712)
![Prometheus](https://img.shields.io/badge/Prometheus-0a0a1a?style=for-the-badge&logo=prometheus&logoColor=E6522C&labelColor=030712)
![Grafana](https://img.shields.io/badge/Grafana-0a0a1a?style=for-the-badge&logo=grafana&logoColor=F46800&labelColor=030712)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0a0a1a?style=for-the-badge&logo=githubactions&logoColor=2088FF&labelColor=030712)
![Ktor](https://img.shields.io/badge/Ktor-0a0a1a?style=for-the-badge&logo=ktor&logoColor=A78BFA&labelColor=030712)

**Security**<br/>
![AES](https://img.shields.io/badge/AES--256--GCM-0a0a1a?style=for-the-badge&labelColor=030712&color=22D3EE)
![Argon2](https://img.shields.io/badge/Argon2-0a0a1a?style=for-the-badge&labelColor=030712&color=A78BFA)
![JWT](https://img.shields.io/badge/JWT%20·%20OAuth2-0a0a1a?style=for-the-badge&logo=jsonwebtokens&logoColor=FFFFFF&labelColor=030712)
![Pen tested](https://img.shields.io/badge/Pen--tested%20releases-0a0a1a?style=for-the-badge&labelColor=030712&color=F43F5E)

</div>

<!-- ═══════════════════════ WRITING ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20Writing&fontSize=22&fontColor=A78BFA&fontAlign=50&fontAlignY=55" />

| | Article | Where |
|:---:|---|---|
| 👁️ | **I Gave My AI Agent Eyes Inside a Real Compose App** | ProAndroidDev |
| 🔥 | **Stop Burning Tokens: Caching + Offline Fallback for Android LLM Apps** | Medium |
| 🐢 | **Recomposition: The Silent Performance Killer in Your Jetpack Compose App** | ProAndroidDev |
| 🌊 | **Kotlin Flows with Room Database** · 4K+ readers | Medium |
| 🤖 | **The Illusion of Productivity with AI Tools** | Medium |

<div align="center">

[![Read on Medium](https://img.shields.io/badge/Read%20all%207%20articles-0a0a1a?style=for-the-badge&logo=medium&logoColor=22D3EE&labelColor=030712)](https://medium.com/@majidshahbaz75)

</div>

<!-- ═══════════════════════ STATS ═══════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0b0b24,100:2a0a3d&height=46&section=header&text=%E2%97%86%20%20GitHub%20Pulse&fontSize=22&fontColor=22D3EE&fontAlign=50&fontAlignY=55" />

<div align="center">
<img src="https://github-readme-stats-tau-livid-27.vercel.app/api?username=Majid460&show_icons=true&theme=tokyonight&border_color=22D3EE&bg_color=030712&title_color=22D3EE&icon_color=A78BFA&text_color=FFFFFF&count_private=true&include_all_commits=true&rank_icon=github&border_radius=12" width="49%" />
<img src="https://github-readme-stats-tau-livid-27.vercel.app/api/top-langs/?username=Majid460&layout=compact&theme=tokyonight&border_color=22D3EE&bg_color=030712&title_color=22D3EE&text_color=FFFFFF&langs_count=8&border_radius=12" width="49%" />
<br/>
<img src="https://github-readme-streak-stats.herokuapp.com?user=Majid460&theme=tokyonight&border=22D3EE&background=030712&ring=A78BFA&fire=22D3EE&currStreakLabel=FFFFFF" width="60%" />
</div>

<!-- ═══════════════════════ FOOTER ═══════════════════════ -->

<div align="center">

<br/>

### `> let's build something hard to break`

Open to **research collaborations** in AI security, on-device AI and edge systems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a0a1a?style=for-the-badge&logo=linkedin&logoColor=0A66C2&labelColor=030712)](https://www.linkedin.com/in/majid-shahbaz-2042b317b/)
[![Medium](https://img.shields.io/badge/Medium-Read-0a0a1a?style=for-the-badge&logo=medium&logoColor=22D3EE&labelColor=030712)](https://medium.com/@majidshahbaz75)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0a0a1a?style=for-the-badge&logo=vercel&logoColor=22D3EE&labelColor=030712)](https://portfolio-two-bay-56.vercel.app/)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2a0a3d,55:0b0b24,100:030712&height=120&section=footer" />

</div>
