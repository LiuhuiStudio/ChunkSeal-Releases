# ChunkSeal & ChunkSeal Forensics — Official Releases

Official public releases hub, SHA-256 verification manifests, and issue tracker for **ChunkSeal** and **ChunkSeal Forensics**, built by **Liuhui Studio / MrGratitudeMC**.

> **Scope notice**: This repository hosts official public companion releases (`ChunkSeal Forensics` desktop/CLI packages), SHA-256 verification manifests, and the public bug/feature issue tracker. Core server plugin source code is maintained privately.

## Official Links

- **Website & Docs**: https://mrgratitudemc.com/chunkseal/
- **ChunkSeal Free (Hangar / PaperMC)**: https://hangar.papermc.io/MrGratitudeMC/ChunkSeal
- **ChunkSeal Free (SpigotMC)**: https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/
- **Commercial Store (Creem — Pro & Studio)**: https://www.creem.io/stores/mrgratitudemc
- **Discord Community & Tickets**: https://discord.gg/kjgAytxygB
- **Support Email**: `support@mrgratitudemc.com`

## Release Status

- **Releases page**: https://github.com/leozhang-mc/ChunkSeal-Releases/releases
- The upcoming **`v3.0.0`** desktop builds are currently being finalized and tested. No binary release tag has been published here yet; once frozen, official desktop packages and their SHA-256 manifests will be attached directly to a GitHub Release tag in this repository.
- Server plugin JARs (`Free` / `Pro` / `Studio`) are distributed through the official channels listed above.

## Local SHA-256 Verification

Before running any downloaded package, verify that its SHA-256 digest matches the official manifest published on the corresponding GitHub Release and on https://mrgratitudemc.com/chunkseal/#download.

### Windows (PowerShell)
```powershell
Get-FileHash .\ChunkSeal-Forensics-Windows-x64.zip -Algorithm SHA256
```

### macOS
```bash
shasum -a 256 ./ChunkSeal-Forensics-macOS.dmg
```

### Linux
```bash
sha256sum ./ChunkSeal-Forensics-Linux-x64.tar.gz
# Universal JAR (Win / macOS / Linux, requires Java 21)
sha256sum ./ChunkSeal-Forensics-Desktop.jar
```

Compare the full 64-character hex string (case-insensitive) against the published release manifest.

## SmartScreen & Gatekeeper Notice

Early desktop builds may be **unsigned** while code-signing certificates are pending. Because of this, Windows SmartScreen or macOS Gatekeeper may display an unrecognized-publisher warning.

- **Never disable your antivirus software.**
- Always verify the exact **SHA-256** checksum against the official release manifest before running any binary.
- If the checksum does **not** match, or if you encounter an unexpected security warning, **stop immediately** and contact `support@mrgratitudemc.com`.

## Reporting Bugs & Security Issues

- **Bugs & feature requests**: Open an issue using the templates in this repository. Never attach secrets or raw player IPs.
- **Security vulnerabilities**: See [SECURITY.md](./SECURITY.md) — report privately to `support@mrgratitudemc.com`.

---

## 中文简介

本仓库是 **Liuhui Studio / MrGratitudeMC** 旗下 **ChunkSeal / ChunkSeal Forensics** 的官方公开发布与问题反馈仓库，用于托管桌面端/CLI 官方发行包、SHA-256 校验清单以及公开 Bug / 功能建议 Issue；核心服务端插件源码为闭源私有维护。

- **当前状态**：`v3.0.0` 桌面端构建正在收尾测试中，本仓库暂未发布二进制 Release 标签；冻结后将直接上传至本仓库 [Releases](https://github.com/leozhang-mc/ChunkSeal-Releases/releases) 并附带 SHA-256 清单。
- **官方入口**：[官网](https://mrgratitudemc.com/chunkseal/) · [Hangar 免费版](https://hangar.papermc.io/MrGratitudeMC/ChunkSeal) · [SpigotMC 免费版](https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/) · [Creem 商店](https://www.creem.io/stores/mrgratitudemc) · [Discord](https://discord.gg/kjgAytxygB) · `support@mrgratitudemc.com`
- **安全提醒**：运行前请务必使用上方命令核对 SHA-256。**切勿关闭杀毒软件**；若校验不一致或出现异常警告，请立即停止并联系 `support@mrgratitudemc.com`。切勿在公开 Issue 中上传 `master.key`、`forensics_ed25519.key`、`license.dat`、未脱敏的 `antisteal.db` 或玩家真实 IP。
