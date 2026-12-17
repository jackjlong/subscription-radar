# Subscription Radar

See which subscriptions renew next, how much to expect this month and what annual plans cost per month. Scheduled charges are estimates. Check your statements for actual payments.

## Try it locally

With Node.js 24 and Python 3 installed, run these commands from the repository root.

```sh
node build.mjs
python3 -m http.server 8080 --bind 127.0.0.1 --directory dist
```

Open [the dashboard](http://127.0.0.1:8080). Add a sample subscription, then change its renewal date and check the upcoming charges. Review imported candidates before including them in your totals.

## Where the data lives

The list stays in this browser on this origin. There is no bank connection or account sync. Clearing site data can erase the list. If two tabs edit the same list, the [storage check](storage.mjs) rejects a stale save so you can reload before making changes.

## Verification

```sh
node --test tests/*.test.mjs
```

The [tests](tests/) cover imports, cost calculations, renewal dates and storage. The [build script](build.mjs) copies the static site into `dist/` without installing packages.
