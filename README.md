<div align="center">

# 📍 Loans24 · Self-Serve Premises Verification

**The loan applicant films their own shop or home on their phone, and nobody has to visit.**

A mobile-web prototype of an applicant-led address check. The app guides one continuous in-app recording through a
short list of shots, checks each frame for quality on the phone, reads GPS and turns it into a DIGIPIN, and sends the
frames to a vision model that returns **observations only**. Three gates turn those signals into *Verified*,
*Grey zone* or *Could not verify*.

> *The model describes what it sees. It never approves, rejects or scores.*

![HTML](https://img.shields.io/badge/HTML%20%2B%20JS-single%20file-E34F26?style=flat-square&logo=html5&logoColor=white)
![Build](https://img.shields.io/badge/build%20step-none-555?style=flat-square)
![Claude](https://img.shields.io/badge/vision-Claude%20Opus%205-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Vercel](https://img.shields.io/badge/live%20mode-Vercel%20function-000?style=flat-square&logo=vercel&logoColor=white)
![Pages](https://img.shields.io/badge/demo-GitHub%20Pages-222?style=flat-square&logo=github&logoColor=white)
![DIGIPIN](https://img.shields.io/badge/geo-DIGIPIN-1a56db?style=flat-square)

### [▶ Open the live demo](https://daenerysdrag.github.io/loans24-premises-verify/) · [🚀 Deploy notes](DEPLOY.md)

<br/>

<img src="docs/media/01-preflight.png" width="250" alt="Preflight screen: the address under verification, two questions (are you there, is someone helping) and a device check" />&nbsp;&nbsp;
<img src="docs/media/03-capture.png" width="250" alt="Capture screen: live camera with a recording timer, a framing guide, coaching text and progress across four shots" />&nbsp;&nbsp;
<img src="docs/media/04-result.png" width="250" alt="Result screen: Verified, address confirmed, with three gate scores" />

<sub>Preflight → guided capture → result, on a 390 px phone viewport. Open the link on a phone. Camera and location need HTTPS, which Pages provides.</sub>

</div>

---

## The problem

Before a small-business loan is paid out, the lender has to confirm that the shop or home on the application exists
and that the applicant is actually there. Today that usually means sending a field agent. It's slow and expensive,
and it's often the last step that holds up the payout. Asking applicants to upload photos instead is easy to fake:
a gallery picture, someone else's shop, a photo of a screen.

## The solution

| Step | What happens | Why |
|---|---|---|
| **1 · Preflight** | The address is shown, with two questions: *Are you there right now?* and *Is someone holding the phone for you?* Then a device check: camera, location, motion sensors, connection. | "Not right now" costs the applicant nothing; it schedules a reminder. Saying someone is helping is a signal, not a failure. |
| **2 · Plan** | A capture assistant explains the shots: shop front, signboard, inside and the lane for a business; building, door and street for a home. | The applicant knows what's coming, about 60–90 seconds. |
| **3 · Capture** | One continuous recording **inside the app**, with coaching for each shot and an on-device quality gate that holds each shot until it's sharp and steady. | No gallery access, so no uploads of old or borrowed photos. |
| **4 · Observe** | Frames go to a vision model that returns structured JSON: premises type, signboard text and whether it matches the declared name, 2–4 setup observations each with a confidence and a reason, and **what it could not see**. | It reports what it observed. It doesn't decide. The lender keeps the decision. |
| **5 · Decide** | Three gates combine the location, motion and model signals into one of three outcomes. | Clear passes need no human. Only the grey zone goes to a person. |

### The three gates

| Gate | Runs | Inputs (from `decide()` in `index.html`) |
|---|---|---|
| **1 · Usability** | on the phone | Every shot passed the on-device quality check |
| **2 · Location** | server | GPS accuracy (≤30 m → 92, ≤80 m → 80, worse → 66, denied → 48), +4 if the premises type matches, +4 / −10 for the signboard name |
| **3 · Integrity** | server | Starts at 88; −16 if the motion trace shows the phone barely moved, −6 without GPS, −4 if someone else is filming |

**Verified** if Location ≥ 80 and Integrity ≥ 75 · **Could not verify** if Integrity < 55 · otherwise **Grey zone**,
which a person confirms within hours. The cut-offs are configurable per lender. The weights are illustrative, not calibrated.

---

## 🖼️ Tour

<table>
<tr>
<td width="33%" valign="top"><img src="docs/media/02-plan.png" alt="The capture assistant explains the four shots"/><br/><sub><b>Plan.</b> The assistant lists the shots before recording starts.</sub></td>
<td width="33%" valign="top"><img src="docs/media/05-observations.png" alt="Model observations: premises type, signage text, inventory, fixtures, trade consistency, stated limits"/><br/><sub><b>Observations.</b> Each line has a confidence and the visible evidence, and the model lists its own blind spots.</sub></td>
<td width="33%" valign="top"><img src="docs/media/06-signals.png" alt="Signal bundle table with GPS accuracy, DIGIPIN, coordinates, motion trace and stubbed checks"/><br/><sub><b>Signal bundle.</b> Everything the gates used. The stubbed checks are labelled <code>stub</code>.</sub></td>
</tr>
</table>

<sub>Screenshots taken in demo mode in headless Chromium. The camera is Chromium's built-in test pattern (hence the green frame), and the location (Begum Bridge Road, Meerut) and phone motion were simulated. On a real phone, all of these are live.</sub>

---

## Two modes

The badge in the header says which mode is running.

| | Demo mode | Live mode |
|---|---|---|
| Camera, GPS, DIGIPIN, motion, quality gating | real | real |
| Scene observations | replayed (one shop, one home) | generated from your captured frames |
| Setup needed | none | an Anthropic API key on a serverless host |

The **GitHub Pages link runs in demo mode.** Pages serves static files only, so `/api/observe` isn't there and the app
falls back to a replayed observation. Everything else in the flow is live.

### Getting live mode

Live mode needs a host that runs `api/observe.js`, the serverless proxy that keeps the API key on the server. Vercel is the quickest:

1. Import this repo at vercel.com (or drag the folder onto the dashboard).
2. Project → Settings → Environment Variables → `ANTHROPIC_API_KEY` = your key, all environments.
3. Redeploy. The header badge should read `live model · proxy`.

The key is only read by the serverless function through `process.env` and is never sent to the browser. Don't put it in `index.html`.

---

## Real vs stubbed

| Real | Stubbed |
|---|---|
| In-app continuous capture and camera permissions | Device integrity attestation |
| Geolocation with accuracy radius | Mock-location detection |
| DIGIPIN from the live coordinates | Screen-replay and print detection |
| Device motion trace and connection class | Duplicate-premises matching |
| On-device quality gating | Calibrated gate weights |
| Scene observations (live mode) | |

## Architecture

```mermaid
flowchart LR
    P[Phone browser<br/>index.html] -->|camera + GPS + motion| G1{Gate 1<br/>on-device quality}
    G1 --> F[Frames<br/>JPEG, ≤768 px]
    F -->|POST /api/observe| V[Vercel function<br/>api/observe.js]
    V -->|key from env| M[Claude vision<br/>observations-only JSON]
    M --> D[Gates 2 + 3]
    P -->|DIGIPIN, accuracy,<br/>motion, assisted| D
    D --> R[Verified · Grey zone · Could not verify]
```

## Layout

```
index.html        the whole app: UI, capture, DIGIPIN, gates, no build step
api/observe.js    serverless proxy (Vercel); holds the API key server-side
vercel.json       function config + camera/geolocation Permissions-Policy
DEPLOY.md         deployment notes
docs/media/       README screenshots
```

Run locally: `python3 -m http.server` in the repo root, then open `http://localhost:8000` (browsers allow the camera on localhost).

## Limitations

- **DIGIPIN** follows the published India Post grid (4×4 subdivision, 10 levels, 2.5–38.5 °N, 63.5–99.5 °E). Check it against India Post's reference implementation before production use.
- **The model sees the first three shots** (front, board and inside, or building, door and street). For a business, the lane shot is captured but not sent.
- **The proxy forwards the request body as-is.** Before a public live deployment, fix the model and `max_tokens` on the server and add rate limiting, so the endpoint can't be used to spend the key on other requests.
- **Motion** is a simple peak-acceleration check, not matched against the video frame by frame.
- Addresses and business names in the demo are fictional.
