# DevronDPI

**One-click DPI bypass for Windows & Android.** Reach websites, apps, online games and voice platforms restricted by your ISP's deep packet inspection (DPI) — no VPN, no speed or ping loss.

🌐 **English** &nbsp;|&nbsp; [Türkçe](README.tr.md) &nbsp;·&nbsp; 💻 [Windows](#windows-devrondpiexe) &nbsp;|&nbsp; 📱 [Android](#android-devrondpiapk)

[![Windows](https://img.shields.io/badge/WINDOWS-10%2F11%20x64%20%26%20ARM64-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](../../releases/latest) [![Android](https://img.shields.io/badge/ANDROID-10%2B%20Rootless-3DDC84?style=for-the-badge&logo=android&logoColor=black)](../../releases/latest) [![Release](https://img.shields.io/github/v/release/RRaynorr/DevronDPI?style=for-the-badge&logo=github&label=RELEASE&color=10B981)](../../releases/latest) [![Downloads](https://img.shields.io/github/downloads/RRaynorr/DevronDPI/total?style=for-the-badge&label=DOWNLOADS&color=E11D48)](../../releases)

[![Kaspersky OpenTIP (Windows)](https://img.shields.io/badge/Kaspersky-OpenTIP_Analysis_%28Windows%29-009982?style=for-the-badge)](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload) [![Kaspersky OpenTIP (Android)](https://img.shields.io/badge/Kaspersky-OpenTIP_Analysis_%28Android%29-009982?style=for-the-badge)](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload)

**[⬇ Download the latest release (Windows `.exe` & Android `.apk`)](../../releases/latest)**

> [!NOTE]
> **Security & Kaspersky Analysis (Windows v1.5 & Android)**
>
> Current `DevronDPI.exe` SHA-256: `b40f5fe4f2aca574c12e961f29636ba05aff998fdd934ad9324c5ea7ca04af28` — [View in Kaspersky OpenTIP](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload).  
> Current `DevronDPI.apk` SHA-256: `8b8a48bc5525a509296787e212960492288e23830f5eaa52e30a200c07280eed` — [View in Kaspersky OpenTIP](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload).  
> Because the executable is unsigned and bundles the Microsoft-signed `WinDivert` driver, some scanners may show heuristic or `RiskTool` warnings (false positives). In a written review of an earlier v1.5 submission, Kaspersky malware analyst Anastasiya Makarova confirmed the software is legitimate and not malicious; `not-a-virus:HEUR:RiskTool.Multi.WinDivert.gen` may still appear due to WinDivert's packet handling capabilities.

---

## Windows (`DevronDPI.exe`)

Nothing to install — run `DevronDPI.exe` and press **CONNECT**. Works on **Windows 10/11 x64** and **Windows ARM64**.

| Connected | Logs & Live Metrics | Light Theme |
|:---:|:---:|:---:|
| <img src="docs/connected-en.png" width="250" alt="Windows connected screen"> | <img src="docs/logs-en.png" width="250" alt="Windows Logs screen"> | <img src="docs/light-theme-en.png" width="250" alt="Windows Light theme"> |

<details>
<summary><b>View In-App Settings screenshot</b></summary>
<p align="center"><img src="docs/settings-en.png" width="320" alt="Windows in-app Settings screen"></p>
</details>

### Key features (Windows)

- **Zero config & network memory.** Tests your network, finds a method that works and saves it per network (home Wi-Fi, hotspot…). Later connects are faster.
- **Not a VPN.** Traffic goes straight to its destination, so ping and speed stay the same.
- **"Connected" means connected.** Only turns green after verifying a working encrypted connection with blocked test sites.
- **In-app Settings & streamlined tray menu.** Manage every option cleanly inside the window's **Settings** screen with sliding sub-pages, leaving a compact 5-item notification area menu.
- **Encrypted DNS (DoH) & Preferred DNS.** Choose **Auto, Yandex, OpenDNS, AdGuard, Quad9 or Cloudflare**, and toggle **Encrypted DNS (DoH)** to tunnel system DNS over HTTPS with automatic failover, optional Strict DoH (fail-closed) mode, IPv6 TCP:53 support and LAN/Captive Portal exemption.
- **Anycast access bridge.** Routes directly blocked provider IPs (`1.1.1.1`, `9.9.9.9`, etc.) to a certificate-verified alternative Anycast IP of the same provider.
- **Driverless System Proxy Mode (ARM64 & non-admin PCs).** Run locally via loopback proxy without the WinDivert driver or admin rights (auto-enabled on Windows ARM64).
- **Visual Selected Apps picker (Include / Exclude).** Pick running apps with icons and live search under **Settings → Selected apps** to protect only chosen apps, exclude selected apps (e.g. banking apps or games), or clear to protect the entire system.
- **Site rules & network profiles.** View, remove or reset saved per-site rules and remembered networks with human-readable names under **Settings → Site rules & network profiles**.
- **4-stage Connection X-Ray & 8-site Quick Test.** Live timings for `1. DNS → 2. TCP → 3. TLS SNI → 4. 24 KB Flow`, parallel **8-site Quick Test**, and verified **Apply Working Rule** / **Add to Exempt List** actions.
- **Game, anti-cheat, public & custom exemptions.** Passes `.gov`, `.edu` and gaming/anti-cheat backends (`Riot/Vanguard`, `Steam`, `Battle.net`, `EasyAntiCheat`, `BattlEye`) untouched; add your own domains under **Settings → Exempt sites**.
- **Tracker & ad shield (optional, 0 ms).** Blocks known ad, tracker and telemetry domains locally without decrypting HTTPS or installing certificates, with a live blocked counter on Home.
- **Discord voice & automatic Watchdog recovery.** Helps prevent "RTC Connecting" stalls, automatically recovers from unexpected engine drops with exponential backoff, and re-verifies protection after Wi-Fi changes, sleep or lock screen.
- **5 languages, live theme sync & signed updates.** English (default), Turkish, Russian, Persian (RTL) and Spanish, live Windows Dark/Light sync, one-click settings backup/restore, `portable.flag` USB mode, and RSA-2048 signed rules (`rules.json`) & update manifests (`version.json`).

<details>
<summary><b>Windows usage, notification area menu and admin rights</b></summary>

1. Run `DevronDPI.exe` and press **CONNECT**. Windows asks for admin rights (UAC) the first time in driver mode — click **Yes** (or turn on **System Proxy Mode** in Settings to run without admin rights).
2. The analysis takes a few seconds; press the button again while connecting to cancel.
3. Turn on **Run in background** to hide to the notification area on close/minimize, with live Windows drop/reconnect notifications.
4. **Run at startup** approves UAC once and copies the exe to `C:\Program Files\DevronDPI\` with a scheduled task so you aren't prompted again. Turning it off removes both.

<p align="center"><img src="docs/notification-menu-en.png" width="230" alt="Streamlined 5-item notification area menu"></p>

</details>

---

## Android (`DevronDPI.apk`)

Standalone **rootless** Material 3 app for **Android 10+** (`3.57 MB` signed APK). Uses Android's local on-device `VpnService` — **not an external VPN**, no remote server, no speed or ping loss.

| Dark Mode (Connected) | Light Mode (Connected) |
|:---:|:---:|
| <img src="docs/android-connected-en.png" width="240" alt="Android Dark mode connected"> | <img src="docs/android-light-en.png" width="240" alt="Android Light mode connected"> |

### Key features (Android)

- **Rootless on-device DPI bypass.** Splits TLS `ClientHello` records & TCP segments locally, blocks QUIC (UDP 443) so browsers and Discord fall back to TCP TLS, and prevents dual-stack 4G/5G IPv6 DPI leaks.
- **Per-app protection (Include / Exclude).** Choose which apps go through DevronDPI — or exclude selected apps while protecting everything else — with icons and search.
- **Encrypted DNS (DoH) & Preferred DNS.** Pick **Auto, Yandex, OpenDNS, AdGuard, Quad9 or Cloudflare**, with optional RFC 8484 **Encrypted DNS (DoH)**, non-standard-port fallback, instant local caching and automatic cache refresh when switching networks.
- **Tracker & ad shield.** Toggle local 0-ms ad/tracker blocking with live protected-flow and blocked counters.
- **4-stage Connection X-Ray & parallel 8-site test.** Tap the pulse icon in the top bar to probe any domain or run a parallel 8-site benchmark with one-click copy.
- **Quick Settings tile & auto-start on boot.** Toggle DevronDPI directly from Android's notification shade or start automatically when your phone boots.
- **5 languages, Dark/Light/System theme, Watchdog & signed updates.** English, Turkish, Russian, Persian (RTL) and Spanish, Material 3 themes, live logs viewer, automatic proxy Watchdog recovery, local LAN DNS resolution, RSA-2048 signed `version.json` update checks and shared signed `rules.json` updates.

### Android installation

1. Download `DevronDPI.apk` from the [latest release](../../releases/latest) on Android 10 or newer.
2. Install the APK (allow installing unknown apps when prompted by Android).
3. Open **DevronDPI**, tap **CONNECT**, and approve Android's local VPN dialog once. Optionally add the **DevronDPI** Quick Settings tile from your notification shade.

---

## Good to know

- **General IP blocks can't be bypassed.** If a site is directly blocked by IP (aside from supported Anycast providers), no DPI tool can open it; you need a VPN. DevronDPI detects this and tells you.
- **"Connected" doesn't guarantee every site.** It means the test sites are reachable.
- **Encrypted DNS (DoH) is optional.** Turn on **Encrypted DNS (DoH)** in Settings (Windows & Android) to encrypt DNS lookups over HTTPS. When off, DNS queries go over UDP to your selected DNS server (local/LAN names automatically bypass DoH).
- **On company or school networks,** DNS redirection may stop internal hostnames from resolving.
- **The QUIC block** may affect VPNs that use UDP 443.
- **Android VPN slot:** Android allows only one active `VpnService` at a time, so DevronDPI cannot run simultaneously with another VPN app on Android.

## Privacy

- No data collection, no telemetry. On Windows, settings and logs (`devron.conf`, `devron.log`, `devron-engine.log`, `rules.cache.json`) stay in `%AppData%\DevronDPI` (or beside the exe in portable mode). On Android, preferences and cached signed rules stay in private app storage.
- Connection checks and the **Connection test** only verify the encrypted handshake and initial response with the tested addresses. On Windows, automatic reachability checks also contact a few popular public sites (for example `discord.com`, `youtube.com`, `x.com`, `wikipedia.org`). None of your personal data is sent, but, as with any connection, those sites see your IP address.
- Only two things go to third parties: **DNS queries** to the selected provider (Yandex, OpenDNS, AdGuard, Quad9 or Cloudflare; in Auto mode with DoH, Google may also be used as a fallback) and **update / signed rule checks** to GitHub. Their own privacy policies apply.

## Security

- **Updates** come from GitHub and require your approval before installation. Windows verifies the downloaded file against the signed SHA-256 digest. Android checks the digest format and opens the download in your browser. Android verifies the package signature during installation. See [CHANGELOG.md](CHANGELOG.md) for changes.
- **Signed rule updates (`rules.json`)** are verified against an embedded RSA-2048 public key on both Windows and Android. Unsigned, tampered, or out-of-range bundles are rejected; no code or commands can be executed.
- **The Windows exe isn't code-signed yet,** so you may see a Windows SmartScreen or "Unknown publisher" warning. Only download it from the [releases](../../releases) page and compare the SHA-256 hash with the release notes.
- **WinDivert on Windows.** DevronDPI extracts the embedded driver files to `%ProgramFiles%\DevronDPI\WinDivert-<tag>`, which inherits Windows permissions from Program Files. The separate `WinDivert` folder is reserved for administrator-provided replacements.
- **Conflicting DPI services.** DevronDPI only reports conflicts. Click the warning for details. To resolve a conflict, stop the listed services in Windows Services (`services.msc`) and use the corresponding applications’ uninstallers to remove them.
- **Antivirus false positives.** Because the Windows executable is unsigned and bundles the Microsoft-signed `WinDivert` network packet driver (also used by GoodbyeDPI), some antivirus engines and online scanners may flag it as if it were malware with generic heuristic or `RiskTool` labels (such as `RiskTool.WinDivert`, `Trojan`/`Agent`, `MalwareX-gen`, or `Wacatac`). These are false positives — DevronDPI is not malware and does not collect or exfiltrate data. If an antivirus blocks the driver, you can switch to **System Proxy Mode** in Settings. See the [Kaspersky OpenTIP analysis](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload) for the current Windows v1.5 executable (`b40f5fe4f2aca574c12e961f29636ba05aff998fdd934ad9324c5ea7ca04af28`). See the [Kaspersky OpenTIP analysis](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload) for the current Android APK (SHA-256: `8b8a48bc5525a509296787e212960492288e23830f5eaa52e30a200c07280eed`).

To report a vulnerability, see [SECURITY.md](SECURITY.md).

<details>
<summary><b>How it works</b></summary>

DPI systems usually identify the site you're visiting from the SNI field of the TLS ClientHello. DevronDPI processes outbound connection setup locally on your device before packets leave:

- **SNI splitting:** the ClientHello is split into separate segments so the DPI never sees the hostname in one piece.
- **Auto-TTL & smart protection:** on Windows driver mode, the hop distance measured from the server's SYN-ACK is used to tune delivery parameters automatically.
- **DNS redirection & Encrypted DNS (DoH):** UDP 53 queries are redirected to clean non-standard-port DNS (Yandex :1253, OpenDNS :5353, AdGuard :5353) or tunneled over HTTPS when **Encrypted DNS (DoH)** is enabled on Windows and Android.
- **Anycast bridge:** when `1.1.1.1`, `9.9.9.9`, `208.67.222.222`, `8.8.8.8` or `94.140.14.14` is directly blocked, traffic is routed to an OS-certificate-verified alternative Anycast IP of the same provider.
- **QUIC blocking:** outbound UDP 443 is dropped, so browsers and Discord fall back from HTTP/3 to TLS over TCP.
- **Android on-device tunnel:** uses Android's local `VpnService` with `hevtunnel` (`hev-socks5-tunnel`) and an on-device DPI proxy — no external server and no root required.

On Windows driver mode port 443, only initial handshake packets reach user mode. Downloads, video and game traffic stay in the kernel, keeping CPU usage near zero.

</details>

## FAQ

<details>
<summary><b>It says "Connected" but a site won't open.</b></summary>

Open **Settings → Connection test** (or the pulse icon on Android) and enter that site's address to run the 4-stage Connection X-Ray. On Windows, if an alternative method or exempting the site works, DevronDPI verifies it and offers a one-click fix. Direct IP blocks require a VPN.
</details>

<details>
<summary><b>Discord is stuck on "RTC Connecting".</b></summary>

This usually clears up while DevronDPI is connected. It won't if the voice server's IP is blocked. Make sure you're connected and the Logs show no errors.
</details>

<details>
<summary><b>How does Encrypted DNS (DoH) work with Auto DNS?</b></summary>

When **Preferred DNS** is set to **Auto** and **Encrypted DNS (DoH)** is turned on, DevronDPI automatically picks a working DoH provider and fails over seamlessly if one is unreachable — while keeping local network and Captive Portal addresses exempt.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

On Windows, turn off **Run at startup** in Settings to remove the scheduled tasks and the protected executable. Exit DevronDPI and delete `DevronDPI.exe`. You can also delete `%AppData%\DevronDPI` and any remaining `%ProgramFiles%\DevronDPI\WinDivert-<tag>` driver folders. On Android, uninstall the app from Android Settings.
</details>

## Reporting issues

Open an issue on the [Issues](../../issues) page and include:

- The output of **Copy logs** on the **Logs** screen (includes version, method summary, counters and engine logs).
- Your platform (Windows or Android), what you did and what happened, with a screenshot if you can.

Logs may contain the hostnames of tested sites, so take a quick look before posting them.

## License

Closed-source freeware, distributed under the [LICENSE](LICENSE) terms. © 2026 RRaynorr

Windows uses WinDivert (LGPLv3) and Android uses `hevtunnel` / `hev-socks5-tunnel` (Apache-2.0 / MIT / BSD-3-Clause). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for full details.
