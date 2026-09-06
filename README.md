# Loans24 · Self-Serve Premises Verification (prototype)

A mobile-web prototype of an applicant-led premises verification flow: the applicant
walks their own shop or home with their phone camera, the app captures anchored frames
continuously, and a vision model returns **observations only** — never an approval,
rejection or score.

## Live link

**https://DaenerysDrag.github.io/loans24-premises-verify/**

Open it on a phone. Camera and location need HTTPS, which GitHub Pages provides.

## Two modes

The header badge tells you which mode you are in.

| | Demo mode | Live mode |
|---|---|---|
| Camera, GPS, DIGIPIN, motion, quality gating | real | real |
| Scene observations | replayed | generated from your captured frames |
| Setup needed | none | Anthropic API key on a serverless host |

The GitHub Pages link above runs in **demo mode** — Pages serves static files only, so
`/api/observe` is not available and the app falls back to a replayed observation. Every
other part of the flow is genuinely live.

## Getting live mode

Live mode needs a host that can run `api/observe.js`, the serverless proxy that keeps
the API key server-side. Vercel is the quickest:

1. Import this repo at vercel.com (or drag the folder onto the dashboard).
2. Project → Settings → Environment Variables → `ANTHROPIC_API_KEY` = your key, all environments.
3. Redeploy. The header badge should read `live model · proxy`.

The key is only ever read by the serverless function via `process.env`. It is never sent
to the browser — do not put it in `index.html`.

## What is real and what is stubbed

**Real:** in-app continuous capture, camera permission handling, geolocation with accuracy
radius, DIGIPIN derived from live coordinates, device motion, connection class, on-device
quality gating, and the scene observations in live mode.

**Stubbed:** device integrity attestation, mock-location detection, screen-replay and print
detection, duplicate-premises matching. Gate weights are illustrative, not calibrated.

## Layout

```
index.html        the whole app — no build step
api/observe.js    serverless proxy (Vercel); holds the API key server-side
vercel.json       function config + camera/geolocation Permissions-Policy
DEPLOY.md         deployment notes
```

## DIGIPIN note

The DIGIPIN implementation follows the published India Post grid (4×4 subdivision, 10
levels, bounding box 2.5–38.5 N, 63.5–99.5 E). Verify against India Post's reference
implementation before any production use.
