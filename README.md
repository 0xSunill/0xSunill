
<!-- =================================================== -->
<!--                    SUNIL REDDY                      -->
<!--          Rust | Systems | Trading Infrastructure    -->
<!-- =================================================== -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:241811,100:B7410E&height=220&section=header&text=Sunil%20Reddy&fontSize=65&fontColor=F0F6FC&animation=fadeIn&fontAlignY=38&desc=Rust%20%2F%20Systems%20%2F%20Trading%20Infrastructure&descAlignY=60&descSize=17" alt="Sunil Reddy" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3500&pause=1200&color=F0883E&center=true&vCenter=true&width=650&lines=Correctness.+Performance.+Simplicity.;Exploring+the+internals+of+trading+systems.;Building+with+Rust." alt="Typing animation" />

<br/>

<a href="https://0xsunill-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=vercel&logoColor=F0883E"/></a>
<a href="https://0xsunill-portfolio.vercel.app/resume.pdf"><img src="https://img.shields.io/badge/Resume-0D1117?style=for-the-badge&logo=readdotcv&logoColor=F0883E"/></a>
<a href="https://x.com/0xSunill"><img src="https://img.shields.io/badge/X-0D1117?style=for-the-badge&logo=x&logoColor=F0883E"/></a>
<a href="https://www.linkedin.com/in/karri-sunil-reddy-209249216"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=F0883E"/></a>
<a href="mailto:sunday7637@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=F0883E"/></a>

<img src="https://komarev.com/ghpvc/?username=0xSunill&label=PROFILE+VIEWS&color=B7410E&style=flat-square" alt="Profile views"/>

</div>

---

## `01` — About

I'm a developer interested in the intersection of **systems programming, financial markets, and high-performance software**.

My current focus is Rust backend engineering, trading infrastructure, and understanding how financial systems work under the hood.

```rust
struct Developer {
    name: &'static str,
    languages: &'static [&'static str],
    interests: &'static [&'static str],
    currently_building: &'static str,
}

const SUNIL: Developer = Developer {
    name: "Sunil Reddy",

    languages: &[
        "Rust",
        "C",
        "C++",
        "TypeScript",
        "JavaScript",
    ],

    interests: &[
        "Systems Engineering",
        "Trading Infrastructure",
        "Data Structures & Algorithms",
        "Low-Latency Systems",
        "Formal Verification",
    ],

    currently_building: "Rust Trading Engine",
};
```

- Strong foundation in data structures and algorithm design.
- Experience building full-stack applications and blockchain protocols.
- Currently exploring exchange internals and performance-sensitive systems.
- Open to engineering opportunities and open-source collaborations.

---

## `02` — Currently Building

### Rust Trading Engine

> A standalone trading backend built from the ground up in Rust, with an emphasis on correctness, concurrency, and performance.

<div align="center">

<img src="https://img.shields.io/badge/Rust-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Tokio-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Axum-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/SQLx-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=F0883E"/>

</div>

**Target Architecture**

```mermaid
flowchart TD
    A[Client] --> B[Axum API Gateway]
    B --> C[Order Validation]
    C --> D[Order Processing]
    D --> E[Matching Engine]
    E <--> F[In-Memory Order Book]
    E --> G[Trade Events]
    G --> H[PostgreSQL]
    G --> I[WebSocket Market Data]
    I --> J[Market Data Subscribers]

    style A fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style B fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style C fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style D fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style E fill:#B7410E,stroke:#F0883E,color:#FFFFFF
    style F fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style G fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style H fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style I fill:#161B22,stroke:#F0883E,color:#F0F6FC
    style J fill:#161B22,stroke:#F0883E,color:#F0F6FC
```

**Engineering Focus**

| Component | Focus |
|:----------|:------|
| Order Book | In-memory data structures |
| Matching Engine | Deterministic price-time priority |
| Concurrency | Async tasks, channels and shared state |
| Market Data | Real-time WebSocket streaming |
| Persistence | PostgreSQL and reliable trade storage |
| Performance | Latency and throughput benchmarking |
| Reliability | Testing, validation and error handling |

`Status: In Development`

---

## `03` — Selected Projects

<table>
<tr>
<td width="50%" valign="top">

### [Automated Market Maker](https://github.com/0xSunill/AMM)

Constant-product liquidity protocol featuring liquidity pools, swaps, LP tokens, and slippage protection.

`Rust` `Anchor` `TypeScript` `DeFi`

[Source Code](https://github.com/0xSunill/AMM) · [Live Demo](https://amm-three.vercel.app/)

</td>
<td width="50%" valign="top">

### [Prediction Market](https://github.com/0xSunill/prediction-market-solana)

Decentralized prediction market with outcome-based liquidity pools and on-chain settlement.

`Rust` `Anchor` `Next.js`

[Source Code](https://github.com/0xSunill/prediction-market-solana) · [Live Demo](https://prediction-market-solana.vercel.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Higher](https://github.com/0xSunill/higher)

On-chain King of the Hill game featuring competitive bidding and anti-sniping mechanics.

`Rust` `Anchor` `Next.js`

[Source Code](https://github.com/0xSunill/higher) · [Live Demo](https://higher-coral.vercel.app/)

</td>
<td width="50%" valign="top">

### [Sun Launcher](https://github.com/0xSunill/sun-launcher)

Token creation platform supporting Token-2022 extensions, metadata, minting and burning.

`TypeScript` `Solana` `Next.js`

[Source Code](https://github.com/0xSunill/sun-launcher) · [Live Demo](https://sun-launcher.vercel.app/)

</td>
</tr>
</table>

<div align="center">

[Explore All Repositories →](https://github.com/0xSunill?tab=repositories)

</div>

---

## `04` — Technical Stack

### Programming Languages

<p>
<img src="https://img.shields.io/badge/Rust-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/C-0D1117?style=for-the-badge&logo=c&logoColor=A8B9CC"/>
<img src="https://img.shields.io/badge/C++-0D1117?style=for-the-badge&logo=cplusplus&logoColor=659AD2"/>
<img src="https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&logo=typescript&logoColor=3178C6"/>
<img src="https://img.shields.io/badge/JavaScript-0D1117?style=for-the-badge&logo=javascript&logoColor=F7DF1E"/>
<img src="https://img.shields.io/badge/SQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=4169E1"/>
</p>

### Computer Science Fundamentals

<p>
<img src="https://img.shields.io/badge/Data%20Structures-0D1117?style=flat-square"/>
<img src="https://img.shields.io/badge/Algorithms-0D1117?style=flat-square"/>
<img src="https://img.shields.io/badge/Algorithm%20Design-0D1117?style=flat-square"/>
<img src="https://img.shields.io/badge/Algorithm%20Analysis-0D1117?style=flat-square"/>
<img src="https://img.shields.io/badge/Time%20%26%20Space%20Complexity-0D1117?style=flat-square"/>
<img src="https://img.shields.io/badge/Problem%20Solving-0D1117?style=flat-square"/>
</p>

### Backend & Systems Engineering

<p>
<img src="https://img.shields.io/badge/Tokio-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Axum-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/SQLx-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Node.js-0D1117?style=for-the-badge&logo=node.js&logoColor=339933"/>
<img src="https://img.shields.io/badge/Express.js-0D1117?style=for-the-badge&logo=express&logoColor=white"/>
</p>

`Async Rust` · `Concurrency` · `Multithreading` · `WebSockets` · `REST APIs` · `Message Passing` · `Connection Pooling`

### Databases & Storage

<p>
<img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=4169E1"/>
<img src="https://img.shields.io/badge/MongoDB-0D1117?style=for-the-badge&logo=mongodb&logoColor=47A248"/>
<img src="https://img.shields.io/badge/Prisma-0D1117?style=for-the-badge&logo=prisma&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-0D1117?style=for-the-badge&logo=firebase&logoColor=FFCA28"/>
</p>

### Blockchain & Protocol Engineering

<p>
<img src="https://img.shields.io/badge/Solana-0D1117?style=for-the-badge&logo=solana&logoColor=9945FF"/>
<img src="https://img.shields.io/badge/Anchor-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Ethereum-0D1117?style=for-the-badge&logo=ethereum&logoColor=8C8C8C"/>
<img src="https://img.shields.io/badge/Solidity-0D1117?style=for-the-badge&logo=solidity&logoColor=white"/>
<img src="https://img.shields.io/badge/Hardhat-0D1117?style=for-the-badge&logoColor=F7DF1E"/>
</p>

`Smart Contracts` · `DeFi` · `AMMs` · `PDAs` · `CPIs` · `Token-2022` · `Solana Web3.js`

### Frontend Engineering

<p>
<img src="https://img.shields.io/badge/Next.js-0D1117?style=for-the-badge&logo=next.js&logoColor=white"/>
<img src="https://img.shields.io/badge/React-0D1117?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-0D1117?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4"/>
<img src="https://img.shields.io/badge/shadcn/ui-0D1117?style=for-the-badge&logo=shadcnui&logoColor=white"/>
<img src="https://img.shields.io/badge/HTML5-0D1117?style=for-the-badge&logo=html5&logoColor=E34F26"/>
<img src="https://img.shields.io/badge/CSS3-0D1117?style=for-the-badge&logo=css3&logoColor=1572B6"/>
</p>

### Development Environment

<p>
<img src="https://img.shields.io/badge/Linux-0D1117?style=for-the-badge&logo=linux&logoColor=FCC624"/>
<img src="https://img.shields.io/badge/Ubuntu-0D1117?style=for-the-badge&logo=ubuntu&logoColor=E95420"/>
<img src="https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=F05032"/>
<img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/Cargo-0D1117?style=for-the-badge&logo=rust&logoColor=F0883E"/>
<img src="https://img.shields.io/badge/Postman-0D1117?style=for-the-badge&logo=postman&logoColor=FF6C37"/>
<img src="https://img.shields.io/badge/VS_Code-0D1117?style=for-the-badge&logo=visualstudiocode&logoColor=007ACC"/>
</p>

---

## `05` — Research & Interests

```text
Systems Engineering
├── Advanced Rust
├── Memory Management
├── Concurrent Programming
├── Low-Latency Architecture
└── Distributed Systems

Trading Infrastructure
├── Limit Order Books
├── Matching Engines
├── Market Microstructure
├── Market Making
├── Execution Systems
└── Real-Time Market Data

Mathematics & Verification
├── Data Structures
├── Algorithm Design & Analysis
├── Formal Verification
└── Lean 4
```

Interested in understanding systems from first principles — from the underlying data structures to the architecture of an entire exchange.

---

## `06` — GitHub Analytics

<div align="center">

<img width="49%" src="https://github-readme-stats-khaki-nu.vercel.app/api?username=0xSunill&show_icons=true&hide_border=true&bg_color=0D1117&title_color=F0883E&icon_color=F0883E&text_color=C9D1D9&ring_color=F0883E" alt="GitHub statistics"/>

<img width="41%" src="https://github-readme-stats-khaki-nu.vercel.app/api/top-langs/?username=0xSunill&layout=compact&hide_border=true&bg_color=0D1117&title_color=F0883E&text_color=C9D1D9" alt="Top languages"/>

<br/>

<img width="65%" src="https://streak-stats.demolab.com?user=0xSunill&hide_border=true&background=0D1117&ring=F0883E&fire=F0883E&currStreakLabel=F0883E&sideLabels=C9D1D9&currStreakNum=F0F6FC&sideNums=F0F6FC&dates=8B949E" alt="GitHub streak"/>

<br/>

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=0xSunill&bg_color=0D1117&color=F0883E&line=B7410E&point=F0F6FC&area=true&area_color=B7410E&hide_border=true" alt="Contribution graph"/>

</div>

---

## `07` — Contribution Activity

<div align="center">

<img width="100%" src="https://github.com/0xSunill/0xSunill/blob/output/snake-dark.svg" alt="Contribution snake"/>

</div>

---

## `08` — Open to Opportunities

Interested in engineering opportunities and meaningful open-source collaborations in:

- Rust Backend Engineering
- Systems Programming
- Trading & Exchange Infrastructure
- Financial Systems
- Protocol Engineering
- Performance-Sensitive Applications

<div align="center">

<a href="https://0xsunill-portfolio.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-B7410E?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://0xsunill-portfolio.vercel.app/resume.pdf"><img src="https://img.shields.io/badge/VIEW_RESUME-B7410E?style=for-the-badge&logoColor=white"/></a>

</div>

---

## `09` — Connect

<div align="center">

<a href="mailto:sunday7637@gmail.com"><img src="https://img.shields.io/badge/Gmail-0D1117?style=for-the-badge&logo=gmail&logoColor=F0883E"/></a>
<a href="https://x.com/0xSunill"><img src="https://img.shields.io/badge/X-0D1117?style=for-the-badge&logo=x&logoColor=F0883E"/></a>
<a href="https://t.me/sunil0x"><img src="https://img.shields.io/badge/Telegram-0D1117?style=for-the-badge&logo=telegram&logoColor=F0883E"/></a>
<a href="https://www.linkedin.com/in/karri-sunil-reddy-209249216"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=F0883E"/></a>
<a href="https://github.com/0xSunill"><img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=F0883E"/></a>

<br/><br/>

<code>build. measure. optimize. repeat.</code>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:241811,100:B7410E&height=100&section=footer"/>

</div>
