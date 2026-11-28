# Coming from another tool

Run Octadash next to the old tool first, then let the user remove the old one
when the numbers match. Say in the pull request which calls were mapped and
what has no equivalent.

## Sentry

Octadash speaks the Sentry protocol. Change only the DSN to the source's DSN
(`source_setup` returns it); keep the SDK, its options, integrations,
`beforeSend`, tags and user context. To run both, send to both with a second
client or a transport that duplicates events, or move one environment first
(staging). Session replay, cron monitors, profiling and performance traces
have no Octadash screen yet: leave their options as they are, they are kept
but not shown.

## PostHog

- Web SDK: `posthog.init('<source key>', { api_host: '<ingest>' })` keeps
  `capture`, `identify` and `reset` working. To run both, keep PostHog and add
  the Octadash page script instead.
- Map each `posthog.capture('event', props)` to
  `window.octadash.track('event', props)` with the same name;
  `posthog.identify(id)` to `window.octadash.identify(id)`; `posthog.reset()`
  to `window.octadash.reset()`.
- Server SDKs: the newest posthog-node, posthog-python and others send to an
  endpoint Octadash does not read. Use the Octadash events POST instead.
- No equivalent yet: feature flags, experiments, session replay, surveys,
  heatmaps, autocapture. List the ones the code uses; do not remove them.
- Drop person properties that are personal data (`email`, `name`, `$set`
  with contact details) from the Octadash calls.

## Plausible

- Replace the Plausible script with the Octadash page script (or keep both).
- `plausible('Signup', { props: { plan: 'pro' } })` becomes
  `window.octadash.track('signed_up', { plan: 'pro' })`. Event names in
  `snake_case`.
- Revenue goals: send the amount as a property; Money reads payments from
  Stripe, Asaas or Paddle directly, which is more accurate.
- History import from Plausible is not built yet: Octadash starts counting
  from the day the script goes live.

## Google Analytics, Umami, others

Add the Octadash page script next to them; map custom events to `track` the
same way. Nothing to import.
