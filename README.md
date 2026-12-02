# 👋 Hi, I'm Philip Nathaniel

**Backend engineer in Denpasar, Bali (UTC+8)** — Go, Fiber, PostgreSQL.

Nearly two years building backend services for a SaaS platform for cooperatives, from API and database design through implementation and QA.

<p>
    <a href="https://www.linkedin.com/in/philipnathaniel168/">
        <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
    </a>
    <a href="mailto:philipnathan168@gmail.com">
        <img alt="Email" src="https://img.shields.io/badge/Email-555555?style=for-the-badge&logo=gmail&logoColor=white"/>
    </a>
</p>

## 💼 What I Do

**Software Engineer at Djoin** (since April 2025) — sole dedicated backend engineer on the product, owning backend work each sprint in Go (Fiber) and PostgreSQL from technical plan through QA sign-off, with guidance from the tech lead when needed.

- RESTful APIs and PostgreSQL data models across **6 microservices**, including schema design and service-to-service integration
- Technical plans and API documentation written before implementation; production bugs triaged and fixed
- Third-party integrations delivered as clean JSON APIs
- n8n workflows that automate financial analysis

Before that: automated a government vehicle-tax verification portal — scripted the form submission and parsed the response into structured JSON.

## 🧩 Selected Work

**market-intel** — [github.com/philipnathan/market-intel](https://github.com/philipnathan/market-intel)

A monorepo of small, independent apps for personal news and market intelligence. The first one is built: `news-scraper`, a long-running Go crawler that polls RSS/Atom feeds with conditional GET, extracts the full article text, and stores it in PostgreSQL. Duplicates are impossible by construction — `UNIQUE (source_id, canonical_url)` plus `ON CONFLICT DO NOTHING` — and feed state is saved only after a clean write, so a failed batch cannot hide items behind a later `304`. Respects `robots.txt`, paces requests per host, retries only transient failures with backoff, and stops cleanly on `SIGTERM`.

Each app owns one schema and is reached over internal HTTP, never by querying another app's tables. Unit tests are table-driven, integration tests run against a disposable PostgreSQL container, and `-race` plus `golangci-lint` run in a path-filtered CI workflow.

`Go` · `PostgreSQL` · `pgx` · `GORM` · `goose` · `go-readability` · `testcontainers` · GitHub Actions

**Devata Smile Studio** — [devatasmilestudio.com](https://devatasmilestudio.com)

Website for a dental clinic in Bali: Next.js App Router, `next-intl`, static export on Cloudflare Pages, structured data and sitemap for SEO. I set the direction and reviewed the result; the code was mostly AI-generated, and I verified each page and the deploy by hand. This is the project that taught me the frontend — backend is still where I'm strongest.

**Bank Statement Converter** — for accountants · [github.com/philipnathan/bank-statement-parser](https://github.com/philipnathan/bank-statement-parser)

Started as a desktop tool; now rewritten as a Flask API that turns Indonesian bank statement PDFs (*rekening koran*) into clean JSON or an Excel workbook, so bookkeeping stops starting with manual copy-paste. Covers **12 statement layouts across 8 Indonesian banks plus BPJS**: text-layer PDFs are read with `pdfplumber`, scanned statements with Tesseract OCR.

`Python` · `Flask` · `pdfplumber` · `pypdfium2` · `Tesseract` · `openpyxl` · `Docker` · GitHub Actions

## 🛠️ Tech

<p>
    <img alt="Go" src="https://img.shields.io/badge/-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white"/>
    <img alt="Fiber" src="https://img.shields.io/badge/-Fiber-00ACD7?style=for-the-badge&logo=go&logoColor=white"/>
    <img alt="PostgreSQL" src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
    <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
    <img alt="Next.js" src="https://img.shields.io/badge/-Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
    <img alt="TypeScript" src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
</p>

## 🎓 Background

Industrial Engineering (Petra Christian University) → RevoU full-stack bootcamp (2024) → backend engineering since 2025. The engineering background still shapes how I work: break the problem down, measure, simplify.

## 📫 Let's Connect

[philipnathan168@gmail.com](mailto:philipnathan168@gmail.com) · [LinkedIn](https://www.linkedin.com/in/philipnathaniel168/)

Open to remote backend (Go) roles — UTC+8.
