# GitHub Actions V2Ray config tester

This workflow speed-tests public V2Ray configs on a temporary GitHub-hosted
computer. It does not use your phone or PC for the test traffic.

Default sources:

- CAA Iran-verified
- 0xRadikal Top 100
- iampedii/whitedns-sub
- patterniha/Free-Configs

It first latency-tests up to 1,000 configs, then download/upload speed-tests
70 of the configs that passed, selected as a balanced mix of protocols and
countries so the closest servers cannot crowd out the rest. The best 55 are
speed-tested a second time and must pass again (stability check). Ranking
uses log-scale speed plus bonuses for protocols that survive Iranian DPI
filtering (VLESS Reality, Trojan/TLS, Hysteria2), exit countries closer to
Iran, stability, and configs that survived previous runs. Duplicate servers
(same exit IP or endpoint) are removed, and the final list caps any single
country at 10 and any single protocol at 40%. Previous winners re-enter the
next run as candidates, and the tester refreshes every 3 hours. Results are ranked mainly by
download speed, with upload speed also counted. Each result shows the
exit IP and its country. Configs in `fastest.txt` / `fastest-base64.txt`
are renamed to `Country #tag - Download X Mbps - Upload Y Mbps`, for
example `Germany #3 - Download 120.50 Mbps - Upload 45.25 Mbps`.

## Easiest setup: one file, no Git needed

1. Sign in to GitHub and create a new **public** repository, for example
   `v2ray-tester`. Public repositories get free standard GitHub Actions
   minutes. Do not add private or paid configs to a public repository.
2. In the new repository, open **Actions**.
3. Choose **set up a workflow yourself**.
4. Delete the sample YAML.
5. Paste the complete contents of
   `.github/workflows/test-configs.yml` from this package.
6. Click **Commit changes**.
7. Open **Actions → Test V2Ray configs → Run workflow**.
8. Keep the default numbers for the first run and click **Run workflow**.
9. When the run finishes, open it. The ranking table is on the run summary
   page.
10. Download the **v2ray-speed-results** artifact at the bottom of the run
    page. Inside it:
    - `fastest.txt` — top 45 configs, one per line
    - `fastest-base64.txt` — the same top 45 as a base64 subscription
- `fragment.txt` / `fragment-base64.txt` — TLS-fragmentation copies of the
  top TLS configs, for when a config shows ping but pages do not load
- `fragment-profile.json` — the same fragment configs as a sing-box profile
  (Streisand/Hiddify) with an auto-select urltest group
- `hall-of-fame.txt` / `hall-of-fame-base64.txt` — configs that survived
  5 or more runs
    - `results-sorted.csv` — ranked country/exit-IP/delay/download/upload table
    - `summary.md` — readable ranking
    - `valid.txt` — every config that passed the latency stage

Import `fastest.txt` or `fastest-base64.txt` into Streisand, V2Box, or
Hiddify.

## Alternative setup: upload this folder

Extract the zip, then upload its contents to a new public GitHub repository,
keeping this exact path:

```text
.github/workflows/test-configs.yml
```

Then run it from **Actions → Test V2Ray configs → Run workflow**.

## Settings you can change when running

- **max_configs**: how many configs enter the latency stage. Default: 1000.
- **speedtest_top**: how many latency winners get speed-tested. Default: 60.
- **amount_kb**: KB downloaded and uploaded for each config. Default: 2048.
  Larger values are a little more stable but take longer and use more of the
  free servers' bandwidth.
- **threads**: latency-test concurrency. Default: 50. The speed stage is
  capped at 5 at a time so simultaneous tests distort each other less.

## Changing the source lists

Edit the `SOURCES` block near the top of
`.github/workflows/test-configs.yml`. Put one public subscription URL per
line. Plain-text and base64 subscriptions are both accepted.

## Important limitation

GitHub's computer is outside Iran. These results measure speed from GitHub's
network, not from Irancell. A config can be fast here and still be blocked or
slow on Irancell. Use the tester to remove dead and slow configs, then test
the finalists briefly on Irancell itself.

Public configs are run by unknown operators. Do not use them for banking or
sensitive logins, and never put a private/paid config in this public tester.
