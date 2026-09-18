# Foreseeer

Demand forecasting for local retail, right in your browser. Drop in a CSV of your sales history and get a multi-method forecast (trend, seasonality, and a confidence range) in about two seconds. Nothing gets uploaded anywhere. All the math happens on your machine.

**Live site:** https://foreseeer.com

---

## What it does

- Three forecasting methods: **Holt's Trend** (the default), **Exponential Smoothing**, and **Moving Average**
- Figures out if your sales are climbing, flat, or sliding, and catches weekly patterns like weekend rushes
- Puts a 90% confidence range on every day it predicts, so you're not planning off a single guess
- Shows the quick stats first: average daily sales, volatility, week-over-week growth, and your best day
- Runs 100% in the browser. Your sales data never leaves your device.

## Ask Shorya (the easter egg)

Hidden on the About page is a little chatbot that answers questions about me and this project. It's a small RAG setup: it reads from a short profile and talks to Google's Gemini API. The important bit is that the API key never touches the browser. A tiny Cloudflare Worker sits in the middle and holds it, so nobody can grab the key by viewing the page source.


It also plays nice when Google's servers get busy: it leads with a lighter model, waits and retries if it gets a "high demand" response, and falls back to a second model before it ever gives up. Blips fix themselves instead of yelling at your visitors.

## Tech

Plain HTML, CSS, and vanilla JavaScript. No framework, no build step, no npm. Just files you can open. Fonts are Syne, DM Sans, and DM Mono from Google Fonts. The chatbot backend is one Cloudflare Worker calling the Gemini API.

## How it came together

There's no build step, and honestly that's half the point. It started as a single static HTML page with the forecasting logic written straight in vanilla JavaScript, no libraries doing the heavy lifting. The dark theme and the floating-shapes hero are all hand-written CSS, so what you see on screen is exactly what's in the file. The only piece that needed a backend was the chatbot, since an API key can't safely sit in browser code, so that got bolted on later as a small Cloudflare Worker. Shipping a change is about as low-tech as it gets: save the HTML, re-upload it to the host, and for chatbot tweaks, paste the Worker code into Cloudflare and hit Deploy. No bundler, no pipeline, nothing to compile or wait on.

## Files

| File | What it is |
|------|------------|
| `index.html` | Landing page plus the whole forecasting engine (all the JS lives here) |
| `about.html` | About page plus the "Ask Shorya" chatbot |
| `worker.js` | The Cloudflare Worker. The chatbot's backend, and where the API key hides. |
| `Images/` | favicon, profile photo, and a sample CSV |

## Running it locally

It's static, so there's nothing to build. Open `index.html` straight up, or serve the folder:

```bash
python3 -m http.server 8000
```

Then head to http://localhost:8000. The forecasting works fully offline. The chatbot needs the Worker deployed (see below).

## Deploying the chatbot backend

1. Grab a Gemini API key from [Google AI Studio](https://aistudio.google.com).
2. Make a Worker at [dash.cloudflare.com](https://dash.cloudflare.com), under **Workers & Pages** then **Create**.
3. Paste in `worker.js` and hit **Deploy**.
4. Add an encrypted variable called `GEMINI_API_KEY` with your key (**Settings**, then **Variables and Secrets**), and **Deploy** once more.
5. Copy the Worker's URL and drop it into `WORKER_URL` near the top of the script in `about.html`.
6. In `worker.js`, change `ALLOWED_ORIGIN` from `"*"` to your site's URL and redeploy, so only your site can use it.

## Editing what the chatbot knows

The bot only knows the facts in the `PROFILE` array at the top of `worker.js`, one fact per line, in quotes. Add a line, tweak a line, then redeploy the Worker. That's the entire loop.

## CSV format

Two columns, `date` and `sales`, one row per day:

```csv
date,sales
2025-01-01,42
2025-01-02,55
2025-01-03,48
```

## Privacy

The forecasting engine runs entirely in the browser, so no sales data is sent anywhere, ever. The only thing that leaves the page is a question you type into the chatbot, which goes to the Worker and on to Gemini. Nothing else.

## License

MIT. Use it however you want, just keep the notice. (Swap this out if you'd rather use something else.)
