<p align="center">
  <img src="assets/hero-ring.svg" alt="Yash Joshi, data engineer" width="100%">
</p>

I've spent 5+ years building data systems across industries: platforms from scratch, millions of rows, six figures saved in costs.

I focus on two things:

- **Strong foundations:** CI/CD, infrastructure as code, orchestration, monitoring, data quality.
- **Real scale:** jobs that handle massive data, cookbooks and reusable AI skills and plugins that teams actually use, and alerting.

Outside work I share what I learn on [First Principles Data Engineering](https://www.youtube.com/@FirstPrinciplesDE) and stay close to the data community. Curious, right-sizing, always building.

## Latest video

**SQL anti-patterns: 9 mistakes, each run as a wrong query next to its fix.** `SELECT *` on 40 columns reads 68 MB where 3 columns read 0.5 MB.

<details>
<summary>What's in it</summary>

- Reads too much: `SELECT *`, casting a timestamp to compare it, the index habit
- Wrong answers: a join that double counts a `SUM` (322M against the true 158M)
- Changing data: two mistakes on tables that change under you
- Every query has a "See performance" cell with the query profile

Code: [sql-anti-patterns](https://github.com/firstprinciplesde/sql-anti-patterns) · Channel: [@FirstPrinciplesDE](https://www.youtube.com/@FirstPrinciplesDE)
</details>

## Projects

One repo per video, all runnable on the Databricks Free Edition.

<details>
<summary><b>databricks-cost-tracking</b>: read your Databricks bill from the system tables</summary>

<br>

- 8 notebooks: setup view, a tour of every system table, billing tables, grain and joins, tags, cost questions
- Shows a join that gets the total wrong next to the right one
- [Repo](https://github.com/firstprinciplesde/databricks-cost-tracking)
</details>

<details>
<summary><b>etl-benchmarks</b>: what one ETL pipeline costs on each Databricks compute option</summary>

<br>

- 14 setups, 294 runs, a full load plus six days at three data sizes
- Serverless standard is the cheapest or close to it at every size; all-purpose costs about double a job cluster
- Check the numbers in one command: `python3 scripts/check_numbers.py`
- [Repo](https://github.com/firstprinciplesde/etl-benchmarks)
</details>

<details>
<summary><b>pyspark-anti-patterns</b>: 9 PySpark mistakes next to their fixes</summary>

<br>

- Slow, memory hungry and wrong-result mistakes, timed on 10 million mock orders
- Example: a Python UDF takes 2.55 s, the built-in `when()` takes 0.42 s
- [Repo](https://github.com/firstprinciplesde/pyspark-anti-patterns)
</details>

<details>
<summary><b>sql-anti-patterns</b>: 9 SQL mistakes next to their fixes</summary>

<br>

- Reads-too-much, wrong-answer and changing-data mistakes, with the bytes and files read
- [Repo](https://github.com/firstprinciplesde/sql-anti-patterns)
</details>

<details>
<summary><b>data-contracts-on-databricks-demo</b>: two data contracts, checked on every pull request</summary>

<br>

- Checked in CI before any data exists, enforced on write, tested again after load
- Try the schema check in two minutes, no Databricks needed
- [Repo](https://github.com/firstprinciplesde/data-contracts-on-databricks-demo)
</details>

## What I use

- **Platform:** Databricks (Declarative Pipelines, Asset Bundles, Delta, system tables), AWS (Glue, Athena, OpenSearch)
- **Code:** Python, PySpark, SQL
- **Infrastructure:** Terraform, CI/CD
- **Reporting:** Tableau, Power BI, Grafana
- **AI:** LLM pipelines, semantic search, reusable Claude skills and plugins

## Reach me

[LinkedIn](https://www.linkedin.com/in/firstprinciplesde/) · [YouTube](https://www.youtube.com/@FirstPrinciplesDE) · yash.joshi@mail.mcgill.ca
