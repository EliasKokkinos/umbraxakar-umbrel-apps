# Umbraxakar — Umbrel app store

A community app store for one umbrelOS box: the two companion apps for the *Book of the
Fallen* campaign. It exists so they appear as proper tiles on the dashboard instead of
being URLs to remember.

It is **not useful to anyone else.** Both apps run images built on a private PC and loaded
onto that box with `docker load`; nothing is published to a registry, so installing these
elsewhere would fail to find the images. Only the manifests live here.

## Adding it

In umbrelOS: **App Store → ⋯ → Community App Stores → Add**, then paste this repository's
URL. Both apps appear under their own store heading.

## The apps

| App | Port | Opens on | State |
|---|---|---|---|
| Chaos Engine | 7400 | `/dm` | `${APP_DATA_DIR}/data` — autosave, turn snapshots, portraits |
| Chaos Maps | 7401 | `/control` | none; grid presets live in the browser |

Both also have a second screen meant for a TV — `/table` and `/present` respectively.
**Open both screens on the same address**, since the two windows talk over
`BroadcastChannel`, which is scoped to the origin.

Neither app sits behind Umbrel's login (`PROXY_AUTH_ADD: "false"`), matching how they ran
before they became Umbrel apps. They rely on the LAN and tailnet being trusted.

## Updating an app

The image is built and loaded by the deploy script in the main repo. Bump `version` in the
app's `umbrel-app.yml` and push here only when the manifest itself changes — the port, the
path, the description. A new build of the same app does not need a change here.

## Structure

```
umbrel-app-store.yml              id: umbraxakar, name: Umbraxakar
umbraxakar-chaos-engine/
  umbrel-app.yml  docker-compose.yml  icon.svg
umbraxakar-chaos-maps/
  umbrel-app.yml  docker-compose.yml  icon.svg
```

Every app id must begin with the store id (`umbraxakar-`); umbreld filters out any that
do not. Icons and gallery entries must be absolute URLs, because the default icon path
points at Umbrel's own gallery.
