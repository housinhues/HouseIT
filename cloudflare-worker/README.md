# HouseIT — Cloudflare Worker

- `POST /generate` — takes `{ cv, instructions }`; Cloudflare Workers AI rewrites the
  summary and duties only. Facts (jobs, dates, qualifications) are never changed.
- `POST /render-pdf` — takes `{ cv }` and returns the Classic A4 template.

Pushes to `main` redeploy the Worker. The `AI` binding is set in `wrangler.toml`.
