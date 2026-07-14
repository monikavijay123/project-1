# Feedback & Sentiment Analytics Hub

A Power BI analytics solution that turns 3,000+ raw customer feedback records into real-time sentiment intelligence — combining Azure Cognitive Services, custom DAX modeling, and natural-language exploration to help non-technical stakeholders act on customer voice data.

## Overview

This project builds an end-to-end sentiment analytics pipeline inside Power BI. Instead of relying on external NLP scripts or pre-labeled data, sentiment scoring happens directly at data refresh time via Azure Cognitive Services integrated through Power Query. On top of that, a 30+ measure DAX layer powers a set of interactive dashboards covering satisfaction, churn risk, and revenue impact — with self-serve Q&A for stakeholders who don't write DAX or SQL.

## Key Features

- **Real-time sentiment scoring** — Azure Cognitive Services integrated via Power Query performs sentiment analysis on 3,000+ customer feedback records automatically at each data refresh, with no external scripting required.
- **30+ custom DAX measures** covering:
  - Sentiment distribution (Positive / Neutral / Negative %)
  - NPS Score and CSAT
  - Churn risk by sentiment segment
  - Month-over-month growth
  - At-risk revenue estimation

## Tech Stack

- Power BI Desktop / Power Query
- Azure Cognitive Services (Text Analytics / Sentiment API)
- DAX
- Claude (via MCP server) for measure authoring and model QA

## Data

Customer feedback dataset (~3,000 records) including ratings, feedback text, product, region, channel, and resolution status. Sentiment labels and scores are generated at refresh time via Azure Cognitive Services rather than provided pre-labeled.



