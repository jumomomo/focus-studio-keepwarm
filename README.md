# focus-studio-keepwarm

Public, secret-free cron watchdog that sends an unauthenticated HTTP GET to `https://jumomomoo.cloud.run/readyz` every 4 minutes (`*/4 * * * *`) so the Cloud Run service stays warm.

## Workflows

- `.github/workflows/keepwarm.yml` (`schedule: */4 * * * *` UTC + `workflow_dispatch`)
- Target URL: `https://jumomomoo.cloud.run/readyz` (public readiness endpoint, returns `{"ready":true,"service":"workbuddy2api"}`, requires no credentials)

Note: GitHub automatically disables scheduled workflows after 60 days of no repository activity (scheduled workflows also run on the default branch).
