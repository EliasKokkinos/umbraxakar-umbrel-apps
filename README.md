# Umbraxakar — Umbrel app store

A community app store for one umbrelOS box: the three companion apps for the *Book of the
Fallen* campaign, Olympus, a personal lists-and-todo app, and FrontRow, for films, series and YouTube. It exists so they appear as proper tiles on the dashboard instead of
being URLs to remember.

It is **not useful to anyone else.** The apps pull their images from a registry that runs
on that one box and listens on loopback only, so installing these anywhere else would fail
to find the images. Only the manifests live here.

## Why there is a registry at all

umbreld pulls every `image:` in an app's compose on install and on update. It does this
through the Docker API, so it does not check whether the image is already present and it
does not honour `pull_policy`. An image put on the box with `docker load` is therefore
invisible to the installer, and the install fails with `pull access denied`.

So the box runs its own `registry:2` on `127.0.0.1:5000` (compose in the main repo, under
`deploy/registry/`). The dev PC builds an image, opens an SSH tunnel, and pushes to it.
Nothing is exposed to the LAN or the tailnet, and only changed layers go over the wire.

## Adding it

In umbrelOS: **App Store → ⋯ → Community App Stores → Add**, then paste this repository's
URL. The apps appear under their own store heading.

## The apps

| App | Port | Opens on | State |
|---|---|---|---|
| Chaos Engine | 7400 | `/dm` | `${APP_DATA_DIR}/data` — autosave, turn snapshots, portraits |
| Chaos Maps | 7401 | `/control` | none; grid presets live in the browser |
| The Codex | 7402 | `/` | none; the roster is built into the image |
| Olympus | 7403 | `/` | `${APP_DATA_DIR}/data` — `olympus.db` (SQLite): lists, statuses, notes, todos |
| FrontRow | 7404 | `/` | `${APP_DATA_DIR}/data` — `frontrow/frontrow.db` (SQLite): add-on links, library, progress; `stream-server/`: the converter's settings and cache |

The first two also have a second screen meant for a TV — `/table` and `/present` respectively.
**Open both screens on the same address**, since the two windows talk over
`BroadcastChannel`, which is scoped to the origin.

No campaign app sits behind Umbrel's login (`PROXY_AUTH_ADD: "false"`), matching how they ran
before they became Umbrel apps. They rely on the LAN and tailnet being trusted. The Codex
is the one the players are meant to open, so its image holds the player edition only:
DM-only passages and people the party has not met are left out when it is built.

**Olympus and FrontRow are the exceptions:** they keep Umbrel's login in front, since they hold
personal lists and private add-on links. That login does not work through the Cloudflare Tunnel,
so their public routes go straight to their servers, which check the Cloudflare Access login
themselves. Their code lives in separate, local-only projects;
only their manifests are here.

FrontRow has a second container, Stremio's public streaming server, pinned by digest. umbreld
pulls that one from Docker Hub.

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
umbraxakar-codex/
  umbrel-app.yml  docker-compose.yml  icon.svg
umbraxakar-olympus/
  umbrel-app.yml  docker-compose.yml  icon.svg  data/.gitkeep
umbraxakar-frontrow/
  umbrel-app.yml  docker-compose.yml  icon.svg  data/frontrow/.gitkeep  data/stream-server/.gitkeep
```

Every app id must begin with the store id (`umbraxakar-`); umbreld filters out any that
do not. Icons and gallery entries must be absolute URLs, because the default icon path
points at Umbrel's own gallery.
