# DataCompass

A retrieval-augmented (RAG) assistant that lets economists find, query, and analyse macroeconomic data in natural language — instead of hunting through dozens of database catalogues by hand.

Built end-to-end at the ASEAN+3 Macroeconomic Research Office (AMRO) and deployed on AWS to internal research staff, with single sign-on and semantic search across 40M+ catalogued data series.

## The problem

An economist who needs "all ASEAN+3 monthly CPI, seasonally adjusted, going back to 2010" faces real friction: these series may live in any of several commercial or public databases, under unintuitive tickers, each behind a different access method. Finding the *right* series — and knowing where they live and how to pull them — can take longer than the analysis itself.

DataCompass turns that lookup into a conversation. Ask in plain English; it returns the matching series, which database holds them, and how to access them, along with a short data preview — and you can keep digging into the data with the AI from there.

## What it does

- **Natural-language data discovery** — describe the indicator you want; get back the specific series and ticker, ranked by relevance.
- **Semantic + keyword retrieval** — a vector search layer over tens of millions of series descriptions, combined with full-text search, so both fuzzy concepts and exact codes resolve.
- **Grounded answers** — an agent loop calls retrieval tools and returns sourced results rather than free-form guesses, reducing hallucinated tickers.
- **Access guidance and previews** — tells the user where the series lives and how to fetch it; shows a small preview where the data license permits.
- **Centralised datasets** — unifies several data sources, each with its own access method, behind a single adapter.
- **Personalisation** — a lightweight per-user profile (preferred economies, indicators, recent tickers) tailors results; it stores identifiers only, never data values.
- **Feedback + monitoring** — thumbs up/down capture and a monitoring layer track answer quality and per-query cost.

## Architecture

A hybrid retrieval layer (semantic + keyword) over the data catalogues, an LLM agent that calls retrieval tools to keep answers grounded, and a monitoring layer for answer quality and cost — all running on AWS.

Stack: Python · Streamlit · Docker · AWS (ECS Fargate, S3, Bedrock, IAM) · vector + full-text search · OIDC SSO.

## My role

I designed and built this platform end-to-end: the retrieval architecture, the ingestion and delta-sync pipelines, the agent loop and tooling, the AWS deployment and access controls, and the monitoring for answer quality and cost.
