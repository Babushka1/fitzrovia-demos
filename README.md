# Fitzrovia Operational Intelligence: Concept Demos

Six working dashboard demos, three interactive model labs, and supporting docs, built as a capability demonstration for Fitzrovia Real Estate. **All data is synthetic.**

## Structure

```
├── index.html                  ← landing page (start here)
├── 404.html                    ← branded not-found page
├── demos/                      ← the six dashboards + architecture one-pager
│   ├── resident-sentiment-intelligence.html
│   ├── workorder-triage-predictive-maintenance.html
│   ├── operations-command-center.html
│   ├── service-recovery-workbench.html
│   ├── amenity-intelligence-roi.html
│   ├── sensor-mapping-floorplan.html
│   └── integration-architecture-onepager.html   ← print-formatted
├── models/
│   ├── renewal-probability.html  ← logistic regression: equation, learned weights, worked example
│   ├── hedonic-pricing.html      ← OLS amenity premium: equation, coefficients with error bars
│   └── llm-scoring.html          ← LLM scoring: 6 precomputed examples + prompt contract
├── api/
│   └── score.js                ← Vercel serverless proxy for live LLM scoring
├── docs/
│   ├── llm-scoring-methodology.html  ← the reader-facing version
│   └── llm-scoring-methodology.md    ← markdown source
└── README.md
```

Everything is dependency-free static HTML. The three dashboards with time-series charts load Chart.js from cdnjs; the model-lab charts are inline SVG and need no network at all. There is no real resident data anywhere in this repo.

Every page carries a shared subnav, so any single page can be sent as a deep link and the recipient can still reach the other ten.

### A note on the model labs

Labs 01 and 02 are written explanations with static figures (the equation, the fitted coefficients, a worked example), not in-browser trainers. That is deliberate: a live gradient-descent animation invites the question "is this fitting anything real?", and the answer on synthetic data would be no. The figures shown are consistent with the numbers used across the dashboards, which is the property that actually matters for a demo.

## Preview locally

```bash
cd fitzrovia-demos
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening index.html directly by double-click also works; the live-LLM panel will simply show OFFLINE.)
