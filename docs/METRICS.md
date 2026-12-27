# Optional: GitHub metrics

The profile does not show automatic metrics. With a small number of public repositories, the projects say more than counters do.

If that changes, [lowlighter/metrics](https://github.com/lowlighter/metrics) can generate an image with languages and contribution activity. Its main branch has not changed since December 2023, so check that it still works before relying on it.

## Manual setup

1. Create a **classic personal access token** with no scopes selected and a short expiry date. No scopes is enough for public data.
2. In this repository, open **Settings › Secrets and variables › Actions** and save it as `METRICS_TOKEN`. Never put the token in a file.
3. Create `.github/workflows/metrics.yml` with the content below.
4. Run the workflow once from the **Actions** tab and check the image.
5. Add `![Languages and contribution activity](assets/metrics.svg)` to the README.

```yaml
name: Metrics
on:
  workflow_dispatch:
  schedule:
    - cron: "0 5 * * 1"
permissions:
  contents: write
jobs:
  metrics:
    runs-on: ubuntu-latest
    steps:
      # v3.34, pinned to a commit because this action receives a token
      - uses: lowlighter/metrics@65836723097537a54cd8eb90f61839426b4266b6
        with:
          token: ${{ secrets.METRICS_TOKEN }}
          filename: assets/metrics.svg
          base: ""
          config_timezone: Europe/Lisbon
          plugin_isocalendar: yes
          plugin_isocalendar_duration: half-year
          plugin_languages: yes
          plugin_languages_limit: 6
          plugin_languages_details: percentage
```

Leave out followers, stars, rankings and music. They do not describe engineering work. This workflow has not been run in this repository.
