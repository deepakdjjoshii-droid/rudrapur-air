# rudrapur-air
Free public twice-daily PM2.5/AQI bulletin for Rudrapur, Uttarakhand (English/Hindi), published via GitHub Pages (README.md).

## Layout
- `rudrapur_air.py` — fetches, corrects, archives and renders the bulletin (README.md; rudrapur_air.py).
- `template.html` — page layout and wording in English/Hindi, with `{{PLACEHOLDER}}` tokens replaced by `render()` (README.md; rudrapur_air.py).
- `.github/workflows/update.yml` — twice-daily GitHub Actions job and Pages deploy (README.md).
- `README.md` — setup, operation, method and limits.
- `reports/`, `research_notes/Udham Singh Nagar air accountability/` — accountability research reports/notes, not runtime code.

## Run
- `python rudrapur_air.py` — normal update: last 10 days + 3-day forecast (rudrapur_air.py).
- `python rudrapur_air.py --backfill 2026-10-10` — rebuild the archive from a date (README.md).
- Keys from env `OPENAQ_KEY`, `FIRMS_KEY` (optional `SITE_URL`), or `keys.env` beside the script or one folder up; Python standard library only (README.md; rudrapur_air.py).
- CI uses Python 3.12 and runs `python rudrapur_air.py` (.github/workflows/update.yml).

## Test
- No tests or test commands appear in the input.

## Data and outputs
- `data/daily.csv` — one row/day: estimate, category, model, Kashipur monitor, correction factor, fires, night mixing height, wind, rain, dust (README.md; rudrapur_air.py).
- `data/hourly/YYYY-MM.csv` — hour-by-hour estimate, model and monitor values (README.md).
- `docs/index.html` + `docs/daily.csv` — generated published site; `preview.html` is also written at repo root (rudrapur_air.py). Regenerate outputs rather than hand-editing them.
- Archive starts 10 Oct 2026 (README.md); `data/` and `docs/` are committed back by Actions (.github/workflows/update.yml).

## Gotchas
- Rudrapur has no official monitor: figures are a corrected forecast for a ~40 km-wide town grid, not a street reading; it misses spikes such as Diwali fireworks and often overstates dust (README.md).
- Correction: pooled monitor/forecast ratio over 10 days from 9 OpenAQ monitors; Kashipur weight 2, others 1; clamped 0.6–1.5, needs ≥36 matched hours (rudrapur_air.py).
- If <36h, reuse the last saved factor; today blends the 10-day factor with today's ratio only if ≥12h today (rudrapur_air.py). Past-day fallback must not use look-ahead data (rudrapur_air.py).
- Sources: Open-Meteo/CAMS (no key), OpenAQ (key), NASA FIRMS VIIRS (key) (README.md). Missing OpenAQ/FIRMS key skips that source; Open-Meteo failure aborts with nothing changed (rudrapur_air.py).
- Preserve atomic CSV writes (temp file + `os.replace`) so a crash mid-write cannot wipe the archive (rudrapur_air.py); if FIRMS is unavailable, keep prior fire counts (rudrapur_air.py).
- Schedule: cron `30 0 * * *` and `30 10 * * *` = 06:00/16:00 IST, plus `workflow_dispatch`; concurrency `cancel-in-progress: false` (.github/workflows/update.yml).
- Pages deploy sometimes cannot see the just-uploaded artifact: the workflow retries once after `sleep 30` — do not remove (.github/workflows/update.yml).
- `keys.env` must never go online (README.md). Categories follow CPCB 24-hour PM2.5 bands; the hourly strip reuses them as a guide (README.md).
- GitHub pauses scheduled jobs after 60 days without activity; daily commits count as activity, otherwise run manually from the Actions tab (README.md).
- Public repo with a live site: commit only after checking the generated page; never commit `keys.env`.
