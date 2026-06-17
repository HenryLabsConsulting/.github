# HenryLabs Consulting

### Data & Automation Engineer · BI, Custom Apps & AI Systems

I help leadership teams turn messy operational data into reliable, decision-ready systems. In practice that means custom apps, AI automation, and dashboards, plus the clean data pipelines underneath. I'm an engineer by training, so what I ship is documented and built to run without me after handoff.

## What I build

- **Custom web apps** on their own URL: Flask or Next.js, PostgreSQL, Docker, HTTPS
- **AI automation** with the Claude and OpenAI APIs: structured outputs, validation, human-in-the-loop review
- **Power BI and BI systems**: clean data models, real KPIs, trend analysis
- **Data pipelines** across APIs, SQL, Python, Excel, and Google Workspace

## Selected public work

**[opspulse](https://github.com/HenryLabsConsulting/opspulse)**
A deployed-shape operations-analytics app for a field-service company, on 100% synthetic data. A Python ETL pipeline loads a PostgreSQL star schema, a Next.js dashboard surfaces the KPIs, and an AI layer reads the latest week and writes a plain-language summary. Data, backend, frontend, AI, and infrastructure in one repo that runs with one `docker compose up`.

**[morning-report](https://github.com/HenryLabsConsulting/morning-report)**
A multi-source data pipeline that emails a service business a daily AI-written operations report. Python ETL pulls jobs, calls, and reviews from mock vendor APIs into PostgreSQL, with schema-drift detection that catches a vendor format change before it corrupts the warehouse. Runs with one `docker compose up`.

**[powerbi-service-model](https://github.com/HenryLabsConsulting/powerbi-service-model)**
A Power BI semantic model built as code. A clean star schema and a documented DAX measure library in TMDL, with a DuckDB harness that validates every measure's logic in CI. Reviewable, testable BI.

**[catalog-importer](https://github.com/HenryLabsConsulting/catalog-importer)**
A one-step tool that turns a messy supplier product spreadsheet into a clean, platform-ready import file. Header auto-detection, price and URL cleaning, and a validation report of every skipped row. Python CLI plus a web upload UI.

**[powerbi-mcp-server](https://github.com/HenryLabsConsulting/powerbi-mcp-server)**
An MCP server that gives Claude direct read and write access to Power BI `.pbip` projects. Seven tools, a TMDL parser, and deep-merge visual editing through natural language.

**[docker-fullstack-template](https://github.com/HenryLabsConsulting/docker-fullstack-template)**
A production-ready starter: Flask 3.1, React 19, Postgres 16, JWT auth, and GitHub Actions CI/CD in one container stack.

**[narration-tool-public](https://github.com/HenryLabsConsulting/narration-tool-public)**
Turn any markdown or text file into narrated audio with one command. A Python CLI powered by ElevenLabs TTS.

---

*More builds are going up as I open-source scrubbed, synthetic-data demos of client work.*
