# BulutIPTV v1.2.0 — English User Guide

**BulutIPTV** turns your videos across cloud storage (Telegram, Yandex Disk, TeraBox, Google Photos, Google Drive, Mega.nz), **WebDAV** servers, **LAN/SMB network shares**, and **websites** into live **IPTV M3U** playlists.

## 1. Zero-Install Quick Start (Windows)
Download from [GitHub Releases](https://github.com/edizdar/BulutIPTV/releases):
- **Single Executable (`BulutIPTV.exe`):** Double-click to launch; your browser opens `http://localhost:8090` automatically.
- **Portable ZIP (`BulutIPTV-Portable-v1.2.0.zip`):** Extract and run `BulutIPTV.bat` (no Node.js installation required).
- Allow **Private networks** on the Windows Firewall prompt so your Smart TV and phone can connect.

## 2. Video Sources & Preview/Select Import
- **Manual & Auto-Import:** Add individual links or scan Yandex Disk folders, Google Photos albums (auto H.264 Range streams), Google Drive folders (with API Key), Mega.nz nested folders, WebDAV (`PROPFIND` + Basic Auth), LAN/SMB shares (`\\192.168.1.50\Movies`), and webpages (`.m3u8` / `.mp4` / `<video>`).
- **Telegram Bot:** Create a bot via `@BotFather` (`/newbot`), save the token in **Settings**, tap **Start** in your bot's chat, forward videos to it, and click **Pull Telegram Videos**. Review items in the **Discovered Videos (Select to Add)** checklist before adding.

## 3. Three M3U Export Modes
- **Download .m3u / LAN URL:** Streams through your running PC proxy (supports all providers including Mega.nz and LAN/SMB).
- **Direct .m3u (PC-Off):** Resolves direct stream URLs at export time for portable playback when your PC is off.
- **Worker .m3u (24/7):** Deploy `cloudflare-worker/worker.js` to a free Cloudflare Workers account (100,000 requests/day free), enter your Worker URL (and optionally Account ID + API Token for **1-click secret auto-sync**) in **Settings**, and download an M3U that auto-refreshes links 24/7 even when your PC is off.

---

**Developer:** Erol Dizdar ([https://www.eroldizdar.tr](https://www.eroldizdar.tr)) • **License:** MIT License
