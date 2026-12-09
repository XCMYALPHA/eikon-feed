# Trending looks feed

This folder is what you host so new "Recreate this look" cards reach the app without an App Store update.
The app downloads `trending.json` once per launch, keeps the last copy for offline use, and falls back to
the three starter looks built into the app if it has never downloaded one.

## Adding a look

1. Shoot your photo and edit it in EIKON GO until the look is right.
2. In the camera, open settings (the sliders icon), turn on **Performance diagnostics**, then tap
   **Copy look for trending feed**. This copies the current look's settings as a ready-made entry.
3. Paste it into the `looks` list in `trending.json`. Fill in `id` (short, unique, no spaces), `name`,
   `summary`, `credit` (optional) and `tags` (optional, up to 4).
4. Export your photo, put it in `looks/`, and set `image` to its web address.
   Portrait photos work best; cards are 200×260 and crop to fill. Keep files under ~500 KB.
5. Upload the changed files. Phones pick it up the next time the app opens.

The newest looks go first in the list, and that's the order they show in Discover.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Unique. Changing it makes the app treat it as a new look. |
| `name` | yes | Up to 40 characters. |
| `summary` | yes | One or two sentences, up to 200 characters. |
| `credit` | no | Shown under the name, e.g. `"Shot by @you"`. |
| `image` | yes | Must start with `https://`. |
| `tags` | no | Up to 4 short labels. |
| `settings.look` | yes | One of the app's built-in looks, spelled exactly (e.g. `Phantom`, `Disposable`, `Pastel 400`). Entries naming a look the app doesn't have are skipped. |
| `settings.*` | yes | Slider values from the copy button. Out-of-range values are clamped. |

A look that fails these checks is skipped; the rest still show. If the whole file can't be read, the
app keeps whatever it showed before.

## Hosting on GitHub Pages (free)

1. Create a public GitHub repository, e.g. `eikon-feed`, and upload this folder's contents to it.
2. In the repository, open **Settings → Pages**, set the source to the `main` branch, root folder, and save.
3. After a minute the feed is at `https://<your-username>.github.io/eikon-feed/trending.json`.
   Open that address in a browser to check it loads.
4. Replace `YOUR-SITE` in `trending.json` with `<your-username>.github.io/eikon-feed`.
5. In `EikonGo/Trending.swift`, set `remoteURL` to the feed address and ship that app update once.
   After that, every new look is just an edit to this repository.

Any host that serves files over https works the same way.

## Photos

Use your own shots, or photos you have the photographer's permission to show, and credit them.
The starter images here are the app's sample photos with each look applied; replace them with yours.
