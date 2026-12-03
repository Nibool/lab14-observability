Runbook: HighErrorRate

What it means
More than 2% of requests to the app return a 5xx error (for example 503).
The alert fires when this stays true for 1 minute and the app gets more than 0.5 requests per second.

Impact
Some users get an error instead of their orders. The app is still running, but it does not work correctly for part of the users.

What to check
1. Open Grafana, dashboard "lab14 - RED", and look at the panel "Errors - 5xx ratio". Check when the errors started.
2. Check the error ratio in Prometheus (http://localhost:9090/query):
   `sum(rate(http_requests_total{job="lab14-app", status=~"5.."}[1m])) / sum(rate(http_requests_total{job="lab14-app"}[1m]))`
3. Check which route has the errors:
   `sum by (route, status) (rate(http_requests_total{job="lab14-app"}[1m]))`
4. Look at the logs in Grafana, Explore, data source Loki:
   `{service="lab14-app"} | json | status >= 500`
5. Take one request_id from an error line and search for it:
   `{service="lab14-app"} |= "REQUEST_ID"`
   You will see two lines: the error message and the request summary.
6. Check if something changed recently (a new deploy or a changed setting).

How to fix
- If the errors come from the fault switch, set the error rate back to 0:
  `curl -s -X POST "http://localhost:8000/chaos?error_rate=0"`
- If it does not help, restart the app:
  `docker compose restart lab14-app`
- Wait 1-2 minutes. The alert should go to [RESOLVED] in the webhook output (`docker compose logs -f webhook`).

Escalation
If the errors continue after the restart, tell the course instructor or the team lead and send them the request_id from the logs and the time when the errors started.
