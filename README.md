![ChunkSeal](assets/og-chunkseal.png)

# ChunkSeal & ChunkSeal Forensics — Official Releases

Official public releases hub, SHA-256 verification manifests, and issue tracker for **ChunkSeal** and **ChunkSeal Forensics**, built by **LIUHUI STUDIO / MrGratitudeMC**.

> **Important Placement Warning / 防呆提醒**: `ChunkSeal-Forensics-CLI` and `ChunkSeal-Forensics-Desktop` are **standalone offline administrator apps** run locally via `java -jar` — **do NOT place inside server `plugins/`**!  
> **Scope notice**: This repository hosts official public companion releases (`ChunkSeal Forensics` CLI / desktop packages), SHA-256 verification manifests, and the public bug/feature issue tracker. Core server plugin source code is maintained privately.

## Official Links

- **Website & Tree Tutorials**: [Product Page](https://mrgratitudemc.com/chunkseal/) · [Tree Guide (EN)](https://mrgratitudemc.com/wiki/chunkseal/) · [中文树状图文教程](https://mrgratitudemc.com/zh/wiki/chunkseal/)
- **Patreon & Afdian**: [Patreon](https://www.patreon.com/c/MrGratitudeMC) · [爱发电 (CN)](https://ifdian.net/a/MrGratitudeMC)
- **ChunkSeal Free (SpigotMC)**: https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/
- **ChunkSeal Free (MineBBS)**: https://www.minebbs.com/resources/chunkseal-paper-folia-x.19533/
- **Commercial Store (Creem — Pro & Studio)**: https://www.creem.io/stores/mrgratitudemc
- **Discord Community & Tickets**: https://discord.gg/kjgAytxygB
- **Telegram Channel**: https://t.me/MrGratitudeMC
- **Support Email**: `support@mrgratitudemc.com`

## Current Release (`v3.2.1`)

- **Releases page**: https://github.com/LiuhuiStudio/ChunkSeal-Releases/releases/tag/v3.2.1
- **Live Offline CLI**: `ChunkSeal-Forensics-CLI-3.2.1.jar` (`485,874` bytes / `474 KB`, universal Java 21+ for Windows / macOS / Linux — full `D4` 8-orientation `//flip` recovery + Pure-JDK offline Blueprint decoder compatible with Axiom `.bp`, `.mca`, `.litematic`, `.schem`, and `.mcworld`).
- **CLI SHA-256**: `293014c6672aeedb0ce41fc955e2a9f57ad4113022d101242b95f2c79dac7177`
- **Live Desktop GUI Workbench**: `ChunkSeal-Forensics-Desktop-3.2.1.jar` (`16,054,132` bytes / `15.3 MB`, universal Java 21+ GUI workbench for Windows / macOS / Linux — `10/10` E2E PASS, built on the `v3.2.1` `D4` + `.bp` core with embedded `META-INF/LICENSE.txt`).
- **Desktop GUI SHA-256**: `6499f766280f23de4402763b1f63f535c92a0feea8725c194def11ffd4c9e969`

### What's New in `v3.2.1`

- **Tiered privacy retention & transparent purge**: `privacy.retention-days: 30`, `privacy.batch-retention-days: 180`, and two-step `/chunkseal purge-player <uuid> --confirm` with GDPR Art. 17(3)(e) notice.
- **Neutral forensic terminology & licensing**: `SIGNAL_STATUS: BATCH_CORRELATED`, `Operator Self-Signature (NOT notarized by Liuhui Studio)`, purely offline `REVOKED_DIGESTS`, and embedded `META-INF/LICENSE.txt` across all JARs.
- **Pipeline hardening & console bake**: PacketEvents 2.x / GrimAC / ViaVersion Netty pipeline hardening and console `/chunkseal ussf bake <r> <world> [cx] [cz]`.
- **Desktop GUI now live**: Universal Java 21+ `ChunkSeal-Forensics-Desktop-3.2.1.jar` ships alongside `ChunkSeal-Forensics-CLI-3.2.1.jar` on GitHub Releases `v3.2.1`.

## Local SHA-256 Verification

Before running any downloaded package, verify that its SHA-256 digest matches the official `SHA256SUMS.txt` attached to the release.

### Windows (PowerShell)
```powershell
Get-FileHash .\ChunkSeal-Forensics-CLI-3.2.1.jar -Algorithm SHA256
Get-FileHash .\ChunkSeal-Forensics-Desktop-3.2.1.jar -Algorithm SHA256
```

### macOS
```bash
shasum -a 256 ./ChunkSeal-Forensics-CLI-3.2.1.jar
shasum -a 256 ./ChunkSeal-Forensics-Desktop-3.2.1.jar
```

### Linux
```bash
sha256sum ./ChunkSeal-Forensics-CLI-3.2.1.jar
sha256sum ./ChunkSeal-Forensics-Desktop-3.2.1.jar
```

Run offline with your existing signed Java 21+ runtime (zero unsigned `.exe`/`.dmg` SmartScreen or Gatekeeper friction):
```bash
java -jar ChunkSeal-Forensics-CLI-3.2.1.jar --help
java -jar ChunkSeal-Forensics-Desktop-3.2.1.jar
```

## Reporting Bugs & Security Issues

- **Bugs & feature requests**: Open an issue using the templates in this repository. Never attach `master.key`, `forensics_ed25519.key`, `license.dat`, unredacted `antisteal.db`, or raw player IPs.
- **Security vulnerabilities**: See [SECURITY.md](./SECURITY.md) — report privately to `support@mrgratitudemc.com`.

---

## 中文简介

本仓库是 **LIUHUI STUDIO / MrGratitudeMC** 旗下 **ChunkSeal / ChunkSeal Forensics** 的官方公开发布与问题反馈仓库，用于托管离线 CLI / 桌面端官方发行包、SHA-256 校验清单以及公开 Bug / 功能建议 Issue；核心服务端插件源码为闭源私有维护。

- **当前已发布 (`v3.2.1`)**：[GitHub Releases `v3.2.1`](https://github.com/LiuhuiStudio/ChunkSeal-Releases/releases/tag/v3.2.1)
  - 离线 CLI：`ChunkSeal-Forensics-CLI-3.2.1.jar`（`485,874` 字节 / `474 KB`，SHA-256：`293014c6672aeedb0ce41fc955e2a9f57ad4113022d101242b95f2c79dac7177`）
  - 桌面端 GUI 工作台：`ChunkSeal-Forensics-Desktop-3.2.1.jar`（`16,054,132` 字节 / `15.3 MB`，通用 Java 21+，`10/10` E2E PASS，SHA-256：`6499f766280f23de4402763b1f63f535c92a0feea8725c194def11ffd4c9e969`）
  - 两者均基于本机 Java 21+ 运行（零无签名 `.exe`/`.dmg` 拦截），支持完整 `D4 //flip` 8 姿态盲还原与纯 JDK 离线解析兼容 Axiom `.bp`、`.mca`、`.litematic`、`.schem` 与 `.mcworld`。
- **`v3.2.1` 主要更新**：30 天 / 180 天分级隐私留存（`privacy.retention-days: 30`、`privacy.batch-retention-days: 180`）及双步 `/chunkseal purge-player <uuid> --confirm`（附 GDPR 第 17(3)(e) 条提示）；中性溯源术语（`SIGNAL_STATUS: BATCH_CORRELATED`、`Operator Self-Signature (NOT notarized by Liuhui Studio)`）；纯离线 `REVOKED_DIGESTS` 与全 JAR 内置 `META-INF/LICENSE.txt`；PacketEvents 2.x / GrimAC / ViaVersion Netty 管道加固及控制台 `/chunkseal ussf bake <r> <world> [cx] [cz]`。
- **官方入口**：[纯技术文档](https://mrgratitudemc.com/zh/guide/) · [产品官网](https://mrgratitudemc.com/zh/chunkseal/) · [SpigotMC 免费版](https://www.spigotmc.org/resources/chunkseal-stop-silent-world-downloading-map-theft.142034/) · [MineBBS 免费版](https://www.minebbs.com/resources/chunkseal-paper-folia-x.19533/) · [Creem 商店](https://www.creem.io/stores/mrgratitudemc) · [Discord](https://discord.gg/kjgAytxygB) · `support@mrgratitudemc.com`
- **安全提醒**：运行前请务必使用上方命令核对 SHA-256。切勿在公开 Issue 中上传 `master.key`、`forensics_ed25519.key`、`license.dat`、未脱敏的 `antisteal.db` 或玩家真实 IP。

---

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. Axiom, WorldEdit, Litematica, MiniHUD, and BlueMap are trademarks or projects of their respective owners, who are not affiliated with and do not endorse ChunkSeal.*
