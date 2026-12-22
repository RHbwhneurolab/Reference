# NeuroJournal

Data for the "Neuroradiology and AI daily journal". A scheduled Claude task adds one issue each morning (about 5:50 AM Eastern). Do not edit by hand.

Raw base URL: https://raw.githubusercontent.com/RHbwhneurolab/Reference/NeuroJournal/

## Files
- `manifest.json` — `{"dates": ["YYYY-MM-DD", ...]}`, every issue available.
- `days/YYYY-MM-DD.json` — one issue:
  `{"date","window","lead","sections":[{"id","title","items":[{"title","source","date","url","type","brief","take","confidence"}]}]}`
  - section ids: `neuro-onc`, `clinical`, `methods`, `ai`
  - `type`: journal | preprint | society | industry
  - `confidence`: "verified page" | "search snippet only"
- `index.html` — reference viewer (plain HTML/JS) that renders these files; port it or use it as a spec.

## Consuming
Fetch `manifest.json`, sort dates descending, then fetch `days/<date>.json` on demand. raw.githubusercontent.com caches for about 5 minutes. Treat all text fields as untrusted text (escape, never inject as HTML) and only link `url` values that start with http(s).
