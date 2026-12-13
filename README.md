<p align="center">
  <img src="Telegram/Resources/art/ayu/default/app.png" alt="KiloGram kettlebell logo" width="128">
</p>

# KiloGram

[![License](https://img.shields.io/github/license/n3vzery/kilogram?style=flat)](LICENSE) [![CI](https://img.shields.io/github/actions/workflow/status/n3vzery/kilogram/win.yml?style=flat&label=CI)](https://github.com/n3vzery/kilogram/actions/workflows/win.yml)

KiloGram is a Telegram Desktop fork built on [AyuGram Desktop](https://github.com/AyuGram/AyuGramDesktop). The current base is Telegram Desktop 7.5.3, with call controls, local chat tools, and a built-in WebSocket proxy added on top.

<!-- screenshot:hero | type=desktop | description=KiloGram main window with the chat list and an open conversation | priority=MUST | format=png -->

## Download

Release builds are published for Windows x64 and Linux x64. Versions use the Telegram base version plus a `-kg<n>` suffix, for example `7.5.3-kg2`. Tags add a leading `v`: `v7.5.3-kg2`.

| Platform | File | Download |
|----------|------|----------|
| Windows x64 | `KiloGram.exe` | [Latest release](https://github.com/n3vzery/kilogram/releases/latest) |
| Linux x64 | `KiloGram` | [Latest release](https://github.com/n3vzery/kilogram/releases/latest) |

On Windows, download `KiloGram.exe` and run it. On Linux, download `KiloGram`, mark it executable, and start it from its folder:

```bash
chmod +x ./KiloGram
./KiloGram
```

KiloGram opens to the Telegram sign-in screen. The fork updater checks the [n3vzery/kilogram releases](https://github.com/n3vzery/kilogram/releases) on GitHub, so new `-kg<n>` builds show up in the app.

## Features

KiloGram keeps the AyuGram feature set, including Ghost Mode, saved deleted and edited messages, message filters, a translator, and local Premium. KiloGram adds or keeps these parts in shape across upstream updates:

- Built-in tg-ws-proxy: a `tg-ws-proxy` checkbox in Proxy settings routes traffic through the bundled proxy on `127.0.0.1:1443`. On first run, KiloGram turns it on once when the system locale or time zone says Russia. Turning it off later sticks.
- Deafen for one-to-one calls: silence incoming audio and mute the microphone in one action.
- Global call hotkeys: bind keys for microphone mute and deafen, and use them while another window has focus. Optional voice cues play on toggle, with custom sound files supported.
- Noise suppression toggle for calls in KiloGram settings.
- Keyboard binds: the shortcut settings cover chat navigation, sending, search, folders, and window actions.
- Local nicknames and notes: rename a peer for your own view and keep a private note on the profile.
- Message tags and notes: attach comma-separated tags and a note to a message from its context menu.
- Remind About Message: set a local reminder on a message from the context menu.
- Local auto-replies: set reply text once, then enable it globally or per chat.
- Kettlebell app icons: navy by default, with blue, black, green, purple, inverted, and coral variants in Settings, KiloGram, Appearance.

The call volume slider in the call audio menu is upstream Telegram's own, kept as is. It is per peer and stored locally.

## Platform support

| Platform | Release build | Notes |
|----------|---------------|-------|
| Windows x64 | Yes | `KiloGram.exe` from the releases page |
| Linux x64 | Yes | `KiloGram` binary from the releases page |
| macOS | No | No release build is published |

## Proxy setup

Open Proxy settings and tick `tg-ws-proxy` to route traffic through the bundled proxy. Untick it to connect directly again. KiloGram restores the proxy settings that were active before the toggle was turned on, unless they were changed by hand while it was on.

The first-run check for Russia reads the system locale and time zone only. It runs once. After that, the checkbox is yours: off stays off, on stays on.

## Limitations

- Release builds cover Windows x64 and Linux x64 only. There is no macOS release build.
- Desktop secret chats are out of scope for this fork.

## Building from source

Clone with submodules, then follow the per-platform instructions in [docs](docs):

```bash
git clone --recursive https://github.com/n3vzery/kilogram.git
```

- Windows: [docs/building-win.md](docs/building-win.md)
- Linux: [docs/building-linux.md](docs/building-linux.md)
- API credentials: [docs/api_credentials.md](docs/api_credentials.md)

Release builds are produced by GitHub Actions from version tags. The build is the full Telegram Desktop build, so expect it to take a while and use a lot of disk.

## Contributing

Bug reports and suggestions go to [GitHub Issues](https://github.com/n3vzery/kilogram/issues). Pull requests are welcome; see [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) for the ground rules, and [AGENTS.md](AGENTS.md) for coding-agent instructions for this codebase.

## Support the project

If KiloGram is useful to you, you can support its development:

- Solana: `CyAcEFouumgnAqm4Z24frQVgwuRDapLK3FnMtVPRLYKN`
- Ethereum (also works for other EVM chains): `0x064532f115223298bd34551cea3b5563c101a115`
- Bitcoin (SegWit): `bc1ql8k70eavvyllcxafxq6jvsgf47zepzl7d3qegu`
- Bitcoin (Taproot): `bc1pdqzfvxfwwrsn63c96dqzcxsekmufe52hrwgskwxmm64uep7mphuqmafdel`

## License

KiloGram is licensed under the GNU Affero General Public License v3. See [LICENSE](LICENSE) for the full text. The kettlebell logo and icon set are part of this project.
