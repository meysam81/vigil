<h1 align="center">vigil</h1>

<p align="center">
  <strong>Collects Content Security Policy violation reports and sends one daily digest<br>to Slack or Discord, instead of leaving you with a flood of raw POSTs.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/vigil/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/vigil/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/vigil/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/vigil?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/vigil?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/vigil"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="go.mod"><img alt="Go version" src="https://img.shields.io/github/go-mod/go-version/meysam81/vigil?logo=go&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/vigil/pkgs/container/vigil"><img alt="Image built FROM scratch" src="https://img.shields.io/badge/image-FROM%20scratch-2496ED?logo=docker&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/vigil/pkgs/container/vigil"><img alt="linux/amd64 and linux/arm64" src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-2496ED?logo=linux&logoColor=white&style=flat-square"></a>
  <a href="#verify-the-image"><img alt="Image signed with cosign" src="https://img.shields.io/badge/signed-cosign-5b3cc4?logo=sigstore&logoColor=white&style=flat-square"></a>
</p>

Turn on CSP reporting and every visitor's browser starts posting JSON at you: thousands of
requests a day on a busy site, most of them about the same few problems. vigil is the endpoint
those reports go to. It stores each one in Redis and, once a day, tells you what actually broke:

```text
Vigil CSP Report — 2026-12-08T10:00:00Z to 2026-12-09T10:00:00Z (24h 0m)
Total violations: 40

Top Violated Directives:
  • script-src-elem — 7
  • connect-src — 7
  • font-src — 6

Top Blocked Origins:
  • cdn.example.com — 9
  • tracker.example.net — 7

Top Pages:
  • /checkout — 13
  • /login — 9

Recent Samples:
  • script-src-elem console.log('test') (https://cdn.example.com/script.js:272:74)
```

That is a shortened digest of 40 generated reports. A real one also ranks browsers, dispositions
(`enforce` or `report`) and source files.

vigil is one static Go binary in a `FROM scratch` image, and the raw reports stay in your own
Redis.

## Quick start

vigil needs a Redis to write to. Save this as `compose.yml` and run `docker compose up -d`:

```yaml
services:
  vigil:
    image: ghcr.io/meysam81/vigil
    ports:
      - "8080:8080"
    environment:
      REDIS_HOST: redis
      # SLACK_WEBHOOK_URL: https://hooks.slack.com/services/...
      # DISCORD_WEBHOOK_URL: https://discord.com/api/webhooks/...
    depends_on:
      - redis
  redis:
    image: redis:8
    volumes:
      - redis-data:/data
volumes:
  redis-data:
```

Send it a report. `vigil sample` prints valid ones, so you do not need a browser to try it:

```sh
docker run --rm ghcr.io/meysam81/vigil sample --count 3 --random |
  curl -i -X POST -H 'Content-Type: application/reports+json' --data-binary @- http://localhost:8080
```

`204 No Content` means the three reports are stored.

## Point your CSP at it

Put vigil behind HTTPS on a hostname of its own (`csp.example.com` below) and name it in the
headers your site sends. Sending all three covers old and new browsers:

```text
Content-Security-Policy: default-src 'self'; report-uri https://csp.example.com; report-to csp-endpoint
Reporting-Endpoints: csp-endpoint="https://csp.example.com"
Report-To: {"group":"csp-endpoint","max_age":86400,"endpoints":[{"url":"https://csp.example.com"}]}
```

To watch a policy before you enforce it, send the same directives as
`Content-Security-Policy-Report-Only`.

vigil accepts both report formats on `POST /`:

| Format                      | Content type                                   | Body                                   |
| --------------------------- | ---------------------------------------------- | -------------------------------------- |
| Legacy (`report-uri`)       | `application/csp-report` or `application/json` | one object with a `csp-report` key     |
| Reporting API (`report-to`) | `application/reports+json`                     | an array of reports, stored one by one |

Any other content type, or a body that is not JSON, gets a `400`.

## The daily digest

Set `SLACK_WEBHOOK_URL`, `DISCORD_WEBHOOK_URL` or both (incoming-webhook URLs, `https://` only).
With neither set, vigil only collects.

- The digest goes out once a day at 10:00 UTC. Move it with `REPORT_SCHEDULE_HOUR` and
  `REPORT_SCHEDULE_MINUTE`.
- It covers everything since the last digest that was delivered, so a day that failed to send is
  not lost: the next one includes it.
- A day with no violations sends nothing.
- A failed delivery is retried up to 5 times, 3 to 20 seconds apart. If Slack succeeds and Discord
  does not, only Discord is tried again the next day.

## Configuration

Everything is an environment variable.

| Variable                 | Default | Meaning                                          |
| ------------------------ | ------- | ------------------------------------------------ |
| `REDIS_HOST`             |         | Redis hostname. Required.                        |
| `REDIS_PORT`             | `6379`  | Redis port.                                      |
| `REDIS_DB`               | `0`     | Redis database number.                           |
| `REDIS_PASSWORD`         |         | Redis password.                                  |
| `REDIS_SSL_ENABLED`      | `false` | Connect to Redis over TLS.                       |
| `REDIS_KEY_TTL`          | `720h`  | How long a report is kept (30 days).             |
| `SLACK_WEBHOOK_URL`      |         | Slack incoming webhook for the digest.           |
| `DISCORD_WEBHOOK_URL`    |         | Discord webhook for the digest.                  |
| `REPORT_SCHEDULE_HOUR`   | `10`    | Hour of the digest, UTC, 0 to 23.                |
| `REPORT_SCHEDULE_MINUTE` | `0`     | Minute of the digest, 0 to 59.                   |
| `REPORT_MAX_RETRIES`     | `5`     | Retries after a failed delivery.                 |
| `REPORT_RETRY_MIN_DELAY` | `3s`    | Shortest wait between retries.                   |
| `REPORT_RETRY_MAX_DELAY` | `20s`   | Longest wait between retries.                    |
| `PORT`                   | `8080`  | Port to listen on.                               |
| `MAX_BODY_SIZE`          | `65536` | Largest request body accepted, in bytes.         |
| `RATELIMIT_MAX`          | `20`    | Burst of requests one client may send.           |
| `RATELIMIT_REFILL`       | `2.0`   | Requests a client earns back per second.         |
| `CORS_ENABLED`           | `true`  | Answer CORS preflights.                          |
| `CORS_ALLOWED_ORIGINS`   | `*`     | Comma-separated origins allowed to post reports. |
| `LOG_LEVEL`              | `info`  | Log verbosity, such as `debug` or `warn`.        |

## What is stored

Each report is kept as the raw JSON the browser sent, under a key of its own
(`csp:<unix-nanoseconds>:<random>`), and expires after `REDIS_KEY_TTL`. A sorted set,
`vigil:timeline`, indexes the keys by arrival time so the digest can read one day without scanning
the keyspace. vigil adds nothing to a report. Apart from the reports, the request log names the
client address, and the rate limiter keeps a counter per client in the same Redis.

## Operating it

- `GET /healthz` answers `200` with a small JSON body; `GET /metrics` serves Prometheus metrics for
  the HTTP server. Both are on the same port as the collector, so keep them off the public route.
- Each client gets a token bucket (`RATELIMIT_MAX`, `RATELIMIT_REFILL`). Over the limit, vigil
  answers `429` with `Retry-After`; every response carries `X-Ratelimit-Total` and
  `X-Ratelimit-Remaining`. The client is the first address in `X-Forwarded-For`, or `X-Real-Ip`,
  so run vigil behind a reverse proxy that sets one of them and drops whatever the client sent.
- `ghcr.io/meysam81/vigil:latest` is the newest CI build, not the newest release. In production,
  pin a release: `ghcr.io/meysam81/vigil:v0.3.0`.
- Prefer a binary? Every [release](https://github.com/meysam81/vigil/releases) has archives for
  Linux, macOS and Windows.

### Verify the image

Images are built for `linux/amd64` and `linux/arm64` by this repository's `ci` workflow and
signed with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), without a
long-lived key:

```sh
cosign verify ghcr.io/meysam81/vigil:v0.3.0 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/meysam81/vigil/.github/workflows/ci.yml@refs/heads/main
```

## Contributing and security

Bug reports and fixes are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Please report
vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If vigil saved you from building this yourself, a [star](https://github.com/meysam81/vigil) helps
other people find it.
