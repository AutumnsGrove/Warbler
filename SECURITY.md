# Security

Warbler is a private voice-training app for one person. It runs on one machine on a Tailscale tailnet and, from
Phase 2 on, will hold that person's own voice recordings. This file says how to report a problem and what the
security model is, so a report lands in the right place.

## Reporting

**Do not open a public issue for a vulnerability.** This repository is public. Report privately through
GitHub's [private vulnerability reporting](../../security/advisories/new), which goes only to the maintainer.

Please include what you did, what happened, what you expected, and the smallest input that reproduces it. If the
report involves a recording or a Tailscale login, do not paste it: describe the shape of it instead, and say
that you have one.

There is no bounty. This is one person's project, and a clear report is thanks enough.

## The model, in one paragraph

There are no accounts and no passwords. The container's port is published to `127.0.0.1` on the host only, and
`tailscale serve` is the sole way in. On top of that the server requires the Tailscale identity header naming
the one allowed login, and allows only the app's own Host names. `/healthz` and `/api/busy` are exempt because
the host calls them itself, and they return nothing personal. The app makes no outside network calls at
runtime and loads no third-party scripts, fonts or icons. Updates are pulled by a host watcher, never pushed
by the app, and the app never names an image to update to (see [`docs/update.md`](docs/update.md)).

The most sensitive asset is the recordings of the operator's voice, which stay under `data/` on the host and
are never committed. The Tailscale login lives only in the host's `.env`.

## What is a vulnerability here

- Reaching any API route without the identity header, or with a login that is not the allowed one.
- Reading or writing a file outside `data/` through a request (path traversal, a crafted WAV header).
- Making the app fetch from, or send to, an address outside the tailnet.
- Making the update route run or pull anything other than the published `latest` image.
- Anything that adds personal data to `/healthz` or to the logs.

## What is not

- "No passwords": that is the design, and the tailnet plus the identity header is the boundary.
- Anything that requires the attacker to already be on the tailnet and able to run code on the operator's
  devices or on the host.

## Supported versions

Warbler is deployed from `main`. Only the current `main` is supported; there are no maintenance branches.
