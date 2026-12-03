# Hex Flatpak

An unofficial Flatpak recipe for [Hex](https://github.com/anomalyco/hex), local voice dictation by Anomaly. It builds Hex 3.5.2 from source on the freedesktop 26.08 runtime.

Tested on Bazzite 45 (KDE Plasma 6.8, Wayland) with an AMD Radeon 780M.

## Build and install

You need Flatpak and the Flathub remote.

```sh
flatpak install --user flathub org.flatpak.Builder
flatpak run --user org.flatpak.Builder --user --install --force-clean \
  --install-deps-from=flathub build-dir ly.anoma.Hex.yml
```

Then open Hex from your app launcher, or run:

```sh
flatpak run ly.anoma.Hex
```

The first build takes about 10 minutes.

## Using the `hex` command

```sh
flatpak run --command=hex ly.anoma.Hex status
flatpak run --command=hex ly.anoma.Hex logs -n 80
flatpak run --command=hex ly.anoma.Hex dictation toggle
```

On desktops without the global shortcuts portal, bind `flatpak run --command=hex ly.anoma.Hex dictation toggle` to a key in your desktop's keyboard settings.

## What works

- Dictation with the speech models on the GPU (Vulkan); tested with Parakeet Unified English, Whisper large-v3-turbo and Qwen3-ASR 0.6B
- Global shortcuts through the desktop portal, including Hold, Tap and double-tap
- Paste into native Wayland apps, browsers and terminals (with Terminal paste)
- Paste last dictation (Ctrl+Alt+V), the recording pill, the tray icon
- Launch at login through the Background portal
- `hex dictation`, `hex restart` and `hex status` from outside the app

## Known limits

- The previous clipboard isn't restored after a paste on KDE Plasma, because KWin doesn't give Flatpak apps clipboard-control access.
- Meetings, Annotate, website rules and running host commands from Output steps aren't supported.
- Hex's built-in updater is off. Update by rebuilding with a newer Hex tag.
- Only x86_64 has been tested.

## Patches

Hex doesn't know about Flatpak yet, so this recipe carries six small patches. Each one only changes behaviour inside Flatpak, except the build patch, which only takes effect when `HEX_NO_OPENBLAS=1` is set.

1. Skip the portal registration call, which xdg-desktop-portal refuses for Flatpak apps.
2. Read the real `~/.config/autostart`, so Launch at login stays on.
3. Check whether Hex is running by its lock files instead of process IDs, which differ between `flatpak run` calls.
4. Let the build skip linking OpenBLAS, which the runtime doesn't have.
5. Use `ly.anoma.Hex` as the app ID, since Flatpak needs at least three parts.
6. Quit when the desktop session ends, as the systemd service does in native installs.

## Updating cargo-sources.json

When moving to a new Hex tag, regenerate `cargo-sources.json` from that tag's `Cargo.lock` with [flatpak-cargo-generator](https://github.com/flatpak/flatpak-builder-tools/tree/master/cargo):

```sh
python3 flatpak-cargo-generator.py path/to/hex/Cargo.lock -o cargo-sources.json
```

## License

Hex is MIT licensed by Anomaly. This recipe is also MIT.
