# Excel Minor Project — Sales Operations Analytics

An interview-grade Excel analytics assessment completed as part of the **Data Analytics & Data Science track at The Unlox Academy** (Python → SQL → **Excel**).

## 📌 Overview

The brief: step into the shoes of a data analyst on their first day at a fast-growing, multi-category retailer operating across 6 Indian cities. Five real-world (and deliberately messy) datasets are provided, and a set of business questions from "leadership" need answering before the next review — using nothing but native Excel functions.

**Score: 100 marks | 30 questions across 5 sections**

## 🗂️ Dataset

| Sheet | Description |
|---|---|
| `Orders` | 2,000 transactional order records |
| `Customers` | 300 customer profiles |
| `Products` | 60 SKUs across categories |
| `Sales_Reps` | 30 sales reps with region & reporting hierarchy |
| `Targets` | Monthly revenue targets per rep (Jan–Dec 2024) |

## 🧩 Sections & Skills Applied

1. **Lookups & References** — `VLOOKUP`, `INDEX`/`MATCH`, chained lookups, approximate-match slab lookups
2. **Data Cleaning & Quality** — duplicate detection, whitespace/case inconsistencies, orphaned foreign keys, discontinued product checks
3. **Aggregation & Conditional Logic** — `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `LARGE`, nested `IF`
4. **Pivot-Style Analysis** — 2D cross-tabs, % of total, quarter/month grouping, calculated fields (profit margin)
5. **Advanced Techniques** — ranking, running totals, `TEXTJOIN`, `MAXIFS`, multi-condition top-N logic

## 🛠️ How It Was Solved

All 30 answers are **live formulas**, not hardcoded values — they recalculate automatically if the underlying data changes. A dedicated `Scratch` sheet holds helper tables (extended order lookups, per-rep revenue totals, a month × rep matrix, and region-filtered product totals) that keep the answer-cell formulas clean while avoiding any edits to the original data sheets.

## 🎓 About

Part of my ongoing Data Analytics learning journey at **The Unlox Academy** — Python fundamentals → SQL → Excel, building toward end-to-end analytics capability.
