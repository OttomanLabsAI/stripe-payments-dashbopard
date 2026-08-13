# Stripe payments dashboard

A single-file, client-side dashboard for browsing payments from a Stripe account. Paste a **read-only restricted key** and the page loads charges directly from the Stripe API in your browser — the key stays in memory in the tab and is never sent anywhere except `api.stripe.com`. A sample-data mode works without any key.

Everything lives in `public/index.html` (Chart.js is bundled inline), so there is no build step and no dependencies.

## Features

- Revenue, payment count, average payment and net-after-fees stats
- Period filter: all loaded, year / month / week to date, last 12/6/3 months, last 30 days
- Monthly revenue and payment-count charts, revenue share by service
- Searchable, filterable transactions table with CSV export
- Payments are grouped into services by keyword rules — edit `CATEGORY_RULES` at the top of the script in `index.html` to match your own charge descriptions

## Hosting on Cloudflare

The repo is set up for **Cloudflare Workers with static assets**: `wrangler.jsonc` serves the `public/` directory, so the git-connected build's default deploy command `npx wrangler deploy` works as-is (no build command needed). The `name` in `wrangler.jsonc` must match the Worker's name in the Cloudflare dashboard — edit it there if you called the Worker something else.

The `public/_headers` file is applied automatically and sets a strict Content-Security-Policy so the page can only ever talk to `api.stripe.com`.

It also works on **Cloudflare Pages**: connect the repo, leave the build command empty, and set the build output directory to `public`.

## Creating the Stripe key

Stripe Dashboard → **Developers → API keys → Create restricted key**. Give it **Read** access to **Charges** only and leave everything else at *None*. The dashboard can then list payments but never move money.

## Running locally

Open `public/index.html` directly in a browser, or run the site exactly as Cloudflare serves it (headers included):

```sh
npx wrangler dev
```
