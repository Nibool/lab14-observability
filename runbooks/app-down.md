Runbook: AppDown

What it means
Prometheus cannot scrape the app (the metric `up` is 0), or there is no `up` metric at all.
The alert fires after 30 seconds. The rule also uses `absent(...)`, because when there are no targets, there is no `up` series at all.

Impact
The app is not available. Users get no answer at all. This is the most serious alert, so the severity is "page".
When AppDown fires, the alerts HighErrorRate and HighLatencyP95 are inhibited, because the app being down is the only message we need.

What to check (in this order)
1. Check the containers:
   `docker compose ps`
   Is the service lab14-app "Up"?
2. Check the target in Prometheus: http://localhost:9090 -> Status -> Target health. Is lab14-app DOWN?
3. Check the query:
   `up{job="lab14-app"}`
4. Look at the last container logs:
   `docker compose logs --tail 50 lab14-app`
5. Check the app directly:
   `curl -s http://localhost:8000/healthz`

How to fix
- Start the app again:
  `docker compose start lab14-app`
- If it does not start, rebuild and start it:
  `docker compose up -d --build lab14-app`
- Wait 1-2 minutes. The alert should go to [RESOLVED] in the webhook output (`docker compose logs -f webhook`).

Escalation
If the app does not start after a rebuild, tell the course instructor or the team lead. Send them the last 50 lines of the logs (step 4).
