### Hi, I'm Lev

I'm a data engineer in Limassol, Cyprus. I build data platforms: pipelines, streaming, governance and the infrastructure under them. I also build tools for AI agents.

I like owning things end to end, and I don't call something done until it's proven. Sometimes that means breaking it on purpose to see if the alerts fire.

**A crash I fixed:** on macOS 27.0.1 the [Zephium](https://github.com/zephium-browser/Zephium) browser crashed as soon as YouTube opened, because WebKit can leave out a navigation response. My [fix](https://github.com/zephium-browser/Zephium/pull/274) is merged.

**A bug I found:** rusqlite could report a row as saved when it wasn't. `query_row` returned `Ok` even when the commit of an `INSERT ... RETURNING` failed. In my test 2,000 inserts returned `Ok`, and 376 rows were in the database. I [reported it](https://github.com/rusqlite/rusqlite/issues/2049), and the maintainer [fixed it](https://github.com/rusqlite/rusqlite/pull/2059).

**Day to day:** Python, SQL, Airflow, Spark, Kafka, Debezium, BigQuery, Trino, Terraform, Kubernetes, GCP.

Most of my own projects are private.

[LinkedIn](https://www.linkedin.com/in/levneganov) · [X](https://x.com/levoely)
