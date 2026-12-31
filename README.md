# dsh-action

English | [简体中文](./README.zh-CN.md)

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Run%20DeepSeek%20Harness-blue?logo=github)](https://github.com/marketplace/actions/run-deepseek-harness)

Start an ephemeral **DeepSeek Harness** (`dsh`) web session from GitHub Actions,
hand yourself a temporary link, and sign in with a password.

One action lives here, with a `tunnel` input choosing how the link is published:

| `tunnel` | Needs |
|---|---|
| `cloudflare` (default) | nothing — or a tunnel token for a stable hostname |
| `ngrok` | an [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |

Everything else is the same either way: the same password gateway, the same
`dsh` installation, the same inputs, the same session lifetime.

What you get: a run that prints something like

```
https://relay.example.com     password: <your-password>
```

Open the link, type the password, and you are in the harness — in your browser,
from anywhere.

## Installation

There is no package to install: this is a composite GitHub Action that installs
`dsh` and the tunnel agent on the runner at run time. Use it in a workflow in
either of two ways:

- **In this repository:** add the secrets below, then run the bundled `dsh.yml`
  workflow from **Actions → DeepSeek Harness → Run workflow** (see
  [Quick start](#quick-start)).
- **In another repository:** reference `shaowenchen/dsh-action@main` from a step
  (see [Using it from another repository](#using-it-from-another-repository)).

### Local updates

This repository is a GitHub Action, not a DSH profile plugin — there is no
`dsh plugin` install step, and local `link:`/`file:` installs are not supported.
Editing a local checkout does not change any workflow. Commit and push changes
to `github.com/shaowenchen/dsh-action` first, then use the pushed ref from a
workflow (`uses: shaowenchen/dsh-action@main`, or pin a commit/tag); no local
path is read at run time.

## Secrets

Create these under **Settings → Secrets and variables → Actions → Secrets**.

| Secret | Required | What it is |
|---|---|---|
| `API_KEY` | yes | Your model API key |
| `PASSWORD` | yes | The password you sign in with |
| `NGROK_TOKEN` | for ngrok | An [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |
| `CLOUDFLARE_TOKEN` | no | A [Cloudflare tunnel token](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/) for a stable hostname; unset = a random `trycloudflare.com` link |
| `BASE_URL` | no | Model API endpoint; empty = official DeepSeek |
| `MODEL` | no | Model id(s), comma-separated; the first is the default |

`PASSWORD` and `MODEL` also have fields on the Run-workflow form, so a one-off
password or model can be tried without editing secrets; `session_hours` sets the
session's duration, `tunnel` picks how the link is published, and `version`
picks the `dsh` release. `API_KEY`, `BASE_URL`, `NGROK_TOKEN` and `CLOUDFLARE_TOKEN` are
secrets end to end — a workflow input is plain text any reader of the run sees.

The `PASSWORD` field is the exception worth naming: it is a secret *and* a form
field, so a value typed there is visible in the run. That is consistent with the
action, which prints the password in the run's Summary by design — but if you
would rather it never appear in plain text, leave the field blank and set the
secret only.

## Quick start

Add `API_KEY` and `PASSWORD`. That is all — the default tunnel is Cloudflare,
whose quick tunnel needs no account and no extra secret. (For ngrok instead, add
`NGROK_TOKEN` and pick it from the form.) Then: **Actions → DeepSeek Harness →
Run workflow**. Open the link from the run's **Summary**, type your password, and
start working — the session opens on a ready workspace, so there is nothing to
set up first.

The session ends when you hit **Cancel workflow**, or when its duration runs out
— 4 hours by default, or pick 1, 2, *unlimited* on the form. One choice drives
both the session's own deadline and the job's `timeout-minutes`, so they cannot
disagree. Nothing survives the end of the run; the runner is discarded with the
job.

## Model routing

Two values decide which model answers. Both are written into
`$DSH_HOME/settings.yaml`, the file `dsh` reads at startup — `dsh` has no
command-line flag for a model, so this file is the only place the choice can
live:

| | Where it comes from | Notes |
|---|---|---|
| **Base URL** | the `BASE_URL` secret | Empty = the official DeepSeek endpoint |
| **Model** | `MODEL` secret, overridable by the `model` field for one run | Comma-separated for several; the first is the default |
| **API key** | the `API_KEY` secret, and nothing else | Never an input — workflow inputs are plain text in the run |

Leave `BASE_URL` unset to use the official DeepSeek endpoint, where `API_KEY` is
your DeepSeek key and `MODEL` selects among the endpoint's own models. Set it to
point at any OpenAI-compatible gateway, where `MODEL` names the ids that gateway
serves.

`MODEL` and the `model` field are independent of `BASE_URL`. Both default to
`deepseek-v4-flash`, the default model used by this action. On the official
endpoint it is pinned as the model selection. On a custom gateway it is
registered as the only default model entry unless you explicitly provide a
different `MODEL` or `model` value.

### Describing a custom gateway's models

An entry may carry optional metadata, separated by `|`:

```
model: 'deepseek-v4-flash|DeepSeek V4 Flash (via Gateway)|128000|4096'
```

That is `id|name|contextWindow|maxTokens`, and the last three are optional —
The entry above is registered with the route's defaults. Declaring a capacity
matters because a gateway is not a catalog `dsh` knows: without it, every model
inherits the same defaults (262144 context, 32768 output), which may be far more
than your gateway really accepts.

The field names are `dsh`'s own (`maxTokens`, not `maxOutput`). A section or
field spelled any other way — `llm-custom` with `protocol`/`baseUrl`, say — is
read as an empty configuration, and the session then fails its first turn with
`NO_ADAPTER`, not at startup. If you see that, check the spelling.

```yaml
# one run against a different model, no secret edits:
gh workflow run dsh.yml -f model=some-other-model
```

## Using it from another repository

Reference the action at the repository root; `tunnel` defaults to Cloudflare:

```yaml
name: dsh
on:
  workflow_dispatch:

jobs:
  dsh:
    runs-on: ubuntu-latest
    # The session's lifetime: 360 is the runner's ceiling. See below for how to
    # end a session earlier without the job being killed at this limit.
    timeout-minutes: 360
    steps:
      # No actions/checkout: the session gets its own scratch workspace, so
      # there is no need to fetch this repository first.
      - uses: shaowenchen/dsh-action@main
        with:
          api_key: ${{ secrets.API_KEY }}
          password: ${{ secrets.PASSWORD }}
          base_url: ${{ secrets.BASE_URL }}   # omit for official DeepSeek
          model: ${{ secrets.MODEL }}         # omit with base_url
```

Nothing sets `session_hours`, so the session has no deadline of its own and runs
until the job's `timeout-minutes` ends it. To have the session stop *itself*
first — which is what lets the action shut down cleanly instead of being killed
at the ceiling — pass `session_hours` a little below the job's timeout, and give
`timeout-minutes` a few minutes of headroom for setup and teardown:

```yaml
    timeout-minutes: 260
    steps:
      - uses: shaowenchen/dsh-action@main
        with:
          session_hours: 4
          # …the other inputs as above
```

That is a *quick* tunnel: no Cloudflare account, no extra secret. Add
`cloudflare_token: ${{ secrets.CLOUDFLARE_TOKEN }}` to use a named tunnel
instead — but note its link then comes from the dashboard, not the run.

For ngrok instead, set `tunnel` and add its credential:

```yaml
      - uses: shaowenchen/dsh-action@main
        with:
          tunnel: ngrok
          api_key: ${{ secrets.API_KEY }}
          password: ${{ secrets.PASSWORD }}
          ngrok_token: ${{ secrets.NGROK_TOKEN }}
```

To give the session the repository instead, check it out and point at it:

```yaml
      - uses: actions/checkout@v4
      - uses: shaowenchen/dsh-action@main
        with:
          workspace_dir: ${{ github.workspace }}
          # …the other inputs as above
```

The session starts in a fresh, empty `workspace/` directory of its own, so it
begins with a clean slate — nothing from this repository is in the way. That
directory is also the one `dsh` runs from, so the session's own default working
directory is the same empty place rather than the checkout. Point
`workspace_dir` at another path to work somewhere else, as above.

## Choosing a tunnel

The `tunnel` input chooses the way in; the session is the same either way.

| | Cloudflare Tunnel | ngrok |
|---|---|---|
| Credential | none, or `CLOUDFLARE_TOKEN` | `NGROK_TOKEN` (required) |
| Hostname | random `*.trycloudflare.com`, or your own | random `*.ngrok-free.app` |
| Stable across runs | yes, with a named tunnel | no (free tier) |
| Link printed in the run | yes for a quick tunnel; **no** for a named one | yes |
| Link discovery | cloudflared's metrics API, then its log | ngrok's own API |

**Cloudflare, no account.** Leave `cloudflare_token` empty and a *quick tunnel*
starts: Cloudflare mints a random `*.trycloudflare.com` hostname with no login,
no certificate and no account behind it. This is the least setup of any option
here.

**Cloudflare, named tunnel.** Set `CLOUDFLARE_TOKEN` to a tunnel token from the
Zero Trust dashboard and the hostname is the one you configured, so the link is
the same every run. Because the tunnel is *remotely-managed*, one thing differs
from every other option here:

- **The link is not printed, and cannot be.** Cloudflare routes to the connector
  without ever telling it the public hostname, so neither the metrics API nor
  the agent's log has it, and there is nothing local to discover. Use the
  hostname you configured for this tunnel — the action warns with this reminder
  rather than pretending a link it cannot know. **The session itself is
  unaffected**: it comes up normally behind the tunnel; only the printed link is
  missing.
- **Its ingress is dashboard-side.** The dashboard's configuration is
  authoritative for a remotely-managed tunnel and overrides anything the command
  line would say about it, so point the tunnel's public hostname at
  `http://localhost:3080` there — service type **HTTP**, not HTTPS. Cloudflare
  terminates TLS at its edge and the gateway speaks plain HTTP on the runner, so
  choosing HTTPS gives a tunnel that connects and a page that never loads. No
  flag this action can pass does any of this for you.

  `3080` is the **password gateway**, not `dsh` itself. Pointing the tunnel at
  `dsh`'s own port (`13080`) skips the password gate, and `dsh`'s `/api` Host
  fence would refuse the tunneled requests anyway — the gateway is what makes a
  tunnel work at all (see [Why there is a password gateway](#why-there-is-a-password-gateway)).

If you want a Cloudflare link printed in the run like the other options, use a
**quick tunnel** — that is the one path whose hostname the action can read back.

### One session at a time, per repository

The gateway port is fixed at `3080`, so two sessions in the same job would
collide; this repository's workflow keys its `concurrency` group to the
repository and a second run queues. A workflow in *another* repository is
unaffected — it gets its own runner. The action also assumes a fresh runner.

## Why there is a password gateway

`dsh` has no password concept, and its built-in link is not something you can
safely paste into a chat. Three facts about `dsh web` (verified against
`0.1.2-rc.1`) force the shape of this action:

1. It authenticates with a random **launch token** printed in its own log, and
   the URL *is* the token — anyone who sees the link is logged in.
2. The cookie it mints is bound to the request **authority**: the cookie name is
   `dsh-auth-<hash(authority)>` and the signed payload carries the same value. A
   browser arriving through a tunnel presents the tunnel's host, so the cookie
   `dsh` computes server-side never matches the one the browser holds.
3. `/api` sits behind a Host fence (a DNS-rebinding defense) that accepts only
   loopback, the deployment's own LAN addresses, or an explicitly declared
   `--trusted-host`. A tunnel gives every request a public Host.

So a plain TCP tunnel to `dsh` cannot work, and publishing the token link leaks
the credential.

This action puts a small reverse proxy (`scripts/gateway.mjs`) in front instead,
and it owns both ends of the connection:

```
browser ──https(tunnel)──▶ gateway ──http(loopback)──▶ dsh
          gateway's cookie          dsh's cookie,
          (password login)          held only in the gateway
```

The gateway strips every `dsh-auth-*` cookie out of browser traffic, keeps
`dsh`'s own cookie to itself, and re-mints it from the launch token it reads off
dsh's log whenever `dsh` restarts. The browser only ever holds the gateway's own
signed session cookie — so the link in the job log is safe to share with anyone
who also has the password, and a `dsh` restart behind the scenes does not log
you out.

WebSocket traffic (`/api/remote.mux`, the RPC mux) is proxied too, which is why
the UI is actually live rather than just rendering.

`dsh` listens on the runner's loopback only, and the tunnel is the only way in.
It refuses `--host 0.0.0.0` on purpose; it does not need it here, because the
gateway reaches it over loopback on the same machine.

## dsh runs natively, not in a container

`dsh` is installed with `npm` on the runner and run directly, so the version is
chosen per run and no image is involved. Nothing needs mounting either: the
session gets a scratch workspace on the runner rather than a view of this
repository.

Two consequences worth knowing:

- **The version dropdown.** `0.3.0-rc.4` is the pinned default, and `latest`
  resolves npm's `latest` tag at install time so it never goes stale. CI runs
  the gateway end-to-end suite against **both** options, because the gateway
  depends on `dsh` internals (the launch token, the authority-bound cookie, the
  `/api` Host fence) that a new release could change.
- **Nothing is persisted.** A session is gone when the run ends.

## Inputs

`ngrok_token` and `cloudflare_token` are not interchangeable — the selected
tunnel reads only its own credential, and the other is ignored.

| Input | Default | Description |
|---|---|---|
| `api_key` | — | Model API key (**required**) |
| `version` | `0.3.0-rc.4` | dsh version to install; `latest` or the pinned release |
| `password` | — | Password guarding the link (**required**). Set it to your `PASSWORD` secret |
| `tunnel` | `cloudflare` | Which tunnel to use: `cloudflare` or `ngrok` |
| `ngrok_token` | — | ngrok authtoken (**required** for a link with `tunnel: ngrok`) |
| `cloudflare_token` | — | Cloudflare tunnel token; unset = a quick tunnel (used with `tunnel: cloudflare`) |
| `base_url` | — | Model API endpoint; empty = official DeepSeek |
| `model` | `deepseek-v4-flash` | Model id(s), comma-separated; the first is the default. An id may be `id\|name\|contextWindow\|maxTokens` |
| `session_hours` | no limit | How long the session may run, in hours; `0` or empty means no self-imposed limit (the job's `timeout-minutes` still applies) |
| `workspace_dir` | empty `workspace/` | The directory to work in; also where `dsh` runs from. A name resolves under the session home |
| `extra_args` | — | Extra flags for the `dsh` command |
| `log_level` | — | `debug` prints more detail |

## Repository layout

| Path | What it is |
|---|---|
| `action.yml` | The action; its `tunnel` input selects Cloudflare or ngrok |
| `scripts/action.sh` | Orchestration: install dsh, run it, gateway, tunnel, session lifetime |
| `scripts/gateway.mjs` | Password gate and reverse proxy (zero dependencies) |
| `scripts/settings.mjs` | Writes the model configuration (both routes) into `$DSH_HOME/settings.yaml` |
| `scripts/session-summary.sh` | Publishes the link and password to the job summary |
| `tests/gateway.e2e.mjs` | The gateway driven against a real `dsh` (CI, both dsh versions) |
| `tests/url-discovery.mjs` | Public-URL discovery for each tunnel, against stub agents |
| `tests/session-cookie.mjs` | The gateway cookie's bounded and unlimited expiry branches |
| `.github/workflows/dsh.yml` | The `workflow_dispatch` entry point for this repo |
| `.github/workflows/ci.yml` | Lint + the gateway end-to-end suite, on every offered dsh version |

## Development and testing

There is no build step and no `package.json`; the action runs
`scripts/action.sh` directly. CI (`.github/workflows/ci.yml`) runs lint plus the
gateway end-to-end suite against both offered versions (`0.3.0-rc.4` and
`latest`).

Run the local checks with Node.js 24:

```bash
# shell and JavaScript syntax
for script in scripts/*.sh; do bash -n "$script"; done
shellcheck --severity=warning scripts/*.sh
node --check scripts/gateway.mjs
node --check scripts/settings.mjs
node --check tests/gateway.e2e.mjs
node --check tests/url-discovery.mjs
node --check tests/session-cookie.mjs

# no dsh, no network
node tests/url-discovery.mjs
node tests/session-cookie.mjs
```

The gateway end-to-end suite (`tests/gateway.e2e.mjs`) needs a real `dsh` and a
running gateway; the header of that file lists the commands that start both.

## Notes and limits

- **Sessions are public-if-guessed.** The tunnel hostname is random but the
  session is reachable by anyone with the link *and* the password. ngrok's free
  tier also shows an interstitial warning page before the harness loads.
- **A Cloudflare quick tunnel is for trying things, not for keeping them.** It
  is explicitly aimed at testing and development, carries no SLA, caps
  concurrent in-flight requests at 200 (past which requests get `429`), and its
  hostname is minted per connection — a restart gives a different link. Two
  protocol caveats, both measured against a live quick tunnel rather than read
  off a doc: Server-Sent Events are not supported at all, and a WebSocket
  upgrade negotiated over **HTTP/2** is answered `500` by the trycloudflare
  Worker in front (a Worker limitation — it cannot proxy the `101`). The
  upgrade over HTTP/1.1 works, browsers do the WebSocket handshake on HTTP/1.1,
  and this session's live traffic is the WebSocket mux rather than SSE — so the
  session should be unaffected. Treat that as expected-but-unproven: it is the
  one thing worth confirming with a real browser before relying on a quick
  tunnel for anything that matters.
- **A named tunnel's ingress and link both live in the dashboard.** The action
  cannot set the service URL for you, and the connector is never told its own
  hostname, so no link is printed for a named tunnel — see
  [Choosing a tunnel](#choosing-a-tunnel).
- **The password is required, and is never generated for you.** Pass it in —
  the `PASSWORD` secret, or the workflow form to override it for one run. An
  empty value stops the run with an error instead of inventing one, because a
  password nobody chose is a password nobody can sign in with once the log
  scrolls away.
- **The password is printed in the log, and is not masked** — deliberately.
  That is the deliverable, so masking it would hide it from the very job summary
  that has to display it. Treat the run log the way you would treat the link.
  The API key *is* masked.
- **Duration, and what "unlimited" can mean.** The form offers 1, 2, 4 hours
  (4 by default) or *unlimited*, which sets both the session's own deadline and
  the job's `timeout-minutes`. *Unlimited* asks for the runner's ceiling (360
  minutes, the documented maximum for a GitHub-hosted job), because nothing can
  outlive the runner — so it means "no self-imposed limit", not "forever". The
  action also takes a `session_hours` input (0 = no limit) if you drive it from
  your own workflow, where you set `timeout-minutes` yourself.
- **One session at a time per repository** — sessions would claim the same
  gateway port, so the workflow keys its `concurrency` group to the repository
  and a second run queues.
- **The session starts empty.** It gets a fresh `workspace/` directory of its
  own, not a copy of this repository, so it cannot read or modify the action
  that launched it. `dsh` itself runs from that directory too — a session's
  fallback working directory, the sandbox's writable root, and the `.env` dsh
  loads at boot all resolve against it — so the checkout is not reachable
  through any of them. Point `workspace_dir` at an absolute path to work on code
  that is already on the runner.
- **Nothing survives the run.** The runner is discarded with the job, and the
  session's workspace goes with it.

## License

MIT
