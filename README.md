# ChunkSeal & ChunkSeal Forensics — Official Releases

Official public releases hub, SHA-256 verification manifests, and issue tracker for **ChunkSeal** and **ChunkSeal Forensics**, built by **LIUHUI STUDIO / MrGratitudeMC**.

> **Scope notice**: This repository hosts official public companion releases (`ChunkSeal Forensics` CLI / desktop packages), SHA-256 verification manifests, and the public bug/feature issue tracker. Core server plugin source code is maintained privately.

## Official Links

- **Website & Pure Docs**: https://mrgratitudemc.com/guide/ (Product overview: https://mrgratitudemc.com/chunkseal/)
- **ChunkSeal Free (SpigotMC)**: https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/
- **ChunkSeal Free (MineBBS)**: https://www.minebbs.com/resources/chunkseal-paper-folia-x.19533/
- **Commercial Store (Creem — Pro & Studio)**: https://www.creem.io/stores/mrgratitudemc
- **Discord Community & Tickets**: https://discord.gg/kjgAytxygB
- **Telegram Channel**: https://t.me/MrGratitudeMC
- **Support Email**: `support@mrgratitudemc.com`

## Current Release (`v3.2.0`)

- **Releases page**: https://github.com/LiuhuiStudio/ChunkSeal-Releases/releases/tag/v3.2.0
- **Live Offline CLI**: `ChunkSeal-Forensics-CLI-3.2.0.jar` (`482,699` bytes, universal Java 21+ for Windows / macOS / Linux — full `D4` 8-orientation `//flip` recovery + Pure-JDK offline Blueprint decoder compatible with Axiom `.bp`, `.mca`, `.litematic`, `.schem`, and `.mcworld`).
- **SHA-256**: `1b7b6bd6831aa740bf86fd828be87b3cebf2d9b7e3775b3394aebd62eafd18a1`
- **GUI Desktop Workbench Note**: The optional GUI Desktop Workbench is currently syncing from `v3.0.1` to the `v3.2.0` `D4` + `.bp` core before public upload. Use `ChunkSeal-Forensics-CLI-3.2.0.jar` for all `v3.2.0` offline verification.

## Local SHA-256 Verification

Before running any downloaded package, verify that its SHA-256 digest matches the official `SHA256SUMS.txt` attached to the release.

### Windows (PowerShell)
```powershell
Get-FileHash .\ChunkSeal-Forensics-CLI-3.2.0.jar -Algorithm SHA256
```

### macOS
```bash
shasum -a 256 ./ChunkSeal-Forensics-CLI-3.2.0.jar
```

### Linux
```bash
sha256sum ./ChunkSeal-Forensics-CLI-3.2.0.jar
```

Run offline with your existing signed Java 21+ runtime (zero unsigned `.exe`/`.dmg` SmartScreen or Gatekeeper friction):
```bash
java -jar ChunkSeal-Forensics-CLI-3.2.0.jar --help
```

## Reporting Bugs & Security Issues

- **Bugs & feature requests**: Open an issue using the templates in this repository. Never attach `master.key`, `forensics_ed25519.key`, `license.dat`, unredacted `antisteal.db`, or raw player IPs.
- **Security vulnerabilities**: See [SECURITY.md](./SECURITY.md) — report privately to `support@mrgratitudemc.com`.

---

## 中文简介

本仓库是 **LIUHUI STUDIO / MrGratitudeMC** 旗下 **ChunkSeal / ChunkSeal Forensics** 的官方公开发布与问题反馈仓库，用于托管离线 CLI / 桌面端官方发行包、SHA-256 校验清单以及公开 Bug / 功能建议 Issue；核心服务端插件源码为闭源私有维护。

- **当前已发布 (`v3.2.0`)**：[`ChunkSeal-Forensics-CLI-3.2.0.jar`](https://github.com/LiuhuiStudio/ChunkSeal-Releases/releases/tag/v3.2.0)（`482,699` 字节，通用 Java 21+，Windows / macOS / Linux 零无签名 `.exe`/`.dmg` 拦截直跑，支持完整 `D4 //flip` 8 姿态盲还原与纯 JDK 离线解析兼容 Axiom `.bp`、`.mca`、`.litematic`、`.schem` 与 `.mcworld`）。可选图形界面桌面工作台正由 `v3.0.1` 同步至 `v3.2.0` 内核后再行公开发布。
- **官方入口**：[纯技术文档](https://mrgratitudemc.com/zh/guide/) · [产品官网](https://mrgratitudemc.com/zh/chunkseal/) · [SpigotMC 免费版](https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/) · [MineBBS 免费版](https://www.minebbs.com/resources/chunkseal-paper-folia-x.19533/) · [Creem 商店](https://www.creem.io/stores/mrgratitudemc) · [Discord](https://discord.gg/kjgAytxygB) · `support@mrgratitudemc.com`
- **安全提醒**：运行前请务必使用上方命令核对 SHA-256。切勿在公开 Issue 中上传 `master.key`、`forensics_ed25519.key`、`license.dat`、未脱敏的 `antisteal.db` 或玩家真实 IP。

---

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. Axiom, WorldEdit, Litematica, MiniHUD, and BlueMap are trademarks or projects of their respective owners, who are not affiliated with and do not endorse ChunkSeal.*
