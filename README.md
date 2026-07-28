# Fitzrovia Operational Intelligence — Concept Demos

Six working dashboard demos, three interactive model labs, and supporting docs, built as a capability demonstration for Fitzrovia Real Estate. **All data is synthetic.**

## Structure

```
├── index.html                  ← landing page (start here)
├── demos/                      ← the six dashboards + architecture one-pager
├── models/
│   ├── renewal-probability.html  ← logistic regression, trained live in-browser
│   ├── hedonic-pricing.html      ← OLS amenity-premium model, fitted in-browser
│   └── llm-scoring.html          ← LLM scoring: precomputed examples + live mode
├── api/
│   └── score.js                ← Vercel serverless proxy for live LLM scoring
├── docs/
│   └── llm-scoring-methodology.md
└── README.md
```

Everything is dependency-free static HTML (Chart.js loads from CDN). The model labs contain their own synthetic-data generators, visible in page source by design — there is no real resident data anywhere in this repo.

## Preview locally

```bash
cd fitzrovia-demos
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening index.html directly by double-click also works; the live-LLM panel will simply show OFFLINE.)
