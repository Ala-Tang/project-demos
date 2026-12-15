# Project demos

Live: https://jiayi-agent-demos.onrender.com

A small static site that walks through four LLM agent projects. Each project has two pages:

- **Use it**: a step-by-step replay of a real recorded run.
- **How it works**: the pipeline, the key code modules and the measured results.

| Project | Pages | Source |
|---|---|---|
| E-commerce customer-service agent harness | `ecom/` | https://github.com/Ala-Tang/ecom-agent-harness |
| Adaptive RAG | `rag/` | https://github.com/Ala-Tang/rag-docqa |
| TrustGate (NUS DSA4213 team project) | `trustgate/` | https://github.com/zzy0304Raymond/TrustGate |
| Music Agent Composer | live demo | https://github.com/Ala-Tang/music-agent-composer-v2 |

Plain HTML, CSS and inline JavaScript. No build step and no external requests.

## View locally

```
python -m http.server 8010
```

Then open http://localhost:8010 .

## Deploy

`render.yaml` describes one free Render static site that publishes the repository root.
