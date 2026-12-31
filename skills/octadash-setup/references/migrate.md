# Coming from another tool

Octadash replaces the old tool, and the migration ends with it removed. Running
both for a few days is optional, only when the user asks, and still ends with
the removal. Say in the pull request which calls were mapped, what was
removed and what had no equivalent.

## Sentry

Octadash speaks the Sentry protocol. Change only the DSN to the source's DSN
(`source_setup` returns it); keep the SDK, its options, integrations,
`beforeSend`, tags and user context. The old DSN goes away; running both (a
second client, or one environment first) is optional and only when the user
asks. Sentry cron monitors become Uptime heartbeats (`create_monitor` with
kind `heartbeat`). Source map uploads stay as they are (`sentry-cli`,
`@sentry/nextjs`, `@sentry/vite-plugin`, `@sentry/webpack-plugin`,
`@sentry/react-native`'s `sentry.properties`): set `SENTRY_URL` to the ingest,
`SENTRY_ORG` to `octadash`, `SENTRY_PROJECT` to the product's slug and
`SENTRY_AUTH_TOKEN` to an Octadash token the user makes in Set up Errors >
Source maps. Remove any hard-coded `sentry.io` URL. A page with both the Sentry SDK and
the Octadash script reports each uncaught error once: the script steps aside
while the SDK sends to the same Octadash. Session replay, profiling and performance traces have no
Octadash screen yet: leave their options as they are, they are kept but not
shown.

## PostHog

Map every use, then remove PostHog:

- **Web**: replace `posthog.init` with the Octadash page script. Each
  `posthog.capture('event', props)` becomes `window.octadash.track('event',
  props)` with the same name; `posthog.identify(id)` becomes
  `window.octadash.identify(id)`; `posthog.reset()` becomes
  `window.octadash.reset()`. Page views need no call.
- **React Native / Expo** (`posthog-react-native`): replace the provider and
  `usePostHog()` with `@octadash/react-native`. `posthog.capture` becomes
  `octadash.track(event, { properties })`, `posthog.screen(name)` becomes
  `octadash.screen(name)`, `identify` and `reset` keep their names. Screen
  capture by the provider becomes the navigator hook in
  [platforms.md](platforms.md#server). Remove the package and its provider.
- **Server events**: the Octadash events POST (`/o/v1/events`) or
  `@octadash/node`, with the same names and `distinct_id`.
- **AI events** (`$ai_generation`, `$ai_embedding`, from `@posthog/ai` or
  `captureAi`): Octadash reads them. Prefer OpenTelemetry `gen_ai` spans (the
  Vercel AI SDK's telemetry) and drop the wrapper; if the code depends on the
  wrapper, point its posthog-node client at the ingest address with the source
  key, so no PostHog account is involved.
- **Errors** sent to PostHog error tracking: the Sentry SDK with the source's
  DSN, as in step 4.
- **Logs** sent to PostHog: the OpenTelemetry exporter of step 4.
- **Funnels and key events** live in PostHog's project, not in the code. Read
  them with the PostHog MCP server or API when it is connected (insights of
  type funnel: name, steps in order, conversion window); otherwise ask the
  user, or propose the obvious ones from the events (`signed_up` > first key
  action > `checkout_completed`). Create each with `save_funnel` (2 to 8 steps,
  1 to 90 days) and mark the key actions with `set_key_event`.
- **Sign-up**: keep the name the app gave it in PostHog. If that name is not
  one Octadash knows (`signed_up`, `signup`, `sign_up`, `signup.completed`,
  `user_signed_up`, `user_signup`, `account_created`), call
  `set_signup_event` with it.
- **Remove**: the PostHog packages, `init` and provider components, the
  `/ingest` or `/relay` rewrites that proxy to PostHog (or offer to repoint
  them, or a subdomain like `e.example.com`, at the Octadash ingest as the
  product's own address: see step 4), the
  `POSTHOG_*`/`NEXT_PUBLIC_POSTHOG_*` variables in `.env.example` and the
  deploy config, and the privacy-policy line about PostHog if the repository
  has one (tell the user to update the published policy).
- **No equivalent yet**, removed with the SDK and listed in the pull request:
  session replay, feature flags, experiments, heatmap images.
  A flag the code reads becomes a constant or an environment variable with
  today's value; ask the user for the value when the code does not show it.
- **Autocapture, rage and dead clicks**: offer click capture
  (`set_click_capture`, or Set up Product usage > Clicks). The Octadash script
  captures clicks on its own once it is on; nothing to add to the code.
  Elements marked `ph-no-capture` stay out, as in PostHog.
- **Surveys**: an NPS (0 to 10), CSAT (1 to 5), single choice (2 to 6
  options, `kind: choice` with `options`) or open-text feedback survey becomes
  `save_survey` with the same question, `active: true` once the user agrees.
  A URL condition becomes `page` (a path, `*` for any part); a cohort
  condition becomes `segment` (create the segment with `save_segment` first).
  The Octadash script shows it; a button the app built to open a feedback
  survey calls `window.octadash.feedback()`. In a React Native app, replace
  PostHog's survey hooks with `octadash.dueSurvey()`, `surveyShown`,
  `surveySent` and `surveyDismissed` around the app's own survey view. Other
  types (several questions, multiple answers, a link) have no equivalent yet:
  list them in the pull request.
- Drop person properties that are personal data (`email`, `name`, `$set`
  with contact details) from the Octadash calls.

## Plausible

- Replace the Plausible script with the Octadash page script and remove
  Plausible's.
- `plausible('Signup', { props: { plan: 'pro' } })` becomes
  `window.octadash.track('signed_up', { plan: 'pro' })`. Event names in
  `snake_case`.
- Revenue goals: send the amount as a property; Money reads payments from
  Stripe, Asaas, AbacatePay or Paddle directly, which is more accurate.
- Bring the history before removing Plausible: in Plausible, site settings >
  **Imports & Exports** > **Export data** emails a zip. The user uploads it in
  Octadash at **Set up Traffic** > **Import history** (`traffic_imports`
  gives the page), or, when the CSV files are at hand and small, send each
  file's name and text with `import_traffic`. Days from the product's first
  Octadash page view on are left out, so importing after both ran in
  parallel counts nothing twice. The history shows in Traffic while no
  filter but product is on.

## Google Analytics, Umami, others

Replace their script with the Octadash page script and map custom events to
`track` the same way, then remove them. Importing their history is not built
yet: Octadash starts counting from the day the script goes live.
