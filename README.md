# Support Engineer Labs

Two self-contained, browser-based labs (about 2 hours each) for **technical support engineers** working on API and database products. Built by Dany Vick Distel Pika while preparing for REST API / SQL support roles.

**Live:** https://gomadanyvickdistelpika.github.io/support-engineer-labs/

| Lab | What you practise |
| --- | --- |
| [API Support Lab](api-lab/) | HTTP methods, headers, JSON bodies, `200/201/400/401/403/404/405/415/429`, Bearer API keys, pagination (`limit`/`offset`/`next`), rate limits and `Retry-After`, request IDs for escalation. Ends with a broken customer request (three bugs) and a model reply. Every call is also generated as **curl** and **PowerShell `Invoke-RestMethod`**, plus real exercises against httpbin.org, the GitHub API and the vSphere REST API. |
| [SQL Support Lab](sql-lab/) | `SELECT`, `WHERE`, `LIKE`, `IS NULL`, `ORDER BY`, `COUNT/SUM/AVG`, `GROUP BY ... HAVING`, multi-table `JOIN`s and safe `UPDATE` habits on a four-table payments database. Two tickets: find a double card charge, and explain why a revenue report is too high. Tasks self-check. Includes a Python `sqlite3` exercise. |

## How it works

- Plain HTML + JavaScript, no build step. Open `index.html` or use the GitHub Pages link.
- The API lab simulates a REST API (`api.tally.example`) inside the page; nothing is sent anywhere.
- The SQL lab runs [AlaSQL](https://github.com/AlaSQL/alasql) 4.6.5 in the browser, loaded from jsDelivr.
- Progress is kept in the browser's localStorage.

## The support loop these labs teach

1. Is it us? Check health/status first.
2. Reproduce the exact request or query.
3. Read the status code / result.
4. 4xx or bad data: fix it with the customer. 5xx or a product bug: escalate with the request ID and the query.
5. Reply with a tested fix and a way to prevent it.

All companies, customers and data are invented for practice.

## Licence

MIT
