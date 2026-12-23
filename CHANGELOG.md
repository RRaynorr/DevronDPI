# Changelog / Değişiklik Günlüğü

## 1.5.1 — 2026-12-23

### English
**Fixes**
- **Reliable in-app updates while connected (Windows):** Starting an update now cancels active auto-connect/watchdog work, cleanly stops the running engine and shuts down the elevated background host before downloading and swapping the executable; locked leftover `.old` backups are handled safely with a unique backup fallback and cleaned up on next launch.
- **High-DPI title bar layout fix (1440p / 2K / 4K):** Fixed the `DEVRON DPI` title bar wordmark overlapping the Settings icon on 1440p, 4K and mixed-DPI multi-monitor setups by scaling brand typography in window-monitor pixel units and fitting it against the actual paint surface.
- **Multi-resolution DPI layout tests:** Added automated unit tests validating title bar clearance, button ordering and window fit across 1080p, 1440p (2K) and 2160p (4K) resolutions and 100%–200% DPI scales.

### Türkçe
**Düzeltmeler**
- **Bağlıyken sorunsuz uygulama içi güncelleme (Windows):** Güncelleme başlatıldığında devam eden otomatik bağlanma/watchdog durdurulur, aktif motor ve yükseltilmiş arka plan süreci indirme ve dosya değişimi öncesinde temizce kapatılır; önceki sürümden kilitli kalan `.old` yedekleri benzersiz yedek adıyla güvenle aşılır ve sonraki açılışta temizlenir.
- **Yüksek DPI başlık çubuğu düzeltmesi (1440p / 2K / 4K):** 1440p, 4K ve farklı ölçekli çoklu monitörlerde `DEVRON DPI` yazısının ayarlar simgesinin üstüne binmesi, marka yazı tipini pencere monitörü piksel biriminde ölçekleyip gerçek çizim yüzeyinde sığdırarak giderildi.
- **Çoklu çözünürlük DPI düzen testleri:** 1080p, 1440p (2K) ve 2160p (4K) ekran çözünürlükleri ile %100–%200 DPI ölçeklerinde başlık boşluğu, buton sırası ve pencere sığmasını doğrulayan otomatik birim testleri eklendi.

## 1.5 — 2026-12-22

### English
**What's new**
- **Redesigned interface (Windows & Android):** Refreshed Home, Settings, Logs, Connection X-Ray, Selected apps, Site rules, Exempt list, Backup, Shortcut and Info & Privacy with consistent dark and light themes, vector icons and DNS provider badges in their brand colors.
- **Antivirus recovery (Windows):** When antivirus software or Microsoft Defender blocks the driver (errors 225/226), DevronDPI offers a one-click switch to driverless System Proxy Mode.
- **Safer updates and builds:** Restricted HTTPS updates to the designated repository, added CDN redirect validation, and enforced pinned WinDivert SHA-256 hashes and driver signature verification during builds.
- **Stability, accessibility and translations:** Fixed log search focus and text issues, improved logo rendering on high-resolution displays, and simplified wording across all five languages for greater consistency.
- **RSA-2048 signed update manifests (Windows & Android):** `version.json` is now cryptographically signed with RSA-2048 and verified by both Windows and Android updaters before offering or applying an update.
- **Automatic Watchdog recovery (Windows & Android):** If the Windows engine or Android local proxy stops unexpectedly while connected, DevronDPI automatically attempts recovery with exponential backoff (up to 3 retries) and resets cleanly on manual stop.
- **Hardened Encrypted DNS (DoH) & IPv6 TCP:53:** Added optional **Strict DoH** (fail-closed) mode, rate-limited DoH fallback warnings, an increased 64 in-flight DoH limit, IPv6 TCP:53 DNS routing, and smart expiry/oldest eviction instead of full table clears.
- **Android shutdown & proxy stability:** Moved blocking VPN teardown off the main thread to prevent ANRs, added proxy connection/pool protection and buffered HTTP header reads, synchronized `SignedRulesAndroid` with atomic file writes, and routed local LAN hostnames to system DNS instead of returning `NXDOMAIN`.

### Türkçe
**Yenilikler**
- **Yenilenen arayüz (Windows ve Android):** Ana ekran, Ayarlar, Kayıtlar, Bağlantı Testi, Seçili uygulamalar, Site kuralları, Muafiyet listesi, Yedekleme, Kısayol ve Bilgi & Gizlilik ekranları tutarlı koyu ve açık temalar, vektör ikonlar ve marka renkleriyle hazırlanan DNS sağlayıcı rozetleriyle yenilendi.
- **Antivirüs engeli sonrası kurtarma (Windows):** Antivirüs yazılımı veya Microsoft Defender sürücüyü engellediğinde (225/226 hata kodları), DevronDPI tek tıkla sürücüsüz Sistem Proxy Modu'na geçiş önerir.
- **Güncelleme ve derleme güvenliği:** HTTPS güncellemeleri belirlenen depoyla sınırlandırıldı, CDN yönlendirme doğrulaması eklendi ve derleme sırasında WinDivert için sabit SHA-256 değerleri ile sürücü imzasının doğrulanması zorunlu hale getirildi.
- **Kararlılık, erişilebilirlik ve dil iyileştirmeleri:** Kayıt aramasındaki odak ve metin sorunları düzeltildi, yüksek çözünürlüklü ekranlarda logo çizimi iyileştirildi ve beş dilde metinler sadeleştirilerek tutarlılık artırıldı.
- **RSA-2048 imzalı güncelleme bildirimi (Windows ve Android):** `version.json` artık RSA-2048 ile dijital olarak imzalanır ve güncelleme sunulmadan veya uygulanmadan önce hem Windows hem Android tarafında doğrulanır.
- **Otomatik Watchdog kurtarma (Windows ve Android):** Bağlantı açıkken Windows motoru veya Android yerel proxy beklenmedik şekilde durursa, DevronDPI üstel beklemeyle (en fazla 3 deneme) otomatik kurtarma uygular; manuel durdurmada kurtarma temiz biçimde sıfırlanır.
- **Güçlendirilen Şifreli DNS (DoH) ve IPv6 TCP:53:** İsteğe bağlı **Katı DoH** (şifresiz DNS'e düşmeyi engelleme), hız sınırlı DoH düşüş uyarısı, 64 eşzamanlı DoH sorgu sınırı, IPv6 TCP:53 yönlendirme ve tam tablo temizliği yerine süresi dolan/en eski kayıt temizliği eklendi.
- **Android kapanış ve proxy kararlılığı:** ANR hatalarını önlemek için bloklayıcı VPN kapatma işlemleri ana iş parçacığından arka plana taşındı, proxy bağlantı/havuz koruması ve tamponlu HTTP başlık okuma eklendi, `SignedRulesAndroid` eşzamanlı yazımlara karşı atomik hale getirildi ve yerel ağ alan adları `NXDOMAIN` yerine sistem DNS'ine yönlendirildi.

## 1.4.2 — 2026-12-06

### English
**What's new**
- **Selected only / Exclude selected app filtering (Windows & Android):** Protect either only chosen apps or all apps except selected ones (such as banking apps or games) under **Selected apps**.
- **Site rules & network profiles management (Windows):** Added **Settings → Site rules & network profiles** to inspect, remove or reset saved per-site rules and remembered networks with human-readable adapter names.
- **Stronger System Proxy Mode (Windows):** Reassembles multi-segment Post-Quantum (`ML-KEM`) TLS `ClientHello` handshakes and splits them across two RFC-valid TLS records.
- **Android Encrypted DNS (DoH), update checks & LAN improvements:** Added built-in RFC 8484 **Encrypted DNS (DoH)** across the 6 built-in providers, in-app update checking against `version.json`, automatic DNS/DoH cache refresh when switching networks, and full RFC 1918 LAN exclusions (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) on Android 13+.
- **UI fix (Windows):** Expanded the Settings sub-page title bar width so long sub-page titles display cleanly without clipping.

### Türkçe
**Yenilikler**
- **Sadece seçilenler / Seçilenler hariç uygulama filtreleme (Windows ve Android):** **Seçili uygulamalar** ekranında yalnızca seçilen uygulamaları koruma veya seçilen uygulamalar (ör. bankacılık uygulamaları ya da oyunlar) hariç tümünü koruma seçeneği eklendi.
- **Site kuralları ve ağ profilleri yönetimi (Windows):** Kayıtlı site kurallarını ve hatırlanan ağları okunaklı yerel adlarla görüntüleme, tekil silme ve toplu sıfırlama için **Ayarlar → Site kuralları ve ağ profilleri** ekranı eklendi.
- **Güçlendirilen Sistem Proxy Modu (Windows):** Sürücüsüz modda çok segmentli Post-Quantum (`ML-KEM`) TLS `ClientHello` paketlerini birleştirme ve iki geçerli RFC TLS kaydına bölme desteği eklendi.
- **Android Şifreli DNS (DoH), güncelleme kontrolü ve LAN iyileştirmeleri:** Yerleşik 6 sağlayıcıyla RFC 8484 **Şifreli DNS (DoH)**, `version.json` üzerinden uygulama içi güncelleme bildirimi, Wi-Fi/mobil veri geçişlerinde otomatik DNS/DoH önbellek temizliği ve Android 13+ üzerinde tüm RFC 1918 yerel ağ aralıklarının (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) hariç tutulması eklendi.
- **Arayüz düzeltmesi (Windows):** Ayar alt sayfalarındaki üst başlık alanı genişletilerek uzun başlıkların kesilmesi giderildi.

## 1.4.1 — 2026-12-06

### English
**Fixes & Performance**
- **Windows startup & logon reliability:** Fixed the scheduled logon task passing `--autostart --minimized`, extended IPC attach wait on startup to prevent unexpected UAC prompts, kept auto-connect retrying when DHCP/internet comes online a few seconds after boot, reduced idle elevated host wait to 90 seconds, and fixed startup task creation for standard (non-admin) Windows accounts.
- **System Proxy Mode async relay & shutdown safety:** Rewrote the local loopback proxy to use non-blocking async I/O (eliminating ThreadPool starvation and timer leaks under heavy browsing), added a 256-connection cap, and hooked `SessionEnding` + `ProcessExit` so Windows proxy settings are restored cleanly on shutdown.
- **Encrypted DNS (DoH) & packet-loop speed:** Added an overall 4 s timeout budget, 15 s failed-endpoint cooldown, buffered HTTP response parsing and a 16 in-flight cap for DoH; enforced the 35 ms table refresh limit in `ProcessMatcher`, switched hot-path exemption/tracker lookups to O(1) `HashSet`, and prevented stdout pipe deadlocks in `schtasks`/`sc` helpers.

### Türkçe
**Düzeltmeler ve Performans**
- **Windows açılış ve oturum güvenilirliği:** Başlangıç görevine `--autostart --minimized` argümanı eklendi, açılışta gereksiz UAC istemini önlemek için IPC bekleme süresi korundu, internet birkaç saniye geç geldiğinde otomatik bağlanmanın yeniden denemesi sağlandı, boşta bekleyen motor süreci 90 saniyeye indirildi ve standart (yönetici olmayan) hesaplarda görev SID'si düzeltildi.
- **Sistem Proxy Modu asenkron aktarım ve kapanış güvenliği:** Yerel loopback proxy tamamen asenkron G/Ç yapısına geçirildi (yoğun bağlantıda ThreadPool tıkanması ve zamanlayıcı birikimi giderildi), 256 eşzamanlı bağlantı sınırı eklendi ve Windows kapanışında proxy ayarlarının temizlenmesi için `SessionEnding` + `ProcessExit` kancaları eklendi.
- **Şifreli DNS (DoH) ve paket döngüsü hızı:** DoH için toplam 4 sn zaman aşımı bütçesi, 15 sn başarısız uç soğuma süresi, tamponlu HTTP yanıt okuma ve 16 eşzamanlı sorgu sınırı eklendi; `ProcessMatcher` 35 ms yenileme sınırı korundu, sıcak yoldaki muafiyet/izleyici kontrolleri O(1) `HashSet` yapısına geçirildi ve `schtasks`/`sc` çıktılarındaki pipe kilitlenme riski giderildi.

## 1.4 — 2026-11-28

### English
**What's new**
- **In-app Settings with sliding sub-pages & streamlined tray menu:** Moved all preferences, Preferred DNS, Hotkey, Exempt sites, Selected apps, Backup/Restore and Connection X-Ray into a single-surface in-app **Settings** view, leaving a clean 5-item notification area menu. Added inline update checking with a `v1.4` badge and a **What's new** modal.
- **Encrypted DNS (DoH) & Cloudflare DNS:** Added **Cloudflare (1.1.1.1)** to Preferred DNS and an optional **Encrypted DNS (DoH)** toggle (RFC 8484 direct-IP HTTPS, Keep-Alive pool, TTL cache, automatic provider failover and LAN/Captive Portal exemption).
- **Visual Selected Apps picker & 8-site Quick Test:** Pick running apps with icons and live search under **Settings → Selected apps**, and run a parallel 4-stage **8-site Quick Test** inside Connection X-Ray with one-click copy.
- **Driverless System Proxy Mode (Windows ARM64 & non-admin PCs):** Added an optional local loopback proxy mode requiring no WinDivert driver or administrator rights (enabled automatically on Windows ARM64).
- **New languages (RU, FA, ES) & live blocked counter:** Added **Russian (RU)**, **Persian (FA, RTL)** and **Spanish (ES)** alongside existing English and Turkish (5 languages total, English default), live blocked-trackers counter on Home, and status-badged taskbar/tray icons.
- **Standalone Android release (`DevronDPI.apk`, rootless Android 10+):** Shipped a signed Material 3 Android app with local on-device `VpnService` + DPI proxy, IPv6 `AAAA` leak prevention on 4G/5G, visual per-app picker, cached Preferred DNS, Tracker & ad shield, parallel 4-stage X-Ray & 8-site benchmark, Quick Settings tile, auto-start on boot, 5 languages, Dark/Light themes and shared RSA-2048 signed rules.

**Fixes**
- Fixed Windows 11 double drop-shadow halo, Light/Dark theme transition frame skips and card edge bleed, warning banner clipping over the power orb, and live settings hot-reload without false drop notifications or timer resets.
- Fixed Android 14/15 foreground service startup edge cases, fragmented TLS ClientHello reassembly, socket relay half-close handling, Turkish-locale hostname normalization, and log viewer clear/copy behavior.

### Türkçe
**Yenilikler**
- **Uygulama içi Ayarlar, kayan alt sayfalar ve sadeleştirilmiş bildirim alanı menüsü:** Tüm ayarlar, Tercih Edilen DNS, Kısayol, Muafiyet Listesi, Seçili Uygulamalar, Yedekleme ve Bağlantı Testi tek yüzeyli **Ayarlar** ekranına taşındı; bildirim alanı menüsü 5 satırla sadeleştirildi. Satır içi güncelleme kontrolü (`v1.4` rozetli) ve **Yenilikler** penceresi eklendi.
- **Şifreli DNS (DoH) ve Cloudflare DNS:** Tercih Edilen DNS listesine **Cloudflare (1.1.1.1)** ve isteğe bağlı **Şifreli DNS (DoH)** anahtarı eklendi (doğrudan IP üzerinden RFC 8484 HTTPS, Keep-Alive havuzu, TTL önbelleği, otomatik sağlayıcı yedeklemesi ve yerel ağ/Captive Portal muafiyeti).
- **Görsel Seçili Uygulamalar ve 8 sitelik Hızlı Test:** **Ayarlar → Seçili uygulamalar** ekranında açık uygulamaları simgeleri ve anlık aramayla seçebilir, Bağlantı Testi içinde paralel 4 aşamalı **8 sitelik Hızlı Test** çalıştırıp raporu tek tıkla kopyalayabilirsiniz.
- **Sürücüsüz Sistem Proxy Modu (Windows ARM64 ve yönetici izinsiz PC'ler):** WinDivert sürücüsü ve yönetici izni gerektirmeyen isteğe bağlı Sistem Proxy Modu eklendi (Windows ARM64 cihazlarda otomatik etkinleşir).
- **Yeni diller (RU, FA, ES) ve canlı sayaç:** Mevcut İngilizce ve Türkçenin yanına **Rusça (RU)**, **Farsça (FA, RTL)** ve **İspanyolca (ES)** eklendi (toplam 5 dil, varsayılan İngilizce); ana ekrana canlı engellenen izleyici sayacı ve görev çubuğu/bildirim alanına durum rozetli simgeler eklendi.
- **Bağımsız Android sürümü (`DevronDPI.apk`, root'suz Android 10+):** Cihaz içi yerel `VpnService` + DPI proxy, 4G/5G IPv6 `AAAA` sızıntı engeli, görsel uygulama seçici, önbellekli Tercih Edilen DNS, İzleyici & reklam koruması, paralel 4 aşamalı Bağlantı Testi ve 8 sitelik toplu test, Hızlı Ayarlar kutucuğu, açılışta başlatma, 5 dil, Koyu/Açık Material 3 tema ve ortak RSA-2048 imzalı kurallarla imzalı Android sürümü yayınlandı.

**Düzeltmeler**
- Windows 11 çift gölge kenarlığı, Koyu/Açık tema geçişindeki kare atlaması ve kart kenarı taşması, uyarı şeridinin bağlantı düğmesini örtmesi ve ayar değiştirirken yanlış kopma bildirimi/sayaç sıfırlanması giderildi.
- Android 14/15 ön plan servisi başlangıç kenar durumları, parçalı TLS ClientHello birleştirme, soket yarım kapatma, Türkçe dil ayarında büyük `I` alan adı bozulması ve kayıt temizleme/kopyalama sorunları düzeltildi.

## 1.3 — 2026-11-27

### English
**What's new**
- **Visual 4-stage Connection X-Ray & per-site rules:** **Diagnose connection** now shows live timings for `DNS → TCP → TLS SNI → 24 KB Flow`. When a specific site fails to load, DevronDPI tests alternatives in the background and offers **Apply Working Rule** or **Add to Exempt List** only after verifying that all 4 stages succeed.
- **Game & anti-cheat exemptions + Custom exempt list:** Popular game launchers and anti-cheat services (Riot/Vanguard, Steam, Battle.net, EasyAntiCheat, BattlEye, FACEIT, Epic, EA, Ubisoft, Rockstar) are automatically passed through untouched. You can also add your own domains (banking, corporate portals) via **Exempt sites** in the notification area menu.
- **Tracker & ad shield (optional, 0 ms):** Enable **Tracker & ad shield** from the notification area menu to block known advertising, tracking and telemetry domains locally with zero latency — works in browsers even with DoH enabled, without decrypting HTTPS or installing certificates.
- **Digitally signed rule updates (`rules.json`):** Optional RSA-2048 verified updates from GitHub keep exemptions, tracker lists and site rules up to date without needing a new app release, with seamless offline fallback.
- **Redesigned Logs & smoother UI:** Sliding filter tabs (*All / Warn / Error / Details*), 3 live counters (*Protected Flows*, *Blocked Resets*, *DNS & Bridge*), instant search filtering, a cleaner *Details* view, and fluid transitions across views, themes, language, menus and scrolling.
- **Windows integration & stability:** Live Windows Dark/Light theme sync, automatic connection re-check after unlocking Windows, one-click settings backup/restore, USB portable mode (`portable.flag`), connection stability improvements, and clear startup notices on unsupported architectures (ARM64 / 32-bit).

### Türkçe
**Yenilikler**
- **4 aşamalı görsel Bağlantı Testi ve site bazlı kurallar:** **Bağlantıyı tanıla** penceresi artık `DNS → TCP → TLS SNI → 24 KB Akış` aşamalarını canlı sürelerle gösterir. Belirli bir site açılmadığında alternatifleri arka planda dener ve yalnızca tüm aşamalar başarıyla geçildiğinde **Çalışan Kuralı Uygula** veya **Muafiyet Listesine Ekle** seçeneğini sunar.
- **Oyun ve anti-cheat muafiyeti + Özel muafiyet listesi:** Popüler oyun başlatıcıları ve anti-cheat servisleri (Riot/Vanguard, Steam, Battle.net, EasyAntiCheat, BattlEye, FACEIT, Epic, EA, Ubisoft, Rockstar) otomatik olarak doğrudan geçirilir. Bildirim alanı menüsündeki **Muafiyet listesi** ile banka veya kurumsal portallarınızı da ekleyebilirsiniz.
- **İzleyici & reklam koruması (isteğe bağlı, 0 ms):** Bildirim alanı menüsünden açılabilen bu özellik, bilinen reklam, izleme ve telemetri alan adlarını HTTPS şifresini kırmadan ve sertifika kurmadan yerel olarak engeller; tarayıcıda DoH açıkken bile çalışır.
- **Dijital imzalı kural güncellemeleri (`rules.json`):** GitHub üzerinden RSA-2048 imzasıyla doğrulanan hafif güncellemeler; yeni sürüm kurmaya gerek kalmadan muafiyet, izleyici ve site kurallarını güncel tutar, çevrim dışı durumda yerleşik kurallarla kesintisiz çalışır.
- **Yenilenen Kayıtlar ekranı ve akıcı arayüz:** Kayan filtre sekmeleri (*Tümü / Uyarı / Hata / Ayrıntı*), 3 canlı sayaç (*Korunan Akış*, *Önlenen Kesinti*, *DNS & Köprü*), anlık arama, daha sade *Ayrıntı* görünümü ve ekran, tema, dil, menü ile kaydırmada akıcı geçişler eklendi.
- **Windows uyumu ve kararlılık:** Canlı Windows Koyu/Açık tema takibi, kilit ekranından dönüşte otomatik bağlantı kontrolü, tek tıkla ayar yedekleme/geri yükleme, taşınabilir USB kipi (`portable.flag`), bağlantı kararlılığı iyileştirmeleri ve desteklenmeyen sistemlerde (ARM64 / 32-bit) açılış bilgilendirmesi eklendi.

## 1.2 — 2026-11-26

### English
**What's new**
- **Anycast access bridge:** when well-known provider IPs such as `1.1.1.1`, `9.9.9.9`, `208.67.222.222`, `8.8.8.8` or `94.140.14.14` are directly blocked on your network, traffic is routed to a certificate-verified alternative Anycast IP of the same provider so both their sites and browser DoH keep working.
- **Single-address diagnostics and stream check:** **Diagnose connection** in the notification area menu now lets you test any specific domain or IP address, and detects deep-DPI blocks that freeze data transfer right after TLS connection setup.
- **Stronger packet engine:** improved connection handling and fallback, Auto-TTL support for `TTL=255` network gear, verified `TCP 53` DNS fallback for large responses, and broader port coverage for Discord voice.
- **Global public & academic domain exemption:** government and university domains worldwide (`.gov`, `.edu`, `.mil`, `.int`, `.europa.eu`, `.gov.tr`, `.edu.tr`, `.gov.uk`, `.ac.uk`, `.gouv.fr`, `.gob.es`, etc.) are passed through without splitting packets.
- **More complete logs and clearer UI copy:** **Copy logs** now includes the active method summary, live packet counters and recent lines from `devron-engine.log`; rewrote the Info & Privacy screen and notification texts in clearer language.
- **LGPLv3 external driver override:** added support for placing a custom compatible 64-bit `WinDivert.dll` and `WinDivert64.sys` pair in the admin-protected `C:\Program Files\DevronDPI\WinDivert\` folder.

**Fixes**
- Fixed automatic analysis stopping early before trying `OpenDNS`, `AdGuard` and `Quad9` when the first DNS server returned an unreachable address; bogus local DNS answers are now reported as DNS tampering rather than an IP block.
- Fixed protection staying off after waking from sleep or switching Wi-Fi when the adapter takes a few extra seconds to come online.
- Connection probes now negotiate the OS default `TLS 1.3 / 1.2` instead of forcing `TLS 1.2`.
- Fixed the filter tabs on the Logs screen (*All / Warnings / Errors / Details*), the shortcut preview box (plus in-use conflict warning) in the hotkey dialog and notification area menu width in English.
- Removed background helper command calls during updates and startup checks that could trigger heuristic antivirus false positives.

### Türkçe
**Yenilikler**
- **Anycast yedeği:** Ağınızda `1.1.1.1`, `9.9.9.9`, `208.67.222.222`, `8.8.8.8` veya `94.140.14.14` gibi bilinen sağlayıcı IP adresleri doğrudan engelliyse bağlantı, aynı sağlayıcıya ait sertifika doğrulamalı alternatif Anycast IP adresine yönlendirilir. Böylece hem bu siteler hem de tarayıcı içi şifreli DNS (DoH) çalışmaya devam eder.
- **Özel adres tanılama ve akış kontrolü:** Bildirim alanı menüsündeki **Bağlantıyı tanıla** penceresinden artık istediğiniz bir alan adını veya IP adresini tek başına test edebilirsiniz. Tanılama, TLS bağlantısı kurulduktan hemen sonra veri akışını donduran derin DPI engellerini de tespit eder.
- **Güçlendirilmiş paket motoru:** Bağlantı işleme ve yedek yöntem iyileştirmeleri, `TTL=255` ağ donanımları için Auto-TTL desteği, büyük yanıtlar için doğrulanan `TCP 53` DNS yedeği ve tüm Discord ses portlarını kapsayan genişletilmiş ses düzeltmesi eklendi.
- **Küresel kamu ve akademik alan adı muafiyeti:** `.gov`, `.edu`, `.mil`, `.int`, `.europa.eu` ve ülke bazlı kamu/üniversite uzantılarının (`.gov.tr`, `.edu.tr`, `.gov.uk`, `.ac.uk`, `.gouv.fr`, `.gob.es` vb.) paketleri bölünmeden doğrudan geçirilir.
- **Daha eksiksiz kayıtlar ve sadeleştirilen arayüz metinleri:** **Kayıtları kopyala** çıktısına etkin yöntem özeti, canlı paket sayaçları ve varsa `devron-engine.log` dosyasının son satırları eklendi; Bilgi ve Gizlilik ekranı ile bildirim metinleri yeniden düzenlendi.
- **LGPLv3 harici sürücü desteği:** Kendi uyumlu 64-bit `WinDivert.dll` ve `WinDivert64.sys` sürücüsünü kullanmak isteyenler için yönetici korumalı `C:\Program Files\DevronDPI\WinDivert\` klasörü desteği eklendi.

**Düzeltmeler**
- İlk DNS sunucusu sahte veya erişilemeyen bir IP adresi döndürdüğünde analizin yedek DNS yöntemlerine (`OpenDNS`, `AdGuard`, `Quad9`) geçmeden erken durması düzeltildi; sahte yerel DNS yanıtları artık IP engeli yerine DNS müdahalesi olarak algılanıyor.
- Bilgisayar uykudan uyandığında veya kablosuz ağlar arasında geçiş yapılırken internet birkaç saniye gecikirse korumanın kendi kendini kalıcı olarak kapatması giderildi.
- Bağlantı testlerinin yalnızca `TLS 1.2` yerine işletim sisteminin güncel `TLS 1.3 / 1.2` ayarını kullanması sağlandı.
- Kayıtlar ekranındaki üst filtre sekmelerinde (*Tümü / Uyarılar / Hatalar / Ayrıntılar*), kısayol atama penceresindeki değer kutusu (ve kullanımda olan kısayol uyarısı) ile bildirim alanı menü genişliği düzeltildi.
- Otomatik güncelleme ve başlangıç kontrollerinde antivirüs yazılımlarının yanlış alarm vermesine yol açabilen yardımcı komut satırı çağrıları kaldırıldı.

## 1.1 — 2026-11-26

### English
**What's new**
- Quad9 fallback DNS profile: if Yandex, OpenDNS and AdGuard do not answer, the automatic analysis moves on to Quad9 (9.9.9.9).
- Correct layout on different display scales: the window no longer breaks on setups such as a 125% laptop panel next to a 100% 2K monitor; dragging it between monitors rebuilds the layout for the new scale.
- With "Run at startup" on, pressing CONNECT no longer asks for administrator permission.
- More robust error logging: a crash of the elevated engine process is written to `devron-engine.log`; an unexpected error in the window shows a warning banner.

**Fixes**
- The tail of the `ğ` in "Bağlı değil" was cut off.
- The "Copy logs" button caption was cut off at 100% scale.
- A faulty packet stream could flood the log file; logs are now written in the background.
- The version number now has two parts.

### Türkçe
**Yenilikler**
- Quad9 yedek DNS yöntemi: Yandex, OpenDNS ve AdGuard yanıt vermezse otomatik analiz Quad9 (`9.9.9.9`) sunucusuna geçer.
- Farklı ekran ölçeklerinde düzgün görünüm: dizüstü bilgisayar ekranı (%125) ile harici 2K ekran (%100) gibi kurulumlarda pencere bozulmuyor; monitörler arası sürüklemede düzen yeni ölçeğe göre yeniden kuruluyor.
- "Başlangıçta çalıştır" açıkken **BAĞLAN** düğmesine basıldığında yönetici izni sorulmaz.
- Daha sağlam hata kaydı: yönetici motor işleminin çökmesi `devron-engine.log` dosyasına yazılır; arayüzde beklenmedik hata olursa uyarı şeridi çıkar.

**Düzeltmeler**
- "Bağlı değil" yazısında `ğ` harfinin kuyruğunun kesilmesi giderildi.
- %100 ölçekte "Kayıtları kopyala" düğmesindeki metnin kesilmesi giderildi.
- Bozuk paket akışında kayıt dosyasının şişmesi önlendi; kayıtlar artık arka planda yazılıyor.
- Sürüm numarası iki haneli yapıldı.

## 1.0 — 2026-11-26

Initial release. / İlk yayın.
