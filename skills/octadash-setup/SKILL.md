---
name: octadash-setup
description: Put Octadash (self-hosted monitoring for uptime, traffic, errors, product usage and logs) into a codebase. Reads the repository, finds each app and its stack, creates the product, its sources and its uptime monitors (through the Octadash tools when they are available, or the panel), installs the browser script, the error SDK, events, OpenTelemetry logs, AI call and usage cost reports per app, migrates from PostHog, Sentry or Plausible, and checks the first data arrived. Use when the user asks to add, install, set up or configure Octadash, or to move from PostHog, Sentry or Plausible to Octadash.
license: MIT
metadata:
  homepage: https://octadash.com
  docs: https://docs.octadash.com
---

# Octadash setup

Octadash is one self-hosted panel for every product of a team: uptime, traffic,
errors, product usage, money, costs and logs. Data arrives through **sources**:
each app, site or server of a product is one source with its own public key.
This skill puts Octadash in the current repository, app by app.

Work in this order. Do not skip the plan in step 2.

## 1. Read the repository

Find every deployable app. In a monorepo, look at `apps/*`, `packages/*`,
`services/*`, workspace files (`pnpm-workspace.yaml`, `turbo.json`, `nx.json`,
`package.json` workspaces, `*.sln`, `go.work`, `pyproject.toml`), Dockerfiles
and compose files. For each app, note:

- what it is (marketing site, docs, web app, API, worker, cron job, mobile app);
- where it runs: **browser** (code that ships to the page), **server**, or
  **app** (an iOS or Android app);
- its stack, from the files: see [references/platforms.md](references/platforms.md)
  for how to tell Next.js, Vite/React, plain HTML, WordPress, Express, Fastify,
  NestJS, Hono, workers, Python, .NET, Go, PHP, Ruby, Java, React Native or
  Expo, and native mobile apart;
- what it already sends: PostHog, Sentry, Plausible, Umami, Google Analytics,
  OpenTelemetry, a logger (pino, winston, Serilog, structlog);
- whether it calls AI models: `openai`, `@anthropic-ai/sdk`, `ai` (Vercel AI
  SDK), `@google/genai`, `@openrouter/ai-sdk-provider`, `langchain`,
  `@posthog/ai`, or in Python `openai`, `anthropic`, `litellm`; and whether it
  already reports each call (PostHog `$ai_generation`, OpenTelemetry `gen_ai`
  spans). Through OpenRouter or any other gateway counts the same;
- whether it pays per use for other APIs (maps, phone minutes, WhatsApp,
  e-mail, search or scraping APIs): look for a table or a log line that
  records each use with its cost (`usage_events`, `api_costs`...), and for the
  client libraries (`@googlemaps/*`, `twilio`, `resend`, `tavily`, `apify`);
- who its customers are: the account or company id the app bills, and the id
  the payment gateway knows them by (Stripe `cus_...`, Asaas `cus_...`, AbacatePay `cust_...`);
- what Uptime should watch: its public address (from the deploy config, the
  README or the env examples), a `/health` route if it has one, and each
  scheduled job (cron, queue worker on a timer, nightly backup).;
- how it deploys: Vercel, a GitHub Actions environment, Coolify, `sentry-cli
  deploys new` in the build, or another CI (GitLab, Netlify, Railway, Fly.io,
  a script).

A Next.js app is one source that covers the page and the server. A React
Native or Expo app is one `react-native` source: `@octadash/react-native`
covers its screens, events and JavaScript errors.

## 2. Propose the plan and wait

Show the user a short table before changing anything:

| App | Source name | Runs | Platform | Areas | Today |
| --- | ----------- | ---- | -------- | ----- | ----- |
| `apps/web` | App | browser + server | nextjs | traffic, errors, usage, logs | PostHog, Sentry |
| `apps/api` | API | server | node | errors, usage, logs, AI calls | Sentry, pino, openai |

Below it, the monitors: one row per address or job, with its kind (`site` for
a page, `health` for a `/health` route, `heartbeat` for a scheduled job) and,
for a heartbeat, when it runs. Source names are short and say what the app is:
"Site", "Docs", "App", "API", "Worker". Ask for the product name if the repository does not make it clear
(the name people know, not the repository name). Wait for the user to confirm
or change the plan.

## 3. Create the product and the sources

**With the Octadash tools** (`create_product`, `create_source`,
`source_setup`, `list_sources`, `check_url`, `create_monitor`, `save_funnel`,
`set_key_event`), when this session already has them: the connection lists
only the tools the user approved in Octadash, and the **Setup with AI** preset
gives write on products, sources, monitors, funnels and key events. If one of
`create_product`, `create_source`, `create_monitor`, `save_funnel` or
`set_key_event` is missing, the connection lacks write on that item: tell the
user which one, and that
[docs.octadash.com/use/install-with-ai](https://docs.octadash.com/use/install-with-ai)
explains the permissions. If no Octadash tool is available, follow **Without
the Octadash tools** below.

Never ask the user to paste a token or put one in an address.

**When the repository keeps its Octadash setup as code** (an `octadash.yml`,
`octadash.yaml` or `octadash.json` at its root, see
[docs.octadash.com/use/config-as-code](https://docs.octadash.com/use/config-as-code)),
products, monitors and alert rules go in that file, not through
`create_monitor` or `set_alert_rule`: add them there with the same fields
(`kind`, `url`, `daily_at`, `slo`...), then show `npx octadash plan` (or the
tool `plan_config` with the file's content) and apply only when the user says
so (`npx octadash apply`, or `apply_config`). Sources and keys are not in the
file: create them with the tools as below. A heartbeat's address comes from
`uptime_status` after the apply.

Then:

1. `create_product` with the product name. It returns the existing product when
   one has that name, so running the skill again is safe.
2. `create_source` for each row of the plan, with its name, platform and the
   areas of the plan (`traffic`, `usage`, `errors`, `logs`). It turns those
   areas on for the product; running it again with more areas adds them.
3. `source_setup` for each source: it returns the public key, the ingest
   address, the Sentry DSN and the exact install code for each area. Use that
   code as it comes; it is the same code the panel shows.
4. For each monitor of the plan, `check_url` first (it shows the status, time
   and certificate the worker will see), then `create_monitor` with the
   product, kind, address and the source it checks. Running it again returns
   the monitor already there. A heartbeat takes `daily_at` (`03:00`) or `cron`
   and returns a `heartbeatUrl`: add a call to it at the end of the job (for
   example `curl -fsS "$OCTADASH_HEARTBEAT_URL"`), with the address in an
   environment variable. For a job that runs for minutes or more, also call
   `$OCTADASH_HEARTBEAT_URL/start` when it begins (Uptime then shows its run
   time); in a shell script `curl -fsS "$OCTADASH_HEARTBEAT_URL/$?"` sends the
   exit code (0 is a ping, anything else a failure). An address that fails `check_url` is still created
   when the user says so (a site not deployed yet), and said in the summary.

**Without the Octadash tools:** ask the user to create the product and each source
in the panel (product > Product settings > Sources > Add source) and paste each
source's Set up code here. Never invent keys, DSNs or addresses.

## 4. Install, app by app

One pull request (or one commit, if the user prefers) per app, so each can be
reviewed and reverted alone. For each app:

- Put the key and the ingest address in environment variables
  (`OCTADASH_KEY`, `OCTADASH_HOST`, `SENTRY_DSN`), in `.env.example` and in the
  framework's public-variable convention for browser code
  (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`). Public keys are meant to ship in
  browser code; still keep them out of source files.
- **Browser**: the Octadash page script, once, in the root layout or
  `index.html`. It sends page views, uncaught errors, `track` events, each
  page's Core Web Vitals (Traffic › Speed) and `console.error` and
  `console.warn` (Logs, service `browser`, masked) by itself, so do not add a
  web-vitals library or a console forwarder. `data-console="off"` on the tag
  stops the console lines, for an app whose console is mostly noise. Add `identify(user.id)` where the app knows the signed-in user (on
  each page load) and `reset()` on logout. Use the tag exactly as
  `source_setup` gives it: its path differs per source, which already keeps
  most ad blockers away.
  A page that keeps a Sentry SDK (for example `@sentry/nextjs` on a Next.js
  app) with the source's DSN reports its own uncaught errors: the script sees
  that SDK sending to this Octadash and stops its own reports, so each error
  counts once. Do not remove either; `data-errors="off"` on the tag is only
  needed when the Sentry SDK loads after the first errors could happen, or
  when the page should report through the SDK alone.
- **Consent banner**: if the site already has one (a cookie banner or a
  consent manager such as Cookiebot, OneTrust, Klaro, CookieYes, or a
  `consent`/`cookie` component of its own), add `data-consent="required"` to
  the tag and call `window.octadash?.consent(choice)` where the banner reports
  the visitor's choice and on each load with the saved choice. With
  `data-visitor="persistent"`, use `data-consent="storage"` instead, so visits
  still count and only the stored id waits for consent. Without a banner, add
  nothing: the default script stores nothing in the browser. Guide:
  https://docs.octadash.com/send-data/traffic#consent
- **Own address against ad blockers (optional, only offer it)**: the script
  and its data can travel on the product's own domain, so blockers keep
  counting people who use one. Offer it in one line in the summary, with the
  guide https://docs.octadash.com/send-data/ad-blockers; do it only when the
  user says yes. Then either a rewrite in the app (Next.js `rewrites` of
  `/m/:path*` to the ingest) or a subdomain the user points at the ingest,
  `set_browser_address` with the address (it checks it loads), and
  `source_setup` again for the tag with it. A domain the app already proxies
  to PostHog (`e.example.com`, `/ingest`) is a good one to repoint at the
  ingest instead of removing.
- **App** (React Native or Expo): `@octadash/react-native`, once, in an
  `octadash.ts` the app imports first, with the client `source_setup` gives
  and `storage: AsyncStorage`. Send each screen from the navigator, `identify`
  at login and `reset` at logout; it sends uncaught JavaScript errors by itself.
  Keep `@sentry/react-native` only if the app needs native crash reports, with
  the source's DSN. Native Swift, Kotlin or Flutter apps: the Sentry SDK with
  the DSN and events through POST `/o/v1/events`.
- **App in the App Store** (an iOS app, any stack): the store funnel
  (impressions, product page views, downloads), downloads by country and
  source, and sessions and crashes by version come from App Store Connect, not
  from code. Call `app_store`: when no account is connected, the user connects
  one in the panel (`panel_page` with `app_store_keys`) with the Issuer ID, the
  Key ID and the `.p8` of a Team key with the Admin role; never ask for the key
  in the chat. Then `set_store_app_product` gives the app its product (by its
  name or Apple id from `app_store`). Apple makes the first reports one or two
  days later; say so in the summary. If the app is paid or sells in-app
  purchases, ask for the vendor number (App Store Connect, Payments and
  Financial Reports, top left; not a secret, one per legal entity that sells)
  and set it with `set_store_vendor_numbers`: its sales go to Money and Result,
  Apple Watch purchases included. In-app purchases that a RevenueCat account
  already brings stay with RevenueCat, so nothing counts twice.
- **App in Google Play** (an Android app, any stack): the store listing funnel
  (visitors, acquisitions), installs and uninstalls, crash and ANR rates by
  version code, ratings and reviews come from Play Console and Android vitals,
  not from code. Call `google_play`: when no account is connected, the user
  connects one in the panel (`panel_page` with `google_play_keys`) with the
  JSON key of a service account made only for Octadash (invited in Play
  Console with "View app information and download bulk reports", the Google
  Play Developer Reporting API on in its project) and the `gs://pubsite_prod_`
  URI of the reports bucket; never ask for the key in the chat. Then
  `set_play_app_product` gives the app its product (by its package name).
  Google writes each day 3 to 7 days late, and an app with no users from Play
  yet (internal testing) waits for its first files; say so in the summary.
- **Site found on Google** (a public site with a Site monitor): SEO checks
  the pages by itself once a day; Google's own clicks, impressions, position
  and top queries come from Search Console, not from code. Call
  `search_console`: when no account is connected, the user connects one in the
  panel (`panel_page` with `search_console_keys`) with the JSON key of a
  service account (the Google Play one works) added as a Restricted user of
  each site in Search Console, the Google Search Console API on in its
  project; never ask for the key in the chat. Then `set_search_site_product`
  gives the site its product (by its Search Console address). Google closes a
  day two or three days late; say so in the summary.
- **Errors on the server**: the Sentry SDK of that language with the source's
  DSN (Octadash speaks the Sentry protocol); for Node.js, `@octadash/node`,
  which also sends the events. Keep release and environment set: the Errors
  page lists issues per release and what came back in each one. With
  `@octadash/node`, pass the steps before a failure as `breadcrumbs` on
  `captureException` where the code already knows them (a checkout, a job);
  the browser script and the Sentry SDKs keep breadcrumbs by themselves.
- **Source maps**, for every app whose build minifies JavaScript (a browser
  bundle, Next.js, React Native): the build uploads them with the Sentry tools,
  pointed at Octadash. `list_source_maps` gives the variables (`SENTRY_URL` is
  the ingest, `SENTRY_ORG` is `octadash`, `SENTRY_PROJECT` the product's slug);
  the build step per tool is in
  [references/platforms.md](references/platforms.md#source-maps). The token
  (`SENTRY_AUTH_TOKEN`) is one the user creates in Set up Errors > Source maps
  (`panel_page` with `source_maps` gives the page): never ask for it in the
  chat, put it in the CI secrets and `.env.example` as a placeholder. Set the same `release` in
  the SDK and in the upload.
- **Events**: one `track` where each key action happens: `signed_up`,
  `logged_in`, `checkout_completed`, `subscription_canceled`. Names in
  `snake_case`. On the server, send them from where the action is confirmed.
- **Where the action came from (`client`)**: every event carries a `client`
  property: `web`, `ios`, `android`, `desktop`, `extension`, `mcp` or `api`
  (any other lower-case value works). The Octadash script, the React Native
  SDK and `@octadash/node` fill it; a `client` in the properties wins.
  **Count each action once**: when the API confirms an action that several
  apps can start (web, phone app, extension, MCP), send the action only from
  the API, with the `client` of the app that called it (read it from the
  session type, the token, or a header the apps send, such as
  `x-client: ios`; add that header when nothing tells them apart). The apps
  then send only page views or screens, `identify` and errors, never the same
  action again. A webhook that reports an action (a store's subscription
  webhook, say) sends the `client` of the app it belongs to. Say in the
  summary how each app is told apart.
- **Sign-up event**: Octadash counts these names as sign-ups on its own:
  `signed_up`, `signup`, `sign_up`, `signup.completed`, `user_signed_up`,
  `user_signup`, `account_created`. When the app already sends its sign-up
  under another name, keep the app's name (do not rename it) and call
  `set_signup_event` with that name for the product. Say which one you chose.
- **Activation**: when the code shows the moment a new person gets value
  (the first project created, the first message sent) and the app tracks it,
  propose it in the plan and call `set_activation` with that event and the
  days without any event that make someone inactive (twice the usual gap
  between visits; 14 when unsure). Never invent an event the app does not
  send.
- **Logs**, for every app with a server side (a Next.js server, an API, a
  worker): the OpenTelemetry exporter `source_setup` gives for the stack,
  pointed at the ingest's `/otlp`, with `service.name` set per app. Always,
  even when the host (Coolify, Vercel, Docker, Kubernetes) already keeps the
  container's output: that output is not searchable with the rest of the
  product, raises no alert and is lost on redeploy. A Next.js app registers
  the exporter in `instrumentation.ts`.
  "Service went quiet" watches each `service.name` on its own. When an app
  logs only when it starts or fails (a web app with no request logs), call
  `set_service_watch` with `watch: "off"` for that service, so its quiet is
  not taken for an outage. A worker or queue consumer that must send all the
  time can use `watch: "fixed"` with the minutes it may stay silent. Others
  stay `auto`, including an API that logs only the requests it gets: auto
  waits twice the longest gap it had at that time on the last 7 days, so a
  quiet stretch with no requests is not an outage. Its health check monitor
  is what says it is down. Say in the summary which services you set.
- **Job queues**, when a Node app uses BullMQ: `octadash.watchQueues([...queues])`
  from `@octadash/node` 0.4.0 or newer, in one process per app (the API or
  one worker, not every replica), with the app's existing `Queue` objects.
  It sends `queue.jobs` (per `queue` and `state`) and
  `queue.oldest_waiting_seconds` as metrics. Then `save_metric_alert` on
  `queue.oldest_waiting_seconds`, maximum above 300 in 10 minutes, one
  emergency per `queue`, so a queue that stopped moving is an emergency.
- **Providers the product depends on** (an AI API, the host, the payment
  gateway, read from its dependencies and environment variables):
  `create_monitor` with `kind: "status"` and `provider` (stripe, asaas,
  mercadopago, pagarme, revenuecat, openai, anthropic, openrouter, vercel,
  netlify, render, flyio, digitalocean, cloudflare, supabase, upstash, github,
  clerk, resend, twilio, expo, sentry), or `url` for another Statuspage or
  incident.io `summary.json` or Datadog `config.json`. When the page has many
  parts (regions, models, endpoints) and the code uses only some, run
  `check_url` on the address first and pass the ones it uses as `parts` (for
  example only Chat completions on OpenRouter, only the region the database is
  in), so an outage elsewhere stays quiet. Their outages are signals, not
  emergencies. When the user has other products in Octadash that use the
  same provider, add the monitor once with `used_by` (their slugs) instead of
  one monitor per product: an outage then opens one signal that names them
  all.
- **E-mail the product sends** (Resend, Postmark or Amazon SES in its
  dependencies or environment): call `email_connections`; without one for that
  provider, `connect_email` and send the user to the page it returns, where
  the webhook address and, for Resend, the place to paste the signing secret
  are (never ask for it in the chat). Octadash only reads delivery, bounces
  and complaints; it never sends. Ask the code to tag each kind of e-mail
  (`category` tag on Resend and SES, `Tag` on Postmark), welcome, password
  and invite first, so the E-mail page can tell when people sign up but
  cannot get in. After the first events, `set_email_sender` gives a sender
  with no product its product.
- **Servers and containers**: one OpenTelemetry Collector per server (the
  `server-stats` service from the docs, Containers and servers) sends CPU and
  memory per container and the server's CPU, memory, disks and network; give
  the user the Compose to add as a resource. Its disks get the Disk filling up
  rule. Never ask for the server's access.
- **Postgres**, when the product has its own: the same collector's Postgres
  part from the docs (Containers and servers, Databases), with the read-only
  `octadash_reader` user the docs create (`pg_monitor` and
  `pg_stat_statements`). The user runs that SQL and puts the password in the
  collector's environment; never ask for it in the chat. Uptime then shows
  size, connections and the slowest queries.
- **AI calls**, when the app calls a model: report each call to the source, so
  Costs shows calls, tokens and cost per product and model with no provider
  key (OpenRouter included). Either OpenTelemetry `gen_ai` spans exported to
  `/otlp` (Vercel AI SDK: `experimental_telemetry: { isEnabled: true }` on each
  call plus `registerOTel`), or PostHog `$ai_generation` events (the
  `@posthog/ai` wrappers, or `capture`/`captureAi` from posthog-node) with the
  ingest address as `host` and the source key as the API key. Send the cost
  when the app knows it (`$ai_total_cost_usd`, from OpenRouter's `usage.cost`
  for example); otherwise Octadash prices the tokens at list price. Send the
  generation id too: the `id` of the model's response (OpenRouter's `gen-...`)
  as `$ai_response_id` on PostHog events, or `gen_ai.response.id` on spans.
  With it, a call that also arrives from OpenRouter Broadcast counts once;
  without it, the same call counts twice. An app that already sends these to
  PostHog keeps its code, with the client pointed at Octadash. Connecting the provider's bill in Costs is optional, and the
  user does it in the panel: never ask for that key.
  When the code keeps its prompts by name or version (a prompts folder, a
  constant with a version, a prompt manager), send them as `$ai_prompt_name`
  and `$ai_prompt_version` (or the same attributes on the span), so Costs
  compares versions. Where the app already lets people rate an answer
  (thumbs, stars, an eval run), send `$ai_rating` with the generation id
  (`$ai_generation_id`) or the trace (`$ai_trace_id`) and the value; never send
  the person's written feedback.

- **Usage costs**, when the app pays per use for an API that is not a model:
  a `$cost` event for each use, where the app already knows the cost (the
  code that writes the usage table, or right after the call). Properties:
  `$cost_provider` ("Google Maps"), `$cost_item` (the SKU or API),
  `$cost_quantity`, `$cost_unit`, `$cost_amount` or `$cost_unit_price`,
  `$cost_currency` (default USD); anything else is kept as a tag. Node:
  `octadash.cost({ provider, item, quantity, amount, currency, customer })`
  from `@octadash/node` 0.2.0 or newer; other stacks: the snippet from
  `source_setup` or Costs > Add a cost > Costs the app reports. Never round
  the amount. Keep the app's own usage table if it reads it; Octadash takes
  over the reporting.
- **Prices and free tiers** of those usage costs: Octadash never guesses a
  price, so set them. When the app sends only the quantity (or the list price
  of each use), read the provider's current price list on its own pricing
  page (not from memory) and call `set_usage_price` for each provider and
  item: `unit_price`, `currency`, the free units (`free_quantity`) and/or
  free credit (`free_amount`) per period, `reset_day` of the provider's bill,
  and `products` (the slugs that share the same provider account, or none for
  every product), with `account` naming that account. Send `$cost` at list
  price or quantity only, never minus the free tier: Octadash applies it
  across every product of the account and shows the real cost beside the
  list cost. Tell the user the page and the date you read the prices from;
  when the price list is unclear or depends on volume tiers, set what is
  certain and say what is left. `list_usage_prices` shows what is set.
- **Customer**, when the app bills accounts: `$customer` on its product
  events, `$cost` events and AI calls (`octadash.customer` on `gen_ai` spans),
  and the tag `customer` on errors (`Sentry.setTag('customer', id)`), with the
  id the payment gateway knows the customer by, so Product usage > Customers
  shows each customer's events, errors, revenue, cost and margin and the ones
  gone quiet, and Errors marks the issues that hit paying customers. An app on PostHog groups keeps `$groups` as it is: Octadash reads
  the customer from it. `$customer_name` can carry a display name (never an
  e-mail or a document number: those are dropped). When several products
  share one gateway account, the same `$customer` on their events lets Money
  split the payments with the "By customer" rule. The same id also feeds two
  signals: "Paid and not seen" (a new customer who paid and the product never
  named after, so maybe never got in) and "Customers who cost more than they
  pay"; send it from the first request after payment (the webhook that gives
  access, the first screen), not only on later events.
- **Credits**, when the app sells credits or a usage balance (images,
  minutes, tokens bought in packs): on the event where credits move, the
  numbers `$credits_used` (spent by that action), `$credits_added` (bought or
  granted) and `$credits_left` (the balance after it), with `$customer` when
  the app bills accounts, else the person's distinct_id. Money > Credits then
  shows credits used and bought, what is left, who ran out or runs out within
  30 days, and the top users; the MCP tool `credits` reads it. Send what the
  app's own balance says, never a balance worked out by hand.
- **Alerts on events** the user named as critical (a failed payment, a tool
  call that failed, no order in hours): `save_event_alert` with the event, its
  filters and the limit, for that product. "Key event stopped" watches a key
  event on its own only at hours it came on at least 6 of the last 7 days; for
  a key action that happens a few times a week, set a `fewer_than` event alert
  with the window the user accepts (a day, say) instead of expecting that rule
  to catch it.
- **Expenses no code reports** (a server or domain paid by card, a tool, a
  purchase in installments, the tax paid): only the user knows them, so ask,
  and never guess an amount or an owner. `add_expense` with the amount as
  typed, how it is paid (`once`, `installments` with `first_payment_on` in the
  month the card pays the first one, or `recurring`), `covers_months` when a
  payment covers several months of use (an annual plan paid at once: 12, so
  `result`, by month of use by default, counts 1/12 a month) and who pays it: one
  product, chosen `products` (by `percent`, what is left goes to general;
  `equal`, `traffic` or `revenue`), `all`, `general` (the organization's) or
  `ignore`. A tax paid is category `tax`, usually `all` by `revenue`, with
  `bought_on` in the month it is about. `set_tax_rate` only with the percent
  the user gives (Paddle and app stores pay the tax: 0 for those products);
  Octadash never works a rate out. `list_expenses` shows what is registered
  and `result` the revenue, fees, tax, costs and result per product.
- **Deploys**, so each production deploy is a mark on the charts and "More
  errors after a deploy" can fire. Coolify (with its connection) and
  `sentry-cli deploys new` pointed at Octadash need nothing more. Vercel or
  GitHub (Actions environments, Netlify and Render report there): call
  `deploys`; without a connection, `connect_deploys` for that platform and
  send the user to the page it returns, where the webhook address and the
  secret are; after the first webhook, `set_deploy_target_product` gives the
  repository or project its product (Octadash never guesses it). Any other
  CI: a last step `POST /api/v1/record_deploy` with the product, the run id,
  the commit and `environment: "production"`, and an `OCTADASH_TOKEN` secret
  the user creates in the panel (an API token with write on Errors).
- **Status page**, only when the old tool had a public one (Better Stack,
  Instatus, Atlassian Statuspage, a `status.` subdomain): `save_status_page`
  for the product makes a draft with its monitors. Publishing it and pointing
  the domain are the user's choice; say so in the summary.

Details per stack: [references/platforms.md](references/platforms.md).

## 5. Coming from PostHog, Sentry or Plausible

Octadash replaces the old tool: the migration ends with it removed. Follow
[references/migrate.md](references/migrate.md). In short:

- **Sentry**: change only the DSN. Keep the SDK, its options and its calls;
  it now talks to Octadash, so nothing else goes. A build that uploads source
  maps to Sentry keeps its plugin or `sentry-cli` and points it at Octadash:
  `SENTRY_URL` to the ingest, an Octadash token, `SENTRY_ORG=octadash`.
- **PostHog**: move everything it does to Octadash, then remove it. Page views
  and `capture` become the Octadash script and `track` with the same names;
  `identify` and `reset` map one to one; server events, AI events
  (`$ai_generation`), errors and logs go to the source as in step 4. Funnels
  and key events live in PostHog, not in the code: bring them over with
  `save_funnel` and `set_key_event`; cohorts the user still uses become
  segments (`save_segment`) when they are "did an event N times in D days",
  "did not" or a profile property. When the app sends `$set` or
  `setPersonProperties`, ask whether to keep person profiles: they stay off
  unless the user says yes (`set_person_profiles`). Then delete the PostHog SDK, its
  initialisation, its proxy rewrites and its environment variables.
- **Plausible**: swap the script for the Octadash script and each
  `plausible('Event')` for `octadash.track('event')`. Before removing
  Plausible, offer to bring its history: its export (a zip of CSV files)
  goes to **Set up Traffic** > **Import history**, or to `import_traffic`
  (see [migrate](references/migrate.md#plausible)). Then remove Plausible.
- **Speed tools** (Vercel Speed Insights, the `web-vitals` package sending to
  an analytics endpoint): the script measures the same vitals; remove the
  package and its component or report function.

Before the old tool goes, call `watcher_status`. When Octadash runs on the
same server as the product (a self-hosted Octadash next to the apps), the old
tool was the only thing that would notice that server going down. If the
watcher is not set or is failing, say so first and give the page from
`panel_page` with `watcher`; remove the old tool only once it reports `ok`, or
when the user says to go ahead anyway.

When the old tool checked uptime from several regions (Better Stack,
UptimeRobot, Sentry's uptime), call `uptime_locations` too. With this server
as the only place, a network problem on its side toward one site reads as
down. Tell the user, and give the page from `panel_page` with `locations` to
add another place (a probe on another server, one command); it does not block
removing the old tool.

Running both for a few days is optional, only when the user asks for it, and
still ends with the old tool removed. What has no Octadash equivalent yet
(session replay, feature flags, experiments, heatmap images) goes with the
old SDK: list it in the pull request so the user knows. Autocapture
and rage clicks have one: if the product used them, offer click capture
(`set_click_capture`, off by default), which the Octadash script does on its
own; read them back with `clicks`. Surveys have one too: an NPS, CSAT, single
choice or feedback survey becomes `save_survey` (shown by the same script, with
its page and segment if it had them; answers keep PostHog's event names, so the
history still reads), and `surveys` reads them. In a React Native app the SDK
hands the app the survey due on a screen (`dueSurvey`) and the app draws it. A
feature flag the code reads becomes a constant or an environment variable
with the value it has today, so behaviour does not change.

## 6. Check the first data

After the user deploys or runs the app locally (page script counts `localhost`
only with `data-local`), call `list_sources` for the product: `lastData` shows
when each source last sent a page view, an event, an error or a log line. For
AI calls, `ai_usage` for the product shows the calls once the app makes one;
for usage costs, `costs` returns `usage` (list price, cost and free tiers);
for customers, `customers` lists each one the app named;
`list_funnels` shows the funnels brought over. After a migration, search the
repository for the old tool's name (`posthog`, `plausible`) and say what is
left, if anything. Say
which sources still sent nothing and why that might be (variable not set,
script blocked, wrong host, or a consent banner the visitor has not answered
when the tag has `data-consent`). A `429` from the ingest means the source hit
its rate or the organization its monthly quota: `ingest_usage` shows which.
Without the Octadash tools, ask the user to open the
area's Set up page, which waits for the first data.

## Rules

- **No personal data in events or properties.** Never send names, e-mails,
  phone numbers, documents, addresses or free text a person typed. Use the
  app's own user id as `distinct_id`; Octadash keeps only a hash of it.
  Octadash masks what slips into errors and logs, but do not count on it.
- Do not change the app's behaviour: Octadash calls never throw and never wait,
  and must not block a request, a render or a build.
- Remove another tool's code only in the migration of step 5, once each of
  its calls has its Octadash replacement, or when the user asks.
- One app per pull request, with a short description of what was added and
  which environment variables to set.
- Change or delete only what the user asked for. Before any `delete_*` tool,
  say what goes away and wait for a yes: deleting cannot be undone.
- Never ask the user to paste a secret key (Stripe, an AI provider, a channel
  token) in the chat. When a tool returns a panel page for it, send the user
  there and check afterwards that it connected.
