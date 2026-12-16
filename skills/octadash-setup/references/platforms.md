# Platforms

How to recognise each stack, which `platform` to give `create_source`, and what
to install. Always prefer the exact code `source_setup` returns; this file says
where it goes and what to watch for.

## Browser

| Signs in the repository | platform | Where the page script goes |
| --- | --- | --- |
| `next` in package.json, `app/layout.tsx` or `pages/_app.tsx` | `nextjs` | `app/layout.tsx` with `next/script` (`pages/_document.tsx` on the Pages Router) |
| `vite`, `react-scripts`, `@remix-run`, `astro`, `@sveltejs/kit`, `nuxt`, Vue or Angular with an `index.html` | `react` | `index.html` `<head>`, or the framework's root layout |
| Plain `.html` files, Hugo, Jekyll, Eleventy | `html` | every page's `<head>`, or the shared layout |
| `wp-content`, `functions.php` | `wordpress` | the theme's `functions.php` (`wp_head`) |
| Only a Google Tag Manager container | `gtm` | a Custom HTML tag on All Pages |

- Read the key and host from public variables: `NEXT_PUBLIC_OCTADASH_KEY`,
  `VITE_OCTADASH_KEY`, `PUBLIC_OCTADASH_KEY`. The ingest address is not secret.
- The script reports uncaught errors by itself. For React error boundaries or
  framework error hooks, the Sentry SDK with the source's DSN gives stack
  traces; Next.js uses `@sentry/nextjs` for page and server. Upload the source
  maps from the build (see [Source maps](#source-maps)).
- `window.octadash.identify(user.id)` on every page load once the user is
  known; `window.octadash.reset()` on logout. Guard with
  `window.octadash?.` so a blocked script never breaks the page.
- Events: `window.octadash.track('signed_up', { plan: 'pro' })` where the
  action is confirmed (after the API answered), not on the button click.
- Single-page apps: the script follows client-side navigation; do not send
  page views by hand.

## Server

| Signs | platform | Errors | Events | Logs |
| --- | --- | --- | --- | --- |
| `express`, `fastify`, `@nestjs/core`, `hono`, `koa`, a worker with `bullmq` | `node` | `@octadash/node` (or `@sentry/node` with the DSN, if the app already has it) | `@octadash/node` `track` (or POST `/o/v1/events`) | pino with its OpenTelemetry transport |
| `pyproject.toml`, `requirements.txt` with Django, FastAPI, Flask, Celery | `python` | `sentry-sdk` | POST `/o/v1/events` | OpenTelemetry logging handler |
| `*.csproj`, ASP.NET Core | `dotnet` | `Sentry.AspNetCore` | POST `/o/v1/events` | Serilog OpenTelemetry sink |
| `go.mod` | `go` | `sentry-go` | POST `/o/v1/events` | OpenTelemetry slog bridge |
| `composer.json` (Laravel, Symfony) | `php` | `sentry/sentry-laravel` or `sentry/sentry` | POST `/o/v1/events` | OTLP via the collector |
| `Gemfile` (Rails) | `ruby` | `sentry-ruby` / `sentry-rails` | POST `/o/v1/events` | OTLP via the collector |
| `pom.xml`, `build.gradle` | `java` | `sentry` for Java/Spring | POST `/o/v1/events` | OpenTelemetry Java agent |
| React Native or Expo (`react-native` or `expo` in `package.json`, `app.json`, `metro.config.js`) | `react-native` | `@octadash/react-native` (JavaScript errors); keep `@sentry/react-native` with the DSN only for native crashes | `@octadash/react-native` `track`, `screen` and `identify` | none |
| Flutter, Swift, Kotlin apps (`pubspec.yaml`, `*.xcodeproj`, `build.gradle` with an Android app) | `mobile` | the platform's Sentry SDK | POST `/o/v1/events` (`$screen` with `$screen_name` for screens, a random 32-hex install id as `$visitor_id`) | none |

- A React Native or Expo app is one `react-native` source: `@octadash/react-native`
  sends screens (Traffic), events (Product usage) and JavaScript errors with one
  key. Add `@octadash/react-native`,
  `@react-native-async-storage/async-storage` and `expo-application` with the
  project's own install command (`expo install` in an Expo app), create
  `octadash.ts` with the client `source_setup` gives, and send screens from the
  navigator: Expo Router `usePathname()` in `app/_layout.tsx`, React Navigation
  `onReady` and `onStateChange` with `ref.getCurrentRoute()?.name`. `identify`
  at login, `reset` at logout. Put the key in `EXPO_PUBLIC_OCTADASH_KEY` (it is
  public, made to ship in the app). Source maps go up with the React Native
  step below; the SDK reads the bundle's debug ids. Docs:
  https://docs.octadash.com/send-data/react-native
- A Next.js app is one `nextjs` source for both sides. A separate API or
  worker is its own source.
- Server events send `distinct_id` (the app's user id) in each event; there is
  no identify call on the server.
- Set `release` (commit or version) and `environment` in the error SDK so
  Errors can say which deploy an error started in.
- Logs: set `service.name` per app (`api`, `worker`). Keep the app's logger;
  add the OpenTelemetry exporter next to its current output.
- Short scripts and serverless functions: flush before the process ends
  (`await Sentry.flush(2000)`, `await octadash.shutdown()`).

## Source maps

Minified frames turn back into the source when the build uploads its maps with
the Sentry tools. All of them read the same variables, which
`list_source_maps` returns: `SENTRY_URL` (the ingest), `SENTRY_ORG=octadash`,
`SENTRY_PROJECT` (the product's slug) and `SENTRY_AUTH_TOKEN` (an Octadash
token the user creates in Set up Errors > Source maps; a CI secret, never in
the repository).

| Signs | Build step |
| --- | --- |
| `next` | `withSentryConfig(nextConfig, { sentryUrl, org, project, authToken, telemetry: false })` from `@sentry/nextjs` in `next.config` |
| `vite` | `sentryVitePlugin({ url, org, project, authToken, telemetry: false })` and `build.sourcemap: 'hidden'` |
| `webpack` | `sentryWebpackPlugin({ url, ... })` and `devtool: 'hidden-source-map'` |
| React Native, Expo (Hermes too) | `ios/sentry.properties` and `android/sentry.properties`: `defaults.url`, `defaults.org`, `defaults.project`, `auth.token` |
| Anything else that builds to `dist/` | `sentry-cli sourcemaps inject ./dist && sentry-cli sourcemaps upload ./dist` after the build |

- `hidden` maps keep them off the public site; Octadash does not need them
  served.
- Upload with the same `release` the SDK sends, or rely on `inject`'s debug
  ids, which need no release.
- Check: after a deploy, `list_source_maps` shows the upload, and the next
  error's frames show the source file.

## Uptime

Uptime needs no code. Suggest monitors to the user (the site's home page and an
API `/health` that answers without querying the database), and heartbeats for
cron jobs and backups: the job calls the monitor's address at the end
with a GET request (the job's own HTTP client is enough) and the same address
with `/fail` added when it fails. A long job also calls `/start` when it begins,
so Uptime shows how long it ran; a shell script can send its exit code as
`<address>/$?` (0 is a ping, anything else a failure). The
user adds them in the panel under Uptime.
