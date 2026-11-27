# 59framework

[![CI](https://github.com/AnthonyJVS/59framework/actions/workflows/ci-tests.yml/badge.svg?branch=main)](https://github.com/AnthonyJVS/59framework/actions/workflows/ci-tests.yml)

A Python test automation framework built on Playwright and pytest, with a Streamlit
dashboard for running tests and looking at the results.

It covers two kinds of testing:

- **Fixed suites** (UI and API) for a known application, written against Page Objects
  and JSON schemas. By default they target the public demo apps
  [SauceDemo](https://www.saucedemo.com) (UI) and
  [JSONPlaceholder](https://jsonplaceholder.typicode.com) (API).
- **Site Scanner**, a generic check you can point at any URL. It crawls the site,
  reports broken links and JavaScript errors, and times the start page. No Page Objects
  or configuration needed.

Around that there are k6 load tests, Allure reporting, optional failure analysis
through the Gemini API, a Docker image and GitHub Actions workflows.

![Dashboard overview page](docs/images/overview-dark.png)

## Requirements

- Python 3.11 or newer
- Optional:
  - Node.js and Java 8+ for the Allure command line (HTML reports)
  - [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) for load tests
  - a Gemini API key for the dashboard's failure analysis
  - Docker

Without the optional pieces the related features are unavailable: performance tests
skip, and the dashboard disables the k6 button, shows an install hint on the Report
page and turns off the Gemini analysis.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium firefox webkit
npm install -g allure-commandline  # optional, needs Java
cp .env.example .env               # Windows: copy .env.example .env
```

If PowerShell refuses to run `Activate.ps1` because of the execution policy, skip
activation and call the venv's interpreter directly, e.g.
`.venv\Scripts\python -m pytest -m smoke`.

The defaults in `.env.example` work against the demo apps, so nothing needs to be
edited to get the first run going.

## Configuration

### Environments and target URLs

Each file in `config/environments/` is an environment: `dev`, `staging` and `prod`
are included. A file defines `base_url`, `api_base_url`, `default_timeout_ms` and a
`credentials` block. Values can use `${VAR}` or `${VAR:default}` placeholders, which
are filled from the process environment and `.env` (loaded by
`config/config_loader.py`).

Every test resolves its target in this order:

1. An explicit URL: `--base-url` / `TARGET_URL` for the UI, `--api-base-url` /
   `API_TARGET_URL` for the API.
2. The environment chosen with `--env` or `ENV`.
3. `dev`.

An explicit URL replaces the environment's URL but nothing else, so credentials and
timeouts still come from the selected environment. Keep in mind that `.env` is loaded
for every run: a `TARGET_URL` left in it redirects the UI suites and switches on the
Site Scanner.

### Using it for another application

1. Change the URLs and credentials in `config/environments/*.yaml`, or add a new
   `<name>.yaml`. New files are picked up automatically by `--env` and the dashboard.
2. Replace the Page Objects in `framework/pages/`. Tests never contain selectors, so
   this is where the app-specific code lives.
3. Replace the API endpoint class in `framework/api/endpoints/` and the JSON schemas
   in `framework/api/schemas/`.
4. Rewrite the tests under `tests/ui/` and `tests/api/` for the new pages and endpoints.

The Site Scanner, k6 scripts, dashboard and CI don't need any changes.

### Environment variables

| Variable | Used for |
|---|---|
| `ENV` | Environment when `--env` isn't passed (default `dev`) |
| `TARGET_URL`, `API_TARGET_URL` | Explicit UI / API base URL |
| `SAUCE_USERNAME`, `SAUCE_PASSWORD`, `SAUCE_LOCKED_USERNAME` | Credentials referenced by the environment files |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Failure analysis in the dashboard; the model has a default in `dashboard/services/gemini_service.py` |
| `LOG_LEVEL` | Framework log level, `INFO` by default |
| `ALLURE_SERVER_HOST` | Bind address of the dashboard's report server, `127.0.0.1` by default (Docker sets `0.0.0.0`) |

## Running tests

```bash
pytest -m smoke                                    # critical path, chromium
pytest -m "regression or api"                      # everything functional
pytest -m smoke --env staging
pytest -m smoke --browser firefox
pytest --browser chromium --browser firefox --browser webkit
pytest -m regression -n auto --reruns 1            # parallel, one retry per failure
pytest -m performance                              # k6 smoke, skipped without k6
pytest -m unit                                     # no browser, no network
```

Browser selection, headed mode (`--headed`) and the other browser flags come from
pytest-playwright. Parallel runs use pytest-xdist, retries use pytest-rerunfailures.

Markers are `smoke`, `regression`, `api`, `ui`, `scanner`, `cross_browser`,
`performance` and `unit`. They are registered in `pyproject.toml`, and unknown markers
are rejected (`--strict-markers`).

The UI tests talk only to Page Objects. Methods that move to another page wait until
that page is loaded and rendered before returning, so assertions can read the new page
straight away:

```python
def test_standard_user_can_login(login_page: LoginPage, credentials: Mapping[str, str]) -> None:
    inventory = login_page.login(credentials["username"], credentials["password"])
    assert inventory.is_current(), "Login did not land on the inventory page"
    expect(inventory.items.first).to_be_visible()
```

## Site Scanner

```bash
pytest tests/scanner --base-url=https://example.com --scan-depth=2
```

The scanner tests run only when a target URL is given (`--base-url` or `TARGET_URL`);
otherwise they skip. They always use Chromium, whatever `--browser` says.

A scan works in three steps:

1. The start page is loaded in a fresh browser context and its load time is compared
   with a budget.
2. Same-origin pages are crawled breadth-first in the browser, up to depth − 1.
   `console.error` output and uncaught exceptions are recorded along the way.
3. Links on the last level are checked over plain HTTP in parallel (HEAD, falling back
   to GET). Anything that doesn't end in a 2xx or 3xx response counts as broken.

The three tests fail on broken links, on browser errors, and when the start page goes
over the budget.

| Option | Default | |
|---|---|---|
| `--scan-depth` | 1 | Link levels followed from the start page |
| `--scan-max-pages` | 15 | Maximum number of pages opened in the browser |
| `--scan-load-budget-ms` | 10000 | Load budget for the start page |
| `--scan-external` | off | Also check links to other sites (they are never crawled) |
| `--scan-ignore-console=REGEX` | | Ignore console errors matching the regex; can be repeated |
| `--scan-record-video` | off | Record the crawl to `reports/scan_video.webm` |

Results are saved to `reports/scan_results.json`.

## Dashboard

```bash
streamlit run dashboard/app.py
```

The dashboard opens at <http://localhost:8501>. Run it from the repository root: the
theme and the server settings live in `.streamlit/config.toml`. Among other things, that
file binds the server to `localhost` only, because the dashboard starts processes on
your machine.

Runs are configured in the sidebar. A target URL that matches one of the environments
runs the fixed suites against it; any other URL runs the Site Scanner. Pressing
**Run tests** builds a pytest command and runs it in the background. The run continues
if you switch pages or reload the browser, and it can be stopped from the Live run
page. Only one run (tests or k6) can be active at a time.

Pages:

- **Overview**: the latest run, load test and scan, and which optional tools are
  set up.
- **Live run**: the command, progress, counters and the log as it is written. When a
  run finishes you can download the log, re-run only the failed tests (`--last-failed`)
  or send the failure section of the log to Gemini for an explanation.
- **Report**: the latest Allure report, embedded. Requires the Allure command line.
- **Performance**: k6 results. Comparisons and trends only use runs with the same
  script and target.
- **Site scanner**: broken links, console errors (with an option to hide those from
  third-party scripts), every checked link, and the recording if one was made.
- **History**: past runs with pass rate and duration charts.

![Live run page during a test run](docs/images/live-run.png)

## Reports and artifacts

Everything a run produces goes to `reports/`, which is gitignored:

| Path | Contents |
|---|---|
| `allure-results/` | Raw Allure results. Cleared at the start of every pytest run |
| `allure-report/` | HTML report generated by the dashboard |
| `traces/` | Playwright traces of failed UI tests |
| `scan_results.json`, `scan_video.webm` | Latest Site Scanner results and recording |
| `k6_summary.json`, `k6_history.json` | Latest k6 run and the last 100 runs |
| `run_history.json` | Runs started from the dashboard (last 200) |

Failed UI tests get a full-page screenshot and a Playwright trace attached in Allure.
Open a trace with `playwright show-trace reports/traces/<file>.zip`. Outside the
dashboard, view the results with:

```bash
allure serve reports/allure-results
```

When the dashboard regenerates the report, it copies over the previous report's
history, so Allure's trend charts cover more than one run.

## Load tests (k6)

The scripts live in `performance/k6-scripts/`:

- `homepage_load.js` repeatedly loads the target URL.
- `checkout_flow.js` requests the paths listed under `flow_paths` in order.

Both read their settings from environment variables (`TARGET_URL`, `VUS`, `DURATION`,
`P95_MS`, `MAX_FAIL`, `FLOW_PATHS`). `dashboard/services/k6_service.py` fills these
from `performance/perf_config.yaml`, which also holds the default VUs and duration and
the p95 and error-rate thresholds.

SauceDemo is a single-page app whose inner routes return 404 over plain HTTP, so
`flow_paths` contains only `/` for now. For a server-rendered application, list real
routes there.

`pytest -m performance` runs a short check (2 VUs for 5 seconds) against the resolved
base URL. Longer runs are started from the dashboard.

## Docker

`docker/Dockerfile.playwright` builds an image with the Python dependencies,
Playwright browsers, k6 and Allure. The build context is the repository root, and
`.dockerignore` keeps `.env`, `.venv`, `.git` and `reports/` out of the image.

```bash
docker compose -f docker/docker-compose.yml run --rm tests
docker compose -f docker/docker-compose.yml run --rm tests python -m pytest -m regression -n auto
docker compose -f docker/docker-compose.yml up dashboard
```

The `tests` service runs the smoke suite unless you pass a different command.
`dashboard` publishes port 8501, plus 8899 on 127.0.0.1 so that the embedded Allure
report loads. Both services mount `reports/` and read `.env` at runtime if it exists
(this needs Docker Compose 2.24 or newer).

## CI

`.github/workflows/ci-tests.yml` runs on pushes and pull requests to `main` and
`develop`:

- ruff, black and the unit tests;
- the smoke suite on Chromium, Firefox and WebKit, in parallel with one retry;
- a final job that merges the Allure results of the three browsers.

Run manually, the workflow lets you pick the suite (smoke, regression or all), the
environment, and whether to add a k6 run. Setting the repository variable
`PUBLISH_ALLURE_PAGES=true` publishes the report from `main` to the `gh-pages` branch,
keeping its trend history; GitHub Pages has to be enabled for that branch.

`.github/workflows/nightly-regression.yml` runs every day at 02:00 UTC. It runs
smoke, regression and API tests on all three browsers against `dev`, plus a k6 check,
and uploads the merged results and an HTML report as artifacts.

Results also show up in the GitHub job summary as a table of passed and failed tests
(`.github/scripts/allure_summary.py`): per browser in `ci-tests.yml`, and for the merged
results in both workflows.

## Project layout

```text
config/              environment files and the loader
framework/
  core/              BasePage, browser/context options
  pages/             Page Objects for SauceDemo
  api/               API client, /posts endpoint, JSON schemas
  scanner/           crawler, console error capture, page timing
  utils/             schema assertions, test data (Faker), logging
tests/
  ui/, api/          smoke and regression suites
  scanner/           Site Scanner tests and fixtures
  performance/       k6 check run through pytest
  unit/              framework and dashboard logic, dashboard page rendering
dashboard/
  app.py             entry point: sidebar and navigation
  app_pages/         one file per page
  components/        sidebar, live run panel, shared UI helpers
  services/          background runs, pytest/k6 execution, Allure, Gemini, history
performance/         k6 scripts and perf_config.yaml
docker/              Dockerfile and docker-compose.yml
```

Root fixtures, including target URL resolution, failure screenshots and traces, are
in `tests/conftest.py`. Suite-specific fixtures are in the `conftest.py` of each test
folder.

## Development

```bash
ruff check .
black --check .
pytest -m unit
```

These are the same checks the CI lint job runs. Line length is 100 for both tools.

If an application control policy on your machine blocks black's compiled wheel,
install it as pure Python:

```bash
pip install --force-reinstall --no-binary black black
```
