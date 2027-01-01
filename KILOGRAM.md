# KiloGram project facts

Fixed facts about this fork. Do not re-decide them per change; update this file when they change.

- **Name:** KiloGram (exact capitalization). The GitHub repo is `nevzery/kilogram` (moved from `sambukuper/kilogram` to `n3vzery/kilogram` on 2026-12-11, then to `nevzery/kilogram` on 2027-01-02); lowercase identifiers (URLs, `com.kilogram.desktop`, file names) do not change.
- **Base:** Telegram Desktop 7.6.0 exactly, via AyuGram Desktop. Do not pull in newer upstream code during a rebase without the owner's explicit say.
- **Version scheme:** Telegram-style `<base>-kg<n>` (for example, 7.5.1-kg1). The fork version lives in `AppForkVersionStr` in `Telegram/SourceFiles/core/version.h`; the base version stays in `AppVersionStr`. Releases are tagged `v<fork version>`.
- **Logo:** a white kettlebell with a paper-plane cutout. Default colorway is deep navy. Variants: navy (default), blue, black, green, purple, inverted, coral. Built assets live in `Telegram/Resources/art/ayu/<variant>/` (app.png + app_icon.ico) and in `Telegram/Resources/art/icon*`; sources are kept outside the repo by the owner.
- **Links:** KiloGram's own sections (About box, Settings - KiloGram links, support text) point to the owner's GitHub only: the repo, `/issues` and `/releases`. No AyuGram Telegram links there.
- **Support wallets (owner's):** Solana `E61oCnHN6LX6C8sperR9qwTnfV4LNVAikeUDgduo5fTz`; Ethereum `0xE842619E0AfF13F6440d6a2813a36273265fd7C8`; Bitcoin `bc1qajqs67eut9zjm2s07rpxkp0xqynchmhuu4vprs`; TON (GRAM) `UQBj3WVzC-SpWNS1vVeEk8HTo9m_ZpgQ0aVdHB5CQLRtjYLr`; USDT (TRC20) `TBDtLigEyPxVyRsbPvbS3Wpq33ZQ3ErrcQ`. AyuGram's Boosty and wallets are removed.
- **Owner's call features that must survive rebases:** deafen in one-to-one calls with global hotkeys (`ayu/features/call_hotkey`), the upstream call volume slider in the call audio menu (KiloGram's own peer volume slider was removed in the 7.5.1 update because upstream ships the same feature), and the noise suppression toggle.
- **Release mechanics:** GitHub Actions builds run on pushes to `dev` and on `v*` tags; the Windows publish step needs `GH_REPO` set (the TBuild layout breaks git discovery). The Linux build needs the expat guard in `changelog2appstream.py`. macOS builds are broken upstream and are ignored.
