# Stuttgart Endurance Club

Official website for Stuttgart Endurance Club and its Porsche-only endurance racing events.

This static site has no build step. Serve the repository root with `python -m http.server 8000` for local review. For Cloudflare Workers, connect this repository and select the `main` branch. Leave the build command blank and use `npx wrangler deploy` from the repository root. The `wrangler.jsonc` file configures static hosting.
