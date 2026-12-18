<h1 align="center">Hi, I'm Deb <img src="https://media.giphy.com/media/TEnXkcsHrP4YedChhA/giphy.gif" width="35"></h1>

<!-- pacman eating my contribution graph -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/undisputed-deb/undisputed-deb/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/undisputed-deb/undisputed-deb/output/pacman-contribution-graph.svg">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/undisputed-deb/undisputed-deb/output/pacman-contribution-graph.svg">
</picture>

<p align="center">
  <a href="https://github.com/undisputed-deb"><img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=20&duration=2800&pause=1200&color=00FFFF&center=true&vCenter=true&width=600&lines=SWE+Intern+%40+Mutual+of+Omaha;just+shipped+IssuerMatch;Java%2C+Kafka+and+Postgres+all+day;i+push+everything+I+build" /></a>
</p>

```zsh
> neofetch
```

<img align="left" src="https://media.giphy.com/media/4TtTVTmBoXp8txRU0C/giphy.gif" width="320" />

```csharp
deb@github
-------------------------
OS: macOS / Ubuntu
Shell: zsh
School: CCNY Grove School of Engineering (CS)
Work: SWE Intern @ Mutual of Omaha
Prev: Data Eng Intern @ Blackstone
Languages: Java, Python, TypeScript, JavaScript, C++
Frameworks: Spring Boot, FastAPI, Next.js, React
Cloud: AWS, GCP, Azure, Docker, Kubernetes
Building: IssuerMatch, LedgerPilot
Side gig: CTO @ D.S. Tutoring Center
```

<br clear="left"/>

<div align="center">

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-00FFFF?style=for-the-badge&logoColor=black)](https://deb-portfolio-2flw.vercel.app/)&nbsp;
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-7B2FBE?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/debshrestho/)&nbsp;
[![Email](https://img.shields.io/badge/EMAIL-FF2D78?style=for-the-badge&logo=gmail&logoColor=white)](mailto:deb86011@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=undisputed-deb&label=PROFILE%20VIEWS&color=00FFFF&style=for-the-badge)

</div>

## the stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,python,typescript,javascript,cpp,spring,fastapi,nodejs,react,nextjs,tailwind,postgresql,mongodb,redis,docker,kubernetes,aws,gcp,azure,pytorch&perline=10&theme=dark" />
</p>

## stuff I've shipped

### [IssuerMatch](https://github.com/undisputed-deb/IssuerMatch) `FLAGSHIP`
Matches companies raising money with investor firms whose mandates actually fit the deal, then runs the whole deal flow after that: analyst review, private Q&A, offers and commitments.

- Ranking is plain Java with no randomness. Each investor gets a 100 point fit score from sector, ticket size, region, risk, stage, track record and thesis similarity (pgvector cosine), plus hard disqualifiers like a paused investor or a ticket no mandate can write.
- A research step gathers investor evidence through four read only tools. If it fails or the daily budget runs out, the deterministic matcher takes over and the run gets labeled degraded. An analyst approves every ranking before an investor sees the deal.
- A commitment is one database transaction: claim the idempotency key, lock the raise and the investor, run five risk rules (ticket range, concentration, velocity, capacity, duplicates) that pass, flag or block, reserve capacity, write to the outbox.
- Events go out through a transactional outbox to Kafka with idempotent consumers, a dead letter queue, a reaper for stuck runs, and a reconciliation job every 5 minutes that checks commitments, remaining capacity and the event ledger against each other.
- I load tested it with k6 at about 620 commitments a second with 0 failed requests and 0 over filled raises. That test caught the outbox publisher stuck at about 180 events a second. I switched it to batched sends and the backlog went from 105K events to 439.

`Java 21` `Spring Boot` `Kafka` `PostgreSQL 17` `pgvector` `Flyway` `React` `Vite` `Tailwind` `Docker`

### [FinAdvisor](https://github.com/undisputed-deb/Stock_predictor)
You paste your holdings or drop in a broker screenshot, add a few numbers about your cash, and it tells you what to do with each position.

- The FastAPI backend pulls quotes from Yahoo Finance on parallel threads with a 5 minute cache, then works out RSI, the 50 and 200 day moving averages, the 52 week range, P/E, beta and yield.
- Each holding gets an entry grade (bought high, fair, bought low) and flags like concentration, downtrend, oversold and big loss. Those drive a buy more, hold, trim or sell call with a stop loss, target prices and DCA sizing, and the whole thing still runs on rules alone.
- It also gives a health score (net worth, emergency runway, cash flow), your portfolio vs the S&P 500 rebuilt from a year of prices, and a rebalance simulation of current vs proposed weights.
- The Next.js frontend has a what if drawer that recalculates weights, yield and concentration before you trade, plus a PDF export of the full report.

`Python` `FastAPI` `pandas` `yfinance` `Next.js 14` `TypeScript` `Tailwind` `Recharts` `TanStack Query` `Zustand`

### [LedgerPilot](https://github.com/undisputed-deb/LedgerPilot)
A payments ops assistant. Ask why TXN-1004 is on hold and it answers with sources. It can propose a release or a refund, but a person approves it before any money moves.

- Three services: a React 19 front end, a Python FastAPI API that streams answers over server sent events, and a Java 21 Spring Boot payments service. The payments service is the only thing allowed to change a transaction.
- Search runs inside Postgres as one SQL function that merges pgvector cosine rank and full text rank with reciprocal rank fusion (k=60).
- A citation only shows up if that exact source came back from a tool in the same request.
- Card numbers (Luhn checked), IBANs, SSNs and emails get swapped for reversible placeholders before any text leaves the API. The stream puts them back for the user and a log filter scrubs them.
- Approvals use idempotency keys and optimistic locking, so if the transaction changed after the proposal the payments service refuses it. The audit log is a SHA-256 hash chain written by a Postgres trigger under an advisory lock.

`React 19` `TypeScript` `Vite` `Python` `FastAPI` `Java 21` `Spring Boot` `Supabase Postgres` `pgvector` `Docker Compose`

### [All in One Tools](https://github.com/undisputed-deb/all-in-one-tools)
One place to merge, split, compress and convert PDFs, edit images and cut videos.

- A Spring Boot API with about 20 endpoints behind JWT auth (BCrypt passwords) and per user rate limits with Bucket4j token buckets.
- PDFs run through Apache PDFBox for merge, split, compress, password protection, page numbers and PDF to JPG or PNG. Apache POI handles Excel to PDF.
- Video runs through ffmpeg from Java. Merging normalizes every clip to 30fps 1080p H.264 first and adds a silent track to clips with no audio, so they join cleanly.
- Images go through Thumbnailator and ImageIO. Uploads cap at 50MB and a scheduled job clears temp files older than an hour.

`Java 17` `Spring Boot` `Spring Security` `JWT` `PDFBox` `ffmpeg` `React` `TypeScript` `Vite` `Tailwind`

### [Credit Card Fraud Detection](https://github.com/undisputed-deb/Credit-Card-Fraud-Detection-System)
Fraud detection on 284,807 real card transactions where only 492 (0.17%) are fraud.

- Scales the features, does a stratified 80/20 split, then balances only the training set with SMOTE (undersampling and SMOTE Tomek are options too), so nothing synthetic leaks into the test set.
- Trains 9 models (logistic regression, random forest, gradient boosting, XGBoost, SVM, a neural net, decision tree, naive Bayes, KNN) and scores each on ROC AUC, precision, recall, F1 and 5 fold cross validation.
- Takes the top 3 by ROC AUC and combines them in a soft voting ensemble. Single new transactions get scored by the best model with a high, medium or low risk level.

`Python` `scikit-learn` `XGBoost` `imbalanced-learn` `pandas` `matplotlib`

<p align="center"><b>"I push everything. The good stuff, the bad stuff, the 3am stuff. All of it."</b></p>
