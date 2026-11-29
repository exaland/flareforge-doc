# Build

The `flare` folder uses the Adobe SDK and ElementForge's license and channel-conversion code. Build it directly from the repository root:

```sh
cmake -S flare -B /tmp/flareforge-build \
  -DAE_SDK_ROOT=/path/to/AfterEffectsSDK -DCMAKE_BUILD_TYPE=Release \
  -DFLAREFORGE_LANG=EN        # EN or FR (default FR)
cmake --build /tmp/flareforge-build --config Release
```

`FlareForge.plugin` is produced in the build folder and ad-hoc signed. The helper script wraps this:

```sh
export AE_SDK_ROOT=$HOME/AfterEffectsSDK
FLAREFORGE_LANG=EN FLAREFORGE_ZIP=1 ./build_flare_mac.sh
```

With `FLAREFORGE_LANG=EN` the script builds in `flareforge-build-EN/` and writes `FlareForge-macOS-arm64-EN.zip`.

## Adding or changing UI text

All user-visible strings are written as `EF_T(french, english)` (see `src/Localization.hpp`); the macro picks one at compile time. To add another language, extend that macro and the `FLAREFORGE_LANG` option.
