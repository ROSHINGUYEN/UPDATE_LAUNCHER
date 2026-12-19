# LUNC LAUNCHER — Kho Cập Nhật Chính Thức (PC & Mobile)

Kho phát hành bản cập nhật tự động cho **Lunc Launcher** — máy chủ **Thế Giới Sinh Tồn Lunc** (y: Roshi Nguyen).

- **PC (Java Edition 26.3):** psychic-complainant.tun.ply.gg
- **Mobile (Bedrock / PE Crossplay):** psychic-composers.tun.ply.gg:18735
- **Discord:** https://discord.gg/aR9tyZVt8Q

## Tải bản mới nhất
- **Trang phát hành (Releases):** https://github.com/ROSHINGUYEN/UPDATE_LAUNCHER/releases/latest
- **Android (APK):** eleases/LuncLauncher.apk
- **Bản vá nhanh PC (JAR):** eleases/lunc-launcher.jar
"@

Set-Content -Path "C:\Users\Tinhd\.gemini\antigravity\brain\361b7e04-4dc8-4f86-8fc8-9a0fb99a844d\scratch\update-repo\.github\workflows\release.yml" -Encoding UTF8 -Value @"
name: Publish Lunc Launcher Update

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          name: Lunc Launcher ${{ github.ref_name }}
          body: "Bản cập nhật chính thức Lunc Launcher ${{ github.ref_name }} (PC & Mobile Crossplay 26.3)."
          files: |
            releases/lunc-launcher.jar
            releases/LuncLauncher.apk
            launcher-version.json
