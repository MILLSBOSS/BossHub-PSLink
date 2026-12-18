# BossHub PSLink

Built-in PS5 / PS4 Remote Play for **BossHub**. BossHub PSLink is a **modified version of
[chiaki-ng](https://github.com/streetpea/chiaki-ng)** (the open-source PlayStation Remote Play client),
licensed under the **GNU Affero General Public License v3** (see `COPYING` and `LICENSES/`).
All credit for the streaming core goes to the Chiaki and chiaki-ng authors.

## Changes from chiaki-ng
Based on chiaki-ng commit `ff62fe2c785e3871fed2ec3f2382083227d08d21`. Modified by Preston Mills (MILLSBOSS), December 2026:

1. App name shown as **BossHub PSLink** (settings are still stored where chiaki-ng keeps them).
2. While a stream is running, the window title ends with ` - Streaming`, so the BossHub Engine
   (a separate program) knows when to show the enhanced picture.
3. When started by BossHub (`BOSSHUB_PSLINK` environment variable set), the stream goes full screen
   so BossHub gets the full-resolution picture.
4. Windows build uses the MSYS2 UCRT64 environment (MSYS2 retired the Qt 6 packages for MINGW64);
   `scripts/build-libplacebo-windows.sh` installs to the active MSYS2 prefix.
5. Windows build workflow that publishes `BossHub-PSLink-win-x64.zip` releases.

BossHub itself is a separate program; it only starts PSLink and shows its window.

## Pairing your PS5
1. On the PS5: **Settings → System → Remote Play → Enable Remote Play** (on).
2. In PSLink, sign in with PSN (or enter your Account ID) and add your console.
3. On the PS5: **Settings → System → Remote Play → Pair Device**, then type the 8-digit code into PSLink.

The original chiaki-ng README is in `README-chiaki-ng.md`.
