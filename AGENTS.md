# Working on meteo

A weather app on the [dfui](https://github.com/LuisAyuso/dfui) and dfui-map
crates from crates.io. `README.md` covers the data sources and how to run it.

## Before writing UI code

dfui likely has it. Look up what you need in dfui's
[API index](https://github.com/LuisAyuso/dfui/blob/main/docs/api.md) (every
public function, method and type, one line each; `../dfui/docs/api.md` in a
local checkout) before writing a helper, a layout workaround or a widget,
then read the item's docs on docs.rs or in the crate's source. If dfui lacks
it, or its docs hid it, note that in dfui's `TODO.md` (under "Findings from
a fifth app") rather than only working around it here.

## Layout

- `src/lib.rs` — the UI: map, tabs, tables, Android entry point
- `src/forecast.rs` — fetching and parsing AEMET and GeoSphere into `STORE`
- `src/cities.rs` — the cities per region, with AEMET's INE codes
- `src/main.rs` — desktop entry point
- `assets/` — region borders (GISCO), Lucide icons as `.path` files
- `res/` — Android launcher icon, from `assets/icon.svg`

## Checks

```sh
cargo test
cargo clippy --all-targets
```

## Phone

```sh
export CARGO_APK_RELEASE_KEYSTORE=$HOME/.android/debug.keystore
export CARGO_APK_RELEASE_KEYSTORE_PASSWORD=android
cargo apk build --lib --release
adb install -r target/release/apk/meteo.apk
```

## Conventions

- The AEMET key is in `aemet.key`, git-ignored and built in by `build.rs`.
  Never commit it or print it.
- Every request to AEMET counts toward a per-minute limit; prefer the
  `todos` batches over per-city requests.
- Keep comments to a minimum: only a non-obvious why. Docstrings are one
  short paragraph. A `ponytail:` comment marks a deliberate shortcut and
  its ceiling.
- Commit directly to `main`. Title up to 50 characters saying what
  changed; a short body saying why.
