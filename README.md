# Vinay H R

**Backend engineer · Bengaluru, India**  
[LinkedIn](https://www.linkedin.com/in/vinay-h-r) · [Portfolio](https://vinayhr01.github.io/)

I build backend services and internal analytics tools at Saranyu Technologies. One of my pipelines processes **20 million analytics events a day** through Kafka and ClickHouse for video streaming platforms.

## Backend engineering

- **APIs and tenant isolation** — I built Node.js and Express APIs for audience segmentation, conversion funnels and subscription reporting. I enforced permissions in the APIs and used PostgreSQL row-level security to keep each tenant’s data separate.

- **Reliable background jobs** — I built a BullMQ workflow for bulk orders in a digital asset management system. Idempotency keys and content hashes prevent duplicates, and recovery jobs pick up work interrupted by worker failures.

## Data and performance

- **Faster dashboards** — I moved aggregation from raw event queries to a ClickHouse materialized view. Querying a month of data went from **15 seconds to 3 seconds**.

- **Large data loads** — I optimised Python ETL jobs to load **1.5 billion records** into ClickHouse in **2 days instead of 5**.

I also built a daily churn scoring pipeline with LightGBM and prototyped an analytics chatbot with FastAPI and FAISS.

## Tools I use

- **Backend** — JavaScript, Node.js, Express, Fastify, Python, SQL
- **Data and messaging** — ClickHouse, PostgreSQL, Redis, Kafka, BullMQ
- **Deployment** — Docker, AWS, Nginx, PM2
