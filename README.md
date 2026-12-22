# Service Health Monitor

A small Python tool that checks an HTTP endpoint and prints the result as JSON. It uses only the standard library at runtime.

## Output

```json
{
  "url": "https://example.com",
  "healthy": true,
  "status_code": 200,
  "response_time_ms": 123.45,
  "error": null
}
```

A 2xx response is healthy. The request times out after 5 seconds. The exit code is `0` for a healthy target and `1` for an unhealthy or unreachable one, so scripts and schedulers can detect failures.

## Run with Python

```bash
TARGET_URL=https://example.com python3 healthcheck.py
```

`TARGET_URL` defaults to `https://example.com`.

## Run with Docker

The container runs as a non-root user.

```bash
docker build -t service-health-monitor:local .
docker run --rm -e TARGET_URL=https://example.com service-health-monitor:local
```

## Tests and CI

```bash
python3 -m pip install -r requirements-dev.txt
python3 -m pytest -v
```

On every push and pull request, GitHub Actions runs the tests, builds the image and runs the container against a local server, checking both a successful response and a 404.

## Scheduled checks on Linux

A `systemd` service and timer can run the container every five minutes. See [deploy/systemd](deploy/systemd/README.md) for installation and log inspection.
