# Vinay H R

**Backend engineer · Bengaluru, India**  
[LinkedIn](https://www.linkedin.com/in/vinay-h-r) · [Portfolio](https://vinayhr01.github.io/)

I build Node.js APIs, analytics pipelines and background workers at Saranyu Technologies. Most of my work powers internal tools for video streaming platforms.

Two questions come up often in my work. How do we keep dashboards fast as the event history grows? And how do we retry a failed job without creating a duplicate order?

## Problems I’ve worked on

- **Event ingestion** — Built a pipeline that processed **20 million API events a day** through Kafka into ClickHouse.
- **Query performance** — Cut query time for a month of data **from 15 seconds to 3 seconds** by precomputing aggregates with a ClickHouse materialized view.
- **Bulk processing** — Built a BullMQ workflow that uses idempotency keys and content hashes to prevent duplicate orders and recovers jobs interrupted by worker failures.
- **Data migration** — Optimised Python ETL jobs to load **1.5 billion records** into ClickHouse in **2 days instead of 5**.

## Tools I use

- **Backend** — JavaScript, Node.js, Express, Fastify, Python, SQL
- **Data and messaging** — ClickHouse, PostgreSQL, Redis, Kafka, BullMQ
- **Deployment** — Docker, AWS, Nginx, PM2

I also work on applied machine learning and analytics tools, including a churn prediction pipeline and a chatbot for asking questions about ClickHouse data in plain language.
