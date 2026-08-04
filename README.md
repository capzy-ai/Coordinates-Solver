<div align="center">

<img src="https://capzy.ai/capzy-icon.png" alt="Capzy" width="96" />

# Coordinate-Click Captcha Solver

**Send an image + prompt, get back click coordinates. Works on any click-based captcha.**

[![Solve cost](https://img.shields.io/badge/from-%240.001%20%2F%20solve-%23ff5d2a)](https://capzy.ai/solvers)
[![Speed](https://img.shields.io/badge/avg%20solve-%3C3%20seconds-%2322c55e)](https://capzy.ai/solvers/coordinates)
[![Uptime](https://img.shields.io/badge/uptime-99.9%25-%2322c55e)](https://capzy.ai/status)
[![License: MIT](https://img.shields.io/badge/license-MIT-%23ff5d2a)](LICENSE)

[Live Demo](https://capzy.ai/solvers/coordinates/demo) ·
[Get Free $0.10 Credit](https://capzy.ai/auth/register) ·
[Dashboard](https://capzy.ai/dashboard) ·
[Full Docs](https://capzy.ai/docs) ·
[Pricing](https://capzy.ai/solvers)

</div>

---

## What this repo is

Copy-pasteable examples for solving **Coordinate-Click Captcha** through the
[Capzy](https://capzy.ai) HTTP API — no SDK required. Pure curl, Python,
and Node.js using the raw API. Easy to read, easy to port, easy to audit.

## What is Coordinate-Click Captcha?

A generic task for captchas that require clicking specific points on an image. Send the image and a text description of what to click; Capzy returns the (x, y) coordinates. Useful for custom captchas, Chinese character selection, and icon matching puzzles.

## Why Capzy

- **From $0.001 per solve.** Flat pricing — no tiers, no retainer, no monthly minimum.
- **<3 seconds average solve.** Production-grade speed.
- **Drop-in compatible.** `createTask` / `getTaskResult` protocol. If your code already speaks the standard solver shape, swap the host to `https://api.capzy.ai`.
- **$0.10 in real credits on sign-up.** No card. 100 free test solves.

## Pricing

| Task type | When to use | Cost / solve |
|-----------|-------------|-------------:|
| `CoordinatesTask`               | Proxyless (Capzy supplies the IP) | **$0.001**   |

For consistency across the target site, use the proxy variant with the
**same proxy your session is already running through** — the solver
mints the token from that IP, so when you submit it back through the
same proxy everything looks consistent.

## 60-second quickstart

```bash
# 1. Sign up — gets you $0.10 in free credits (100 solves)
open https://capzy.ai/auth/register

# 2. Copy your API key from the dashboard
#    https://capzy.ai/dashboard/api-keys

# 3. Run any example
export CAPZY_KEY="capzy_..."
bash examples/curl/basic.sh
```

Minimal Python:

```python
import requests, time

KEY = "capzy_xxxxxxxxxxxxxxxxxxxxxxxx"

# 1) Create the task
created = requests.post("https://api.capzy.ai/createTask", json={
    "clientKey": KEY,
    "task": {
        "type": "CoordinatesTask",
        "body": "/9j/4AAQSkZJRgABAQ...",
        "comment": "click all traffic lights"
    },
}).json()
task_id = created["taskId"]

# 2) Poll until ready
while True:
    result = requests.post("https://api.capzy.ai/getTaskResult", json={
        "clientKey": KEY, "taskId": task_id,
    }).json()
    if result["status"] == "ready":
        break
    time.sleep(2)

print(result["solution"])
```

That's the whole protocol. The rest of this repo is just that, in every
language we could think of.

## Pick your language

| Language        | Example                                       |
|-----------------|-----------------------------------------------|
| **curl / bash** | [`examples/curl/basic.sh`](examples/curl/basic.sh)    |
| **Python**      | [`examples/python/basic.py`](examples/python/basic.py) |
| **Node.js**     | [`examples/nodejs/basic.js`](examples/nodejs/basic.js) |

See [`examples/README.md`](examples/README.md) for setup details.

## Request envelope

```json
{
  "clientKey": "capzy_xxxxxxxxxxxxxxxxxxxxxxxx",
  "task": {
    "type": "CoordinatesTask",
    "body": "/9j/4AAQSkZJRgABAQ...",
    "comment": "click all traffic lights"
  }
}
```

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `type` | `string` | yes | CoordinatesTask |
| `body` | `string` | yes | Base64-encoded image |
| `comment` | `string` | yes | Text instruction describing what to click (e.g. 'click all traffic lights') |

Full reference in [`docs/parameters.md`](docs/parameters.md).

## Response shape

When the task is ready (`status: "ready"`), `solution` contains:

| Field | Type | Notes |
|-------|------|-------|
| `coordinates` | `array` | Array of {x, y} objects — the click points |

### How to use the result

Click each (x, y) coordinate in order on the target site's image. Use your own browser session — Capzy doesn't perform the clicks itself.

## Features

- Capzy proprietary object detection + classification
- Works with any text prompt
- Returns multiple coordinates per image
- Under 3-second solve time

## FAQ

**How accurate is it?** Very accurate for common objects (vehicles, signs, animals). For unusual prompts, accuracy depends on how well our classifier can match the description.

## What you'll need

- A Capzy API key — [sign up](https://capzy.ai/auth/register) (free, $0.10 credit).
- Network access to `https://api.capzy.ai`.

## Other captcha types

Capzy solves 25+ captcha types. Full catalog at
[capzy.ai/solvers](https://capzy.ai/solvers). Each type has its own
solver repo on [github.com/capzy-ai](https://github.com/capzy-ai).

## The Capzy platform

Capzy is web access infrastructure for modern automation. Beyond captcha solving:

| Product | What it does |
|---------|--------------|
| **[Solver API](https://capzy.ai/solvers)** | Solve 25+ captcha types through one HTTP API. |
| **[Cloud Browser](https://capzy.ai/browser)** | Real remote Chrome over CDP / WebSocket, billed per GB. |
| **[Fingerprint API](https://capzy.ai/fingerprints)** | Coherent, authentic browser fingerprints on demand. |
| **[Proxies API](https://capzy.ai/proxies)** | Global proxy egress with simple per-GB pricing. |
| **[Web Scraper API](https://capzy.ai/web-scraper)** | Fetch, render, bypass anti-bot, and extract in one call. |

One API key and one wallet balance across every product.

## Keywords

`coordinate-click captcha solver`, `coordinate-click captcha captcha solver`, `coordinate-click captcha bypass`, `coordinate-click captcha api`, `solve coordinate-click captcha`, `coordinate-click captcha solving service`, `captcha solver`, `captcha solving api`, `automated captcha solver`, `captcha bypass api`

## License

[MIT](LICENSE).

---

<div align="center">

**[Sign up for free credits →](https://capzy.ai/auth/register)**

Built by [Capzy](https://capzy.ai). Issues + PRs welcome.

</div>
