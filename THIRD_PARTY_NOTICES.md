# Third-Party Notices

MacBridge
Copyright (c) 2026 LEENTTC (KSLengYu)

MacBridge is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](./LICENSE) for the full license text.
*(Note: Prior releases up to `v1.0.1` were released under the MIT License and remain available under their original license terms; subsequent commits and releases are licensed under GPL-3.0.)*

The Windows builds and release packages of MacBridge link against or bundle the following third-party components:

---

## 1. libwdi

- **Project**: https://github.com/pbatard/libwdi
- **Copyright**: Copyright (c) Pete Batard and contributors (with portions from libusb)
- **License**: GNU Lesser General Public License v3.0 or later (**LGPL-3.0-or-later**)
- **Usage**: Statically linked into `MacBridge.exe`. Pursuant to Section 3 of the LGPL-3.0, the combined work is distributed under the terms of the **GPL-3.0**.

---

## 2. Wintun

- **Project**: https://www.wintun.net/
- **Copyright**: Copyright (C) 2018-2021 WireGuard LLC. All Rights Reserved.
- **License**: Wintun source code is licensed under GPL-2.0; the official signed prebuilt `wintun.dll` included in Windows releases is redistributed unmodified under the terms of the Wintun Prebuilt Binary License (must retain copyright/license notices and remain unmodified).

---

> **Distribution Note**: Windows release archives and installers should include both `LICENSE` and `THIRD_PARTY_NOTICES.md` alongside the distributed binaries.
