# n8n-uptime

Off-Railway uptime alarm for our self-hosted n8n. Public only so GitHub Actions minutes are free;
it holds no secrets (they live in Actions secrets) and no workflow content.

- `.github/workflows/uptime.yml` runs every 10 minutes and probes the health webhook.
- Down = 3 failed tries: opens an `n8n-down` issue, posts to Slack, texts Brody when the repo
  variable `SMS_ON` is `true`, or (when the variable is unset) the committed file `sms-on.txt` says `true`. Toggle with `bin/uptime-sms.sh on|off` in n8n-selfhost (the keychain PAT cannot write Actions variables). Recovery closes the issue.
- Secrets: `N8N_HEALTH_URL`, `SLACK_WEBHOOK`, `HL_PIT`, `HL_CONTACT_ID`. Runbook: the private
  `n8n-selfhost` repo README.
