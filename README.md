# JobsPilot_Scraper

Daily scheduled scraper for fresh junior MERN / React / Node jobs in Mumbai, posted to the JobsPilot app via GitHub Actions.

## GitHub Actions Setup

Add the following repository secret under **Settings → Secrets and variables → Actions**:

- `INGEST_SECRET` — Bearer token matching the JobsPilot ingest API

The workflow in `.github/workflows/daily-scrape.yml` runs daily at `01:30 UTC` (`07:00 IST`) and can also be triggered manually via **Actions → Daily job scrape → Run workflow**.
