# Deploying this prototype

Two modes. The app detects which one it is in and shows a badge in the header.

- **Demo mode** — real camera, real GPS, real DIGIPIN, replayed model observation. Works with zero setup.
- **Live mode** — the same, but the scene observations are generated from your actual captured frames.

## Fastest route (about 5 minutes, demo mode)

1. Go to vercel.com and sign in with GitHub.
2. Drag this whole folder onto the Vercel dashboard, or push it to a GitHub repo and click Import.
3. Deploy. You get an HTTPS URL. Open it on your phone.

Camera access needs HTTPS, which Vercel gives you automatically. It will not work from a local file.

## Adding live mode (about 15 more minutes)

1. Go to console.anthropic.com, create an API key, and add a small amount of credit.
   A 60-second capture sends 3 images and costs well under a rupee.
2. In Vercel: Project > Settings > Environment Variables.
   Name: `ANTHROPIC_API_KEY`   Value: your key   Scope: all environments.
3. Redeploy. The header badge should read "live model · proxy".

The key lives only in the Vercel environment variable and is used by `api/observe.js`
on the server. It is never sent to the browser. Do not paste it into `index.html`.

## Checking it worked

- Header badge shows `live model · proxy`
- On the result screen, "Model version" reads `claude-opus-5` rather than `replayed`
- The rationale text describes what is actually in front of your camera

If the model call fails, the app falls back to a replayed observation and shows a red
banner saying so. It never breaks.

## What is real and what is stubbed

Real: in-app continuous capture, camera permission handling, geolocation with accuracy
radius, DIGIPIN derived from live coordinates, device motion, connection class,
on-device quality gating in the flow, and the scene observations in live mode.

Stubbed: device integrity attestation, mock-location detection, screen-replay and print
detection, duplicate-premises matching. Gate weights are illustrative, not calibrated.

Say this out loud in the walkthrough. It reads as rigour, not weakness.

## DIGIPIN note

The DIGIPIN implementation follows the published India Post grid (4x4 subdivision,
10 levels, bounding box 2.5-38.5 N, 63.5-99.5 E). Verify against India Post's
reference implementation before any production use.
