# Stellantis vehicles worker

A small web service that logs into a Stellantis account (Peugeot, Citroën, ...) with a headless
browser and returns the OAuth authorization `code`. It is meant as a helper for the Home Assistant
`stellantis-vehicles` integration: the Stellantis login page only works in a real browser, so this
worker does the browser part and hands the code back.

## How it works

FastAPI + Playwright (headless Chromium). One browser is started at boot and shared; requests are
handled one at a time (a lock guards the browser).

`POST /` runs this flow:

1. Opens a fresh browser context and navigates to the given Stellantis authorize `url`.
2. Waits for the Gigya login form (`#gigya-login-form`), types email and password, submits.
3. Waits for the consent form (`#cvs_from`) and clicks authorize.
4. The OAuth redirect goes to a custom `mym...://` scheme the browser cannot load. That failed
   request is intercepted and the `code` query parameter is read from it. The worker waits for that
   event (up to `TIMEOUT_PAGE`) before closing the browser context, so a late or early redirect is
   handled.
5. Returns the code.

## API

### `POST /`

JSON body:

| Field | Required | Description |
|---|---|---|
| `url` | yes | Stellantis OAuth authorize URL |
| `email` | yes | Account email |
| `password` | yes | Account password |
| `timeout_page` | no | ms for navigation and the code wait (overrides `TIMEOUT_PAGE`) |
| `timeout_input` | no | ms for waiting on form elements (overrides `TIMEOUT_INPUT`) |
| `debug` | no | Accepted but currently has no effect: logging is always on |

Responses:

- `200` `{"code": "<authorization code>"}`
- `400` `{"message": "<error> [<process_id>]", "code": 400}`. For unexpected failures the message is
  only the exception type, e.g. `TimeoutError; see worker stage logs`: details are in the logs.

CORS is open (`*`). There is no authentication: do not expose it publicly without a gateway in front.

### `GET /health`

Opens a blank page in a throwaway context; if that fails, Chromium is restarted. Returns
`{"status": "ok"}`. Point an uptime pinger at it to keep a free-tier host awake.

## Configuration

Environment variables, read at container start:

| Variable | Default | Description |
|---|---|---|
| `TIMEOUT_PAGE` | `50000` | ms for `page.goto`, load-state waits and the code wait |
| `TIMEOUT_INPUT` | `50000` | ms for waiting on the login and consent form elements |

```
docker run -e TIMEOUT_PAGE=120000 -e TIMEOUT_INPUT=120000 -p 3000:3000 <image>
```

Notes:

- Timeouts apply **per step**, not in total. With both set to 200 s, a request failing late can take
  several minutes, and it blocks other requests meanwhile (shared browser lock). Make sure the
  caller's HTTP timeout is long enough.
- A value in the request body overrides the environment variable.
- At startup, each variable set in the environment is logged, e.g.
  `Config overridden by environment: TIMEOUT_PAGE=120000`.

## Logging

Logging is always on, written to stdout with a UTC timestamp and a per-request `process_id`.
Login URLs and raw exception messages are deliberately not logged.

- **Stages:** every step is logged as `START`, `DONE` or `FAIL <stage> after <seconds>`, with the
  exception type on failure, e.g. `FAIL page.wait_for_selector:authorize after 200.01s (TimeoutError)`.
  The stage name tells you which timeout applied: `authorize` and the email/password selectors use
  `TIMEOUT_INPUT`; `page.goto`, `page.wait_for_load_state` and `oauth.code_received` use `TIMEOUT_PAGE`.
- **Navigations:** every main-frame navigation is logged with method, URL path and parameters, e.g.
  `POST https://host/path params: client_id=x&state=***&password=***`. Values of keys containing
  `pass`, `token`, `code`, `secret`, `assertion`, `sig`, `state` or `nonce` are masked. Everything
  else (including the email) is shown.
- **Browser lock:** time spent waiting for the shared browser lock is logged.

## Run

```
docker build -t stellantis-worker .
docker run -p 3000:3000 stellantis-worker
```

`render.yaml` deploys it as a Docker web service on Render. Local: `pip install -r requirements.txt`,
`playwright install chromium`, `uvicorn main:app --port 3000`.

## Tests

```
python -m unittest test_oauth_code_wait
```

The tests use a fake browser (no Chromium, no dependencies, no login). They cover delayed, early and
missing OAuth callbacks, isolation between requests, and the request-logging masking.

## Known limitations

- `/health` uses `wait_for(..., timeout=10000)`, which is seconds, not milliseconds.
- Some state (`process_start`, `force_debug`) is global and shared between requests.
- Login selectors are tied to the current Stellantis/Gigya pages and may break if those change.
