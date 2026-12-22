# DevronDPI

**Windows ve Android için tek tıkla DPI aşma aracı.** İnternet servis sağlayıcınızın derin paket denetimiyle (DPI) engellediği web sitelerine, uygulamalara, çevrim içi oyunlara ve sesli sohbet platformlarına VPN kullanmadan, hız ve gecikme (ping) kaybı olmadan erişin.

🌐 [English](README.md) &nbsp;|&nbsp; **Türkçe** &nbsp;·&nbsp; 💻 [Windows](#windows-devrondpiexe) &nbsp;|&nbsp; 📱 [Android](#android-devrondpiapk)

[![Windows](https://img.shields.io/badge/WINDOWS-10%2F11%20x64%20%26%20ARM64-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](../../releases/latest) [![Android](https://img.shields.io/badge/ANDROID-10%2B%20Root'suz-3DDC84?style=for-the-badge&logo=android&logoColor=black)](../../releases/latest) [![Sürüm](https://img.shields.io/github/v/release/RRaynorr/DevronDPI?style=for-the-badge&logo=github&label=S%C3%9CR%C3%9CM&color=10B981)](../../releases/latest) [![İndirme](https://img.shields.io/github/downloads/RRaynorr/DevronDPI/total?style=for-the-badge&label=%C4%B0ND%C4%B0RME&color=E11D48)](../../releases)

[![Kaspersky OpenTIP (Windows)](https://img.shields.io/badge/Kaspersky-OpenTIP_Analizi_%28Windows%29-009982?style=for-the-badge)](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload) [![Kaspersky OpenTIP (Android)](https://img.shields.io/badge/Kaspersky-OpenTIP_Analizi_%28Android%29-009982?style=for-the-badge)](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload)

**[⬇ Son sürümü indir (Windows `.exe` ve Android `.apk`)](../../releases/latest)**

> [!NOTE]
> **Güvenlik ve Kaspersky Analizi (Windows v1.5 ve Android)**
>
> Güncel `DevronDPI.exe` SHA-256: `b40f5fe4f2aca574c12e961f29636ba05aff998fdd934ad9324c5ea7ca04af28` — [Kaspersky OpenTIP üzerinde görüntüle](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload).  
> Güncel `DevronDPI.apk` SHA-256: `8b8a48bc5525a509296787e212960492288e23830f5eaa52e30a200c07280eed` — [Kaspersky OpenTIP üzerinde görüntüle](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload).  
> Dosya dijital imzasız olduğu ve Microsoft imzalı `WinDivert` sürücüsünü barındırdığı için bazı tarayıcılar sezgisel veya `RiskTool` uyarıları (yanlış alarm) gösterebilir. Kaspersky zararlı yazılım analisti Anastasiya Makarova, incelemeye gönderilen önceki v1.5 sürümünün meşru olduğunu ve zararlı olarak tanımlanmadığını yazılı olarak teyit etti; `not-a-virus:HEUR:RiskTool.Multi.WinDivert.gen` uyarısı WinDivert'in paket işleme yeteneğinden dolayı görünmeye devam edebilir.

---

## Windows (`DevronDPI.exe`)

Kurulum gerektirmez — `DevronDPI.exe` dosyasını çalıştırın ve **BAĞLAN** düğmesine basın. **Windows 10/11 x64** ve **Windows ARM64** üzerinde çalışır.

| Bağlı | Kayıtlar ve Canlı Sayaçlar | Açık Tema |
|:---:|:---:|:---:|
| <img src="docs/baglandi.png" width="250" alt="Windows bağlı ekranı"> | <img src="docs/kayitlar.png" width="250" alt="Windows Kayıtlar ekranı"> | <img src="docs/acik-tema.png" width="250" alt="Windows Açık tema"> |

<details>
<summary><b>Uygulama içi Ayarlar ekran görüntüsünü göster</b></summary>
<p align="center"><img src="docs/ayarlar.png" width="320" alt="Windows uygulama içi Ayarlar ekranı"></p>
</details>

### Öne çıkan özellikler (Windows)

- **Ayar istemez, ağları hatırlar.** Ağınızı test eder, çalışan yöntemi bulur ve her ağ için ayrı kaydeder (ev ağı, mobil erişim noktası vb.). Sonraki bağlantılar daha hızlı kurulur.
- **VPN değildir.** Trafik başka bir sunucudan geçmez; gecikme süresi (ping) ve hız değişmez.
- **"Bağlı" gerçekten bağlı demektir.** Engelli test siteleriyle güvenli bağlantı doğrulanmadan yeşil yanmaz.
- **Uygulama içi Ayarlar ve sadeleştirilmiş bildirim alanı menüsü.** Tüm tercihler ana penceredeki **Ayarlar** ekranı ve kayan alt sayfalarda toplanır; bildirim alanı menüsü 5 temel eylemle sadeleşir.
- **Şifreli DNS (DoH) ve Tercih Edilen DNS.** **Otomatik, Yandex, OpenDNS, AdGuard, Quad9 veya Cloudflare** seçebilir, isteğe bağlı **Şifreli DNS (DoH)** ve Katı DoH (fail-closed) kipiyle sistem DNS sorgularını HTTPS üzerinden şifreli iletebilirsiniz (otomatik yedekleme, IPv6 TCP:53 desteği ve yerel ağ/Captive Portal muafiyetiyle).
- **Anycast yedeği.** Doğrudan engelli sağlayıcı IP adreslerini (`1.1.1.1`, `9.9.9.9` vb.) aynı sağlayıcıya ait sertifika doğrulamalı alternatif Anycast IP adresine yönlendirir.
- **Sürücüsüz Sistem Proxy Modu (ARM64 ve yönetici izinsiz PC'ler).** WinDivert sürücüsü ve yönetici izni gerekmeden yerel loopback proxy üzerinden çalışır (Windows ARM64 cihazlarda otomatik etkinleşir).
- **Görsel Seçili Uygulamalar (Sadece seçilenler / Seçilenler hariç).** **Ayarlar → Seçili uygulamalar** ekranında açık programları simgeleri ve anlık aramayla işaretleyip yalnızca seçilenleri koruyabilir, seçilenleri (ör. bankacılık veya oyun uygulamaları) hariç tutabilir ya da listeyi temizleyerek tüm sistemi koruyabilirsiniz.
- **Site kuralları ve ağ profilleri.** **Ayarlar → Site kuralları ve ağ profilleri** ekranında kayıtlı site kurallarını ve hatırlanan ağları okunaklı adlarla görüp tek tek silebilir veya sıfırlayabilirsiniz.
- **4 aşamalı Bağlantı Testi ve 8 sitelik Hızlı Test.** `1. DNS → 2. TCP → 3. TLS SNI → 4. 24 KB Akış` canlı süreleri, paralel **8 sitelik Hızlı Test** ve doğrulanan **Çalışan Kuralı Uygula** / **Muafiyet Listesine Ekle** aksiyonları.
- **Oyun, anti-cheat, kamu ve özel muafiyet listesi.** `.gov`, `.edu` ve oyun/anti-cheat servislerini (`Riot/Vanguard`, `Steam`, `Battle.net`, `EasyAntiCheat`, `BattlEye`) otomatik doğrudan geçirir; **Ayarlar → Muafiyet listesi** üzerinden kendi alan adlarınızı ekleyebilirsiniz.
- **İzleyici & reklam koruması (isteğe bağlı, 0 ms).** Bilinen reklam, izleme ve telemetri alan adlarını HTTPS şifresini kırmadan ve sertifika kurmadan yerel olarak engeller; ana ekranda canlı sayaç gösterir.
- **Discord sesli sohbet ve otomatik Watchdog kurtarma.** "RTC Bağlanıyor" takılmasını önlemeye yardımcı olur, beklenmedik motor kopmalarında üstel beklemeyle otomatik kurtarma uygular ve Wi-Fi değişimi, uyku veya kilit ekranı dönüşünde bağlantıyı otomatik doğrular.
- **5 dil, canlı tema takibi ve imzalı güncellemeler.** İngilizce (varsayılan), Türkçe, Rusça, Farsça (RTL) ve İspanyolca desteği, canlı Windows Koyu/Açık tema takibi, tek tıkla ayar yedekleme/geri yükleme, `portable.flag` USB kipi ve RSA-2048 imzalı kural (`rules.json`) ile güncelleme bildirimi (`version.json`) doğrulaması.

<details>
<summary><b>Windows kullanımı, bildirim alanı menüsü ve yönetici izni</b></summary>

1. `DevronDPI.exe` dosyasını çalıştırın ve **BAĞLAN** düğmesine basın. Sürücülü modda ilk bağlantıda Windows yönetici izni (UAC) ister — **Evet** diyerek onaylayın (yönetici izni olmadan kullanmak için Ayarlardan **Sistem Proxy Modu**'nu açabilirsiniz).
2. Analiz birkaç saniye sürer; bağlanırken düğmeye tekrar basarak iptal edebilirsiniz.
3. **Arka planda çalış** açıkken kapatma ve küçültme pencereyi bildirim alanına gizler; bağlantı koparsa veya toparlanırsa Windows bildirimi alırsınız.
4. **Başlangıçta çalıştır** seçeneği yönetici iznini bir kez alır, dosyayı `C:\Program Files\DevronDPI\` içine kopyalar ve zamanlanmış görev oluşturur; kapatıldığında ikisi de temizlenir.

<p align="center"><img src="docs/bildirim-menusu.png" width="230" alt="Sadeleştirilmiş 5 satırlı bildirim alanı menüsü"></p>

</details>

---

## Android (`DevronDPI.apk`)

**Android 10+** cihazlar için bağımsız, **root gerektirmeyen** Material 3 uygulaması (`3.57 MB` imzalı APK). Android'in yerel cihaz içi `VpnService` arayüzünü kullanır — **harici VPN değildir**, uzak sunucuya bağlanmaz, hız ve ping kaybı yaşatmaz.

| Koyu Tema (Bağlı) | Açık Tema (Bağlı) |
|:---:|:---:|
| <img src="docs/android-baglandi.png" width="240" alt="Android Koyu tema bağlı ekranı"> | <img src="docs/android-acik.png" width="240" alt="Android Açık tema bağlı ekranı"> |

### Öne çıkan özellikler (Android)

- **Root'suz cihaz içi DPI koruması.** TLS `ClientHello` kayıtlarını ve TCP parçalarını cihaz içinde böler, QUIC (UDP 443) trafiğini düşürerek tarayıcı ve Discord'un TCP TLS kullanmasını sağlar ve çift yığınlı 4G/5G ağlarda IPv6 DPI sızıntısını engeller.
- **Uygulama bazlı koruma (Sadece seçilenler / Seçilenler hariç).** Simgeleri ve arama kutusuyla yalnızca seçilen uygulamaları koruyabilir, seçilenleri hariç tutabilir veya tüm uygulamaları koruyabilirsiniz.
- **Şifreli DNS (DoH) ve Tercih Edilen DNS.** **Otomatik, Yandex, OpenDNS, AdGuard, Quad9 veya Cloudflare** seçin; isteğe bağlı RFC 8484 **Şifreli DNS (DoH)**, standart dışı port yedeği, anlık yerel önbellek ve ağ değişiminde otomatik önbellek yenilemeyle kullanın.
- **İzleyici & reklam koruması.** Tek anahtarla 0 ms yerel reklam/izleyici engeli ve ana ekranda canlı korunan/engellenen sayaçları.
- **4 aşamalı Bağlantı Testi ve paralel 8 sitelik test.** Üst çubuktaki nabız simgesinden istediğiniz siteyi test edin veya paralel 8 sitelik toplu test çalıştırıp raporu tek dokunuşla kopyalayın.
- **Hızlı Ayarlar kutucuğu ve açılışta başlatma.** Bildirim panelinden tek dokunuşla açıp kapatın veya telefon açıldığında otomatik başlatın.
- **5 dil, Koyu/Açık/Sistem teması, Watchdog ve imzalı güncellemeler.** İngilizce, Türkçe, Rusça, Farsça (RTL) ve İspanyolca, Material 3 temalar, canlı kayıt ekranı, otomatik proxy Watchdog kurtarma, yerel ağ DNS çözümü, RSA-2048 imzalı `version.json` güncelleme doğrulaması ve ortak imzalı `rules.json` güncellemeleri.

### Android kurulumu

1. Android 10 veya üzeri cihazınızda [son sürümler](../../releases/latest) sayfasından `DevronDPI.apk` dosyasını indirin.
2. APK dosyasını kurun (Android sorarsa bilinmeyen uygulamalara izin verin).
3. **DevronDPI** uygulamasını açıp **BAĞLAN** düğmesine dokunun ve yerel VPN iznini bir kez onaylayın. İsterseniz bildirim paneline **DevronDPI** Hızlı Ayarlar kutucuğunu ekleyebilirsiniz.

---

## Bilmeniz gerekenler

- **Genel IP engelini aşamaz.** Bir site doğrudan IP adresi düzeyinde engelliyse (desteklenen Anycast sağlayıcıları dışında) hiçbir DPI aracı bu engeli aşamaz, VPN gerekir. DevronDPI bu durumu tespit eder ve açıklar.
- **"Bağlı" durumu her sitenin açılacağı anlamına gelmez;** ağınızda engelli görünen test sitelerine erişilebildiğini gösterir.
- **Şifreli DNS (DoH) isteğe bağlıdır.** Windows ve Android Ayarları'ndan **Şifreli DNS (DoH)** açıldığında DNS sorguları HTTPS üzerinden şifreli gider; kapalıyken seçtiğiniz DNS sunucusuna UDP olarak iletilir (yerel ağ adresleri DoH'tan otomatik muaf tutulur).
- **Şirket ve okul ağlarında** DNS yönlendirmesi nedeniyle yerel ağdaki iç alan adları çözülemeyebilir.
- **QUIC engeli** nedeniyle UDP 443 portunu kullanan bazı VPN uygulamaları etkilenebilir.
- **Android VPN yuvası:** Android aynı anda tek bir `VpnService` çalıştırmaya izin verdiğinden Android'de başka bir VPN uygulamasıyla eş zamanlı çalışamaz.

## Gizlilik

- Veri toplanmaz, telemetri bulunmaz. Windows'ta ayarlar ve kayıtlar (`devron.conf`, `devron.log`, `devron-engine.log`, `rules.cache.json`) yalnızca `%AppData%\DevronDPI` (veya taşınabilir kipte uygulama klasörü) içinde, Android'de ise uygulamanın özel depolama alanında tutulur.
- Bağlantı kontrolleri ve **Bağlantı testi** test edilen adreslerle yalnızca TLS bağlantı kurulumu ve kısa veri akışı doğrulaması yapar. Windows'ta otomatik erişim kontrolleri ayrıca birkaç popüler genel siteye (ör. `discord.com`, `youtube.com`, `x.com`, `wikipedia.org`) bağlanır. Kişisel bir veri gönderilmez; ancak bağlanılan her sitede olduğu gibi karşı sunucu IP adresinizi görür.
- Üçüncü taraflara yalnızca iki bilgi gider: **DNS sorguları** seçtiğiniz sağlayıcıya (Yandex, OpenDNS, AdGuard, Quad9 veya Cloudflare; DoH ile Otomatik kipte yedek olarak Google da kullanılabilir), **güncelleme ve imzalı kural kontrolleri** ise GitHub sunucularına. Bu hizmetlerin kendi gizlilik politikaları geçerlidir.

## Güvenlik

- **Güncellemeler** GitHub üzerinden alınır ve onayınız olmadan kurulmaz. Windows'ta SHA-256 özeti eşleşmezse güncelleme reddedilir. Android uygulaması SHA-256 özetinin biçimini kontrol edip indirme bağlantısını tarayıcıda açar. Kurulum sırasında paket imzasını Android doğrular. Sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakabilirsiniz.
- **İmzalı kural güncellemeleri (`rules.json`)** hem Windows hem Android'de gömülü RSA-2048 açık anahtarıyla doğrulanır; imzasız, kurcalanmış veya sınır dışı hiçbir kural kabul edilmez ve kod/komut çalıştırılamaz.
- **Windows uygulaması henüz dijital imzalı değildir.** Bu nedenle Windows SmartScreen ya da "Yayıncı bilinmiyor" uyarısı görünebilir. Uygulamayı yalnızca [sürümler](../../releases) sayfasından indirin ve SHA-256 özetini sürüm notlarıyla karşılaştırın.
- **Windows’ta WinDivert.** DevronDPI gömülü sürücü dosyalarını `%ProgramFiles%\DevronDPI\WinDivert-<tag>` klasörüne çıkarır. Bu klasör Program Files izinlerini devralır. Ayrı `WinDivert` klasörü, yöneticinin sağladığı alternatif dosyalara ayrılmıştır.
- **Çakışan DPI servisleri.** DevronDPI yalnızca uyarı gösterir. Ayrıntılar için uyarıya tıklayın. Çakışmayı gidermek için listelenen servisleri Windows Hizmetler (`services.msc`) üzerinden durdurun ve ilgili uygulamaları kendi kaldırıcılarıyla kaldırın.
- **Antivirüs yanlış alarmları (false positive).** Windows uygulaması henüz dijital kod imzası taşımadığı ve GoodbyeDPI'ın da kullandığı Microsoft imzalı `WinDivert` ağ sürücüsünü içerdiği için bazı antivirüs programları veya çevrimiçi tarayıcılar dosyayı virüs varmış gibi (`RiskTool.WinDivert`, `Trojan`/`Agent`, `MalwareX-gen`, `Wacatac` vb.) genel sezgisel uyarılarla işaretleyebilir. Bunlar yanlış pozitif uyarılardır; DevronDPI zararlı yazılım değildir ve veri toplamaz ya da dışarı sızdırmaz. Antivirüs sürücüyü engellerse Ayarlar üzerinden **Sistem Proxy Modu**'nu kullanabilirsiniz. Güncel Windows v1.5 çalıştırılabilir dosyasının (`b40f5fe4f2aca574c12e961f29636ba05aff998fdd934ad9324c5ea7ca04af28`) [Kaspersky OpenTIP analizine](https://opentip.kaspersky.com/B40F5FE4F2ACA574C12E961F29636BA05AFF998FDD934AD9324C5EA7CA04AF28/?tab=upload) sayfanın üst kısmından ulaşabilirsiniz. Güncel Android APK dosyasının (SHA-256: `8b8a48bc5525a509296787e212960492288e23830f5eaa52e30a200c07280eed`) [Kaspersky OpenTIP analizine](https://opentip.kaspersky.com/8B8A48BC5525A509296787E212960492288E23830F5EAA52E30A200C07280EED/?tab=upload) de ulaşabilirsiniz.

Güvenlik açığı bildirmek için [SECURITY.md](SECURITY.md) dosyasını inceleyin.

<details>
<summary><b>Nasıl çalışır?</b></summary>

DPI sistemleri bağlandığınız siteyi genellikle TLS `ClientHello` paketindeki SNI alanından tanır. DevronDPI, giden ilk bağlantı paketlerini doğrudan kendi cihazınızda yeniden düzenler:

- **SNI bölme:** `ClientHello` paketi ayrı parçalara bölünür; böylece DPI sistemi alan adını tek parça hâlinde göremez.
- **Otomatik TTL ve akıllı koruma:** Windows sürücülü modda sunucunun `SYN-ACK` yanıtından ölçülen ağ mesafesine göre iletim parametreleri otomatik ayarlanır.
- **DNS yönlendirme ve Şifreli DNS (DoH):** UDP 53 sorguları standart dışı portlu temiz DNS sunucularına (Yandex :1253, OpenDNS :5353, AdGuard :5353) iletilir veya Windows ve Android'de **Şifreli DNS (DoH)** açıkken HTTPS üzerinden şifrelenir.
- **Anycast yedeği:** `1.1.1.1`, `9.9.9.9`, `208.67.222.222`, `8.8.8.8` veya `94.140.14.14` doğrudan engelliyse bağlantı, işletim sisteminin sertifika deposuyla doğrulanan alternatif Anycast IP adresine yönlendirilir.
- **QUIC engeli:** Giden UDP 443 paketleri düşürülür; böylece tarayıcılar ve Discord HTTP/3 yerine TCP üzerinden TLS kullanır.
- **Android cihaz içi tünel:** Android'in yerel `VpnService` arayüzü, `hevtunnel` (`hev-socks5-tunnel`) ve cihaz içi DPI proxy motoru ile harici sunucu ve root gerekmeden çalışır.

Windows sürücülü modda 443 numaralı portta yalnızca ilk bağlantı paketleri kullanıcı moduna alınır. İndirme, video ve oyun trafiği işletim sistemi çekirdeğinde kalır; işlemci kullanımı sıfıra yakındır.

</details>

## Sıkça sorulan sorular

<details>
<summary><b>"Bağlı" yazıyor ama bir site açılmıyor.</b></summary>

**Ayarlar → Bağlantı testi** ekranını (Android'de üstteki nabız simgesini) açıp o sitenin adresini yazın; 4 aşamalı Bağlantı Testi sorunun tam kaynağını gösterir. Windows'ta alternatif yöntem veya muafiyet işe yarıyorsa doğrulanıp tek tıkla uygulanabilir. Doğrudan IP engellerinde VPN gerekir.
</details>

<details>
<summary><b>Discord "RTC Bağlanıyor" aşamasında takılı kalıyor.</b></summary>

DevronDPI bağlıyken bu sorun genellikle düzelir. Ses sunucusunun IP adresi doğrudan engelliyse açılamaz. Bağlı olduğunuzdan ve **Kayıtlar** ekranında hata bulunmadığından emin olun.
</details>

<details>
<summary><b>Şifreli DNS (DoH) "Otomatik" DNS ile nasıl çalışır?</b></summary>

**Tercih edilen DNS** ayarı **Otomatik** iken **Şifreli DNS (DoH)** açıldığında DevronDPI çalışan bir DoH sağlayıcısını otomatik seçer, biri yanıt vermezse diğerine kesintisiz geçer; yerel ağ ve Captive Portal adreslerini ise otomatik muaf tutar.
</details>

<details>
<summary><b>Uygulamayı nasıl kaldırırım?</b></summary>

Windows’ta zamanlanmış görevleri ve korumalı uygulama kopyasını kaldırmak için Ayarlar bölümünde **Başlangıçta çalıştır** seçeneğini kapatın. DevronDPI’dan çıkıp `DevronDPI.exe` dosyasını silin. İsterseniz `%AppData%\DevronDPI` klasörünü ve kalan `%ProgramFiles%\DevronDPI\WinDivert-<tag>` sürücü klasörlerini de silebilirsiniz. Android’de uygulamayı Ayarlar bölümünden kaldırabilirsiniz.
</details>

## Sorun bildirme

[Sorunlar (Issues)](../../issues) sayfasından yeni kayıt açıp şunları ekleyin:

- **Kayıtlar** ekranındaki **Kayıtları kopyala** çıktısı (uygulama sürümü, yöntem özeti, sayaçlar ve motor kayıtları içindedir).
- Platformunuz (Windows veya Android), ne yaptığınız ve neyle karşılaştığınız, mümkünse ekran görüntüsü.

Kayıtlarda test edilen sitelerin adları yer alabilir; paylaşmadan önce gözden geçirin.

## Lisans

Ücretsiz ve kapalı kaynaklıdır; [LICENSE](LICENSE) koşullarıyla dağıtılır. © 2026 RRaynorr

Windows sürümü WinDivert (LGPLv3), Android sürümü `hevtunnel` / `hev-socks5-tunnel` (Apache-2.0 / MIT / BSD-3-Clause) kullanır. Ayrıntılar için [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) dosyasına bakın.
