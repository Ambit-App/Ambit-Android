# Third-Party Notices for Ambit Android

These notices apply to third-party open-source components bundled with Ambit for Android and do not change the proprietary license of Ambit.
Full license texts and online overview: https://ambitx.org/licenses

## Copyleft / Weak-Copyleft Components

- **AndroidXMayLite (`libv2ray.aar` / `libgojni.so`)**: GNU Lesser General Public License v3.0 (`LGPL-3.0`, incorporating `GPL-3.0`).
  - Source repository & relinking instructions (LGPL-3.0 §4(d)(1)): https://github.com/Ambit-App/AndroidXMayLite
- **XMay (modified Xray-core)**: Mozilla Public License 2.0 (`MPL-2.0`).
  - Source repository: https://github.com/Ambit-App/XMay
- **github.com/juju/ratelimit v1.0.2** (via XMay): `LGPL-3.0` with explicit static/dynamic linking exception (exempting Combined Works from §4(d) and §4(e) when other conditions are met).

## Android / Kotlin / JVM Dependencies

- **Jetpack Compose, AndroidX Core / Activity / Navigation / Room / DataStore / Security / WorkManager / Material3**: Apache License 2.0 (`Apache-2.0`), Copyright Google LLC.
  - Note: `androidx.lifecycle:lifecycle-runtime-android` is `2.11.0`.
  - Note: `androidx.datastore:datastore-preferences-external-protobuf:1.3.0` is licensed under `BSD-3-Clause` (Protocol Buffers, Copyright Google Inc.).
- **Kotlin Standard Library & Kotlinx Coroutines / Serialization**: Apache License 2.0 (`Apache-2.0`), Copyright JetBrains s.r.o.
- **OkHttp & Okio (`3.18.1`)**: Apache License 2.0 (`Apache-2.0`), Copyright Square, Inc.
- **ZXing Android Embedded (`4.3.0`) & ZXing Core (`3.4.1`)**: Apache License 2.0 (`Apache-2.0`).
- **JetBrains Annotations & JSpecify & Guava `listenablefuture`**: Apache License 2.0 (`Apache-2.0`).
- **AndroidLiquidGlass** (4 adapted UI shader/backdrop files): Apache License 2.0 (`Apache-2.0`), upstream copyright and modification notices preserved in source headers.

## Go Dependencies (via XMay / `libgojni.so`)

- `github.com/klauspost/compress v1.20.5` (`Apache-2.0` / `BSD-3-Clause` / `MIT`)
- `github.com/pion/dtls/v3 v3.1.5` (`MIT`)
- `github.com/gorilla/websocket v1.5.3` (`BSD-2-Clause`, Copyright The Gorilla WebSocket Authors)
- `github.com/huin/goupnp v1.2.0` (`BSD-2-Clause`)
- `h12.io/socks v1.0.3` (`BSD-2-Clause`)
- `github.com/google/uuid`, `github.com/google/gopacket`, `golang.org/x/*` (`BSD-3-Clause`)

## Data Assets

- **`geosite.dat`** (SHA-256: `6fadc9298116c5523b1e3cfa46c6c5fed5a218b9b6365be831e358f4823ea464`): from https://github.com/hydraponique/roscomvpn-geosite (`MIT License`, Copyright (c) 2018-2019 V2Ray).
- **`geoip.dat`** (SHA-256: `a49971f97cb73f9f1cc15c786313cd25aa24f50fc4f136785d1f20a1c8be22a2`): from https://github.com/hydraponique/roscomvpn-geoip (no standalone LICENSE file declared in upstream repository).
- **`world_dots.bin`**: generated from Natural Earth 110m vector data (Public Domain).
