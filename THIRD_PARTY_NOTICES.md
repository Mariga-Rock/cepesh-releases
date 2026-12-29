# Third-party notices

Cepesh includes third-party software. This file is a human-readable index;
the full license texts are in `LICENSES/` and are shown in the app under
**Настройки → Открытые лицензии**.

The proprietary terms in the root `LICENSE` apply only to Cepesh's own code.
They do not limit the rights granted by the licenses below for the
corresponding components.

## Bundled native components

### Mosh 1.4.0

- Upstream: https://github.com/mobile-shell/mosh
- Source commit: `decd9b705eb81626f694335b8d5940538beb06da`
- Vendored source: `third_party/mosh/upstream/`
- Binary: `core/mosh/src/main/jniLibs/arm64-v8a/libmosh-client.so`
- License: **GNU GPL v3 or later, with the Mosh OpenSSL exception**
- License texts: `LICENSES/Mosh-COPYING.txt`, `LICENSES/GPL-3.0.txt`, `LICENSES/Mosh-OpenSSL-exception.txt`
- Build: `third_party/mosh/build-android.sh`
- Source offer: `SOURCE_OFFER.md`

Mosh is the only GPL-covered component in the Android app. If you distribute
an APK containing `libmosh-client.so`, you must also provide its complete
corresponding source and the GPLv3 text. See `docs/GPL_COMPLIANCE.md`.

### ncurses 6.5

- Upstream: https://invisible-island.net/ncurses/
- License: X11-style ncurses license
- License text: `LICENSES/ncurses.txt`

### OpenSSL 3.0.15

- Upstream: https://www.openssl.org/
- License: Apache License 2.0
- License text: `LICENSES/OpenSSL-Apache-2.0.txt`, `LICENSES/Apache-2.0.txt`

### Protocol Buffers (C++) 3.21.12

- Upstream: https://github.com/protocolbuffers/protobuf
- License: BSD 3-Clause
- License text: `LICENSES/protobuf-BSD-3-Clause.txt`

### zlib 1.3.1

- Upstream: https://zlib.net/
- License: zlib License
- License text: `LICENSES/Zlib.txt`

### libc++ (Android NDK r26b)

- Upstream: https://libcxx.llvm.org/
- License: Apache License 2.0 with LLVM exception
- License texts: `LICENSES/Apache-2.0.txt`, `LICENSES/LLVM-exception.txt`.
  The full Android NDK notices are in `LICENSES/Android-NDK-NOTICE.txt`
  in the source repository (not bundled into the app assets to keep the
  APK small).

### Eternal Terminal (libet.so)

- Upstream: https://github.com/MisterTea/EternalTerminal
- License: Apache License 2.0
- License text: `LICENSES/Apache-2.0.txt`

Eternal Terminal is currently present in the repository as a prebuilt
`libet.so`. If it is enabled and distributed, keep its Apache-2.0 notice and
source link in the release.

## Kotlin / Android dependencies

These are distributed under the Apache License 2.0 (see
`LICENSES/Apache-2.0.txt`):

- AndroidX Core, Lifecycle, Activity, Navigation
- Jetpack Compose (UI, Material 3, tooling), Room
- Kotlin standard library, kotlinx.coroutines
- Hilt / Dagger
- sshj 0.41.0 (https://github.com/hierynomus/sshj)

Other bundled libraries:

- Bouncy Castle 1.84 — MIT (`LICENSES/MIT.txt`)
- SQLCipher for Android 4.6.1 — BSD 3-Clause
  (`LICENSES/SQLCipher-BSD-3-Clause.txt`)
- OpenSSH config parsing and other small utilities are part of Cepesh's own
  code unless noted above.

## Notes

- Mosh is GPLv3. Do not add restrictions that forbid recipients from
  copying, modifying, or redistributing the Mosh portion.
- If a release omits `libmosh-client.so`, the GPL obligations for Mosh do not
  apply to that release; the other notices still do.
- This file is not legal advice. For commercial distribution, have the
  compliance package reviewed by a lawyer.
