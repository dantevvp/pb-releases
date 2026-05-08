# pb-releases

Public release mirror for [`dantevvp/pb`](https://github.com/dantevvp/pb) (private).

This repository exists so the in-app Tauri auto-updater — which fetches `latest.json` anonymously from inside the WebView — can reach signed installers without authentication. Source code lives in the private repo; only release artifacts are mirrored here.

Each release contains:

- `PB_<version>_x64-setup.exe` — NSIS installer (recommended)
- `PB_<version>_x64-setup.exe.sig` — minisign signature
- `PB_<version>_x64_en-US.msi` — MSI installer (alternative)
- `PB_<version>_x64_en-US.msi.sig` — minisign signature
- `latest.json` — update manifest consumed by the in-app updater

Installers are signed; the public verification key is embedded in the app and validated at install/update time.
