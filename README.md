# Hi, I’m Ahmad Atef

**Data Engineer | Microsoft Fabric & Azure**

I’m developing my data engineering skills with **Python and SQL Server**, with a focus on incremental ingestion, data validation, and Lakehouse pipelines in **Microsoft Fabric**.

## Fabric Skills I’m Learning

- **Storage and architecture:** OneLake, Lakehouse vs. Warehouse, Delta Lake, and medallion architecture (bronze, silver, gold).
- **Ingestion and orchestration:** Data Factory pipelines, Copy activity, notebooks, scheduling, incremental loads, and safe reruns.
- **Transformations and modeling:** PySpark, Spark SQL, T-SQL, Delta `MERGE`, deduplication, fact and dimension tables, and star schemas.
- **Operating pipelines:** Data quality tests, monitoring, troubleshooting, Delta and Spark performance, access controls, Git, and deployment pipelines.
- **Later:** Eventstreams, Eventhouse and KQL for real-time data, plus dbt for SQL models and tests in Fabric Warehouse.

## Planned project: E-commerce Clickstream Pipeline

I’m planning a batch pipeline for synthetic `page_view`, `add_to_cart`, and `purchase` events.

1. **Ingest with Python:** Read JSON batches, separate malformed records, and deduplicate valid events by `event_id`.
2. **Model with SQL:** Build a daily, session-level funnel for views, cart adds, and purchases. Use the event timestamp rather than the ingestion timestamp.
3. **Move to Fabric:** Use PySpark and Delta tables for raw events (bronze), validated events (silver), and funnel metrics (gold).

**Acceptance tests:** Replaying a batch must not increase the purchase count. A late purchase must update the day it occurred.

## Tech Stack

**Data engineering focus**

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-087F8C?style=for-the-badge) ![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge) ![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

**Other tools**

![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

## Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmedatefx/) [![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/@https://medium.com/@DataEng.)

<details>
<summary>GitHub stats and activity</summary>

![](https://github-readme-stats.vercel.app/api?username=Fab-DE&theme=shadow_green&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://nirzak-streak-stats.vercel.app/?user=Fab-DE&theme=shadow_green&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=Fab-DE&theme=shadow_green&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

### 🏆 GitHub Trophies
![](https://github-profile-trophy.vercel.app/?username=Fab-DE&theme=radical&no-frame=false&no-bg=true&margin-w=4)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

### 🔝 Top Contributed Repo
![](https://github-contributor-stats.vercel.app/api?username=Fab-DE&limit=5&theme=dark&combine_all_yearly_contributions=true)

---
[![](https://visitcount.itsvg.in/api?id=Fab-DE&icon=0&color=0)](https://visitcount.itsvg.in)

</details>

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
