# global-ai-source

High-performance static frontend scaffold for GLOBAL AI SOURCE.

Structure
- index.html — ES module entry and SEO-optimized layout
- src/tools-data.js — modular JS extension loader (ES Module)
- static/ — pSEO static assets (robots, sitemap)
- config/webhooks.example.json — webhook integration examples
- .github/workflows/deploy.yml — CI to build & deploy (GitHub Pages)

Deployment
1. Pages: set repository Pages to serve from the default branch `main` (or configure workflow secrets for gh-pages).
2. Configure secrets (GH_TOKEN) if using the deploy workflow.

License: Proprietary to GLOBAL AI SOURCE.
