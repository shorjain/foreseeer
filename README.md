# Foreseeer

**A product of [Anekone](https://anekone.com).**

Demand forecasting for local retail, right in your browser. Drop in a CSV of your sales history and get a multi-method forecast (trend, seasonality, and a confidence range) in about two seconds. Nothing gets uploaded anywhere. All the math happens on your machine.

**Live site:** https://foreseeer.com

---

## What it does

- Three forecasting methods: **Holt's Trend** (the default), **Exponential Smoothing**, and **Moving Average**
- Detects whether sales are climbing, flat, or sliding, and catches weekly patterns like weekend rushes
- Puts a 90% confidence range on every forecast day, so planning isn't based on a single guess
- Shows the quick stats first: average daily sales, volatility, week-over-week growth, and the best day
- Runs 100% in the browser. Sales data never leaves the device.

## Ask Anekone

The About page includes a small assistant that answers questions about Anekone and Foreseeer. It answers only from a short fact list (`PROFILE` in `worker.js`) and uses Google's Gemini API. The API key never touches the browser: a small Cloudflare Worker sits in the middle and holds it, so the key can't be read from the page source.

The Worker handles busy periods gracefully: it starts with a lighter model, waits and retries on a "high demand" (429/503) response, and falls back to a second model before giving up. If it still can't answer, visitors see a friendly message pointing them to info.anekone@gmail.com.

## Tech

Plain HTML, CSS, and vanilla JavaScript. No framework, no build step, no npm. Fonts are Syne, DM Sans, and DM Mono from Google Fonts (plus Space Grotesk for the Anekone wordmark). The assistant backend is one Cloudflare Worker calling the Gemini API.

## Files

| File | What it is |
|------|------------|
| `index.html` | Landing page plus the whole forecasting engine (all the JS lives here) |
| `about.html` | About page (the company behind the product) plus the Ask Anekone assistant |
| `worker.js` | The Cloudflare Worker `ask-anekone`: the assistant's backend, where the API key lives |
| `Images/` | Favicons and a sample CSV |

## Running it locally

It's static, so there's nothing to build. Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. Forecasting works fully offline. The assistant needs the Worker deployed, and the Worker only accepts requests from foreseeer.com and anekone.com.

## Deploying the assistant backend

1. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com).
2. In [dash.cloudflare.com](https://dash.cloudflare.com), go to **Workers & Pages → Create → Create Worker**, name it `ask-anekone`, and deploy the starter.
3. **Edit code**, replace everything with `worker.js`, and **Deploy**.
4. **Settings → Variables and Secrets → Add**: type *Secret*, name `GEMINI_API_KEY`, value = your key. Deploy again.
5. The Worker is served at `https://ask-anekone.<subdomain>.workers.dev/`. `WORKER_URL` in `about.html` expects the subdomain `anekone`.

## Editing what the assistant knows

The assistant only knows the facts in the `PROFILE` array at the top of `worker.js`, one fact per line. Add or edit a line, then redeploy the Worker.

## CSV format

Two columns, `date` and `sales`, one row per day:

```csv
date,sales
2025-01-01,42
2025-01-02,55
2025-01-03,48
```

## Privacy

The forecasting engine runs entirely in the browser, so no sales data is sent anywhere. The only thing that leaves the page is a question typed into the assistant, which goes to the Worker and on to Gemini.

## Contact

info.anekone@gmail.com

## License

© 2026 Anekone. All rights reserved.
