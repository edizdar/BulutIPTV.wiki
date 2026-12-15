# BulutIPTV v1.2.0 — Kullanım Rehberi

**BulutIPTV**, bulut depolama servislerindeki (Telegram, Yandex Disk, Google Fotoğraflar, Google Drive, Mega.nz, TeraBox), **WebDAV** sunucularındaki, **ağdaki paylaşılan cihazlardaki (LAN/SMB)** ve **internet sitelerindeki** videoları tek bir merkezde toplayıp canlı **IPTV M3U** oynatma listelerine dönüştüren açık kaynaklı bir uygulamadır.

---

## Kurulumsuz Başlatma (Windows — Node.js Gerekmez)

[GitHub Releases](https://github.com/edizdar/BulutIPTV/releases) sayfasından son sürümü indirin:
1. **Tek Dosya Sürüm (`BulutIPTV.exe`):** İndirip çift tıklayın; tarayıcınız otomatik olarak `http://localhost:8090` adresini açar.
2. **Taşınabilir ZIP Sürüm (`BulutIPTV-Portable-v1.2.0.zip`):** Arşivi bir klasöre çıkarın ve `BulutIPTV.bat` dosyasına çift tıklayın. *(ZIP içinde çevrimdışı `KULLANIM_REHBERI.html` dosyası da bulunur.)*

> **İlk Açılış Uyarıları:**
> - **Windows SmartScreen:** *"Ek bilgi → Yine de çalıştır"* seçin.
> - **Windows Güvenlik Duvarı:** TV ve telefonunuzun bağlanabilmesi için **Özel ağlar (Private networks)** iznini onaylayın.

---

## 3 Farklı M3U Çıktı Modu

| Mod | PC Kapalıyken Çalışır mı? | Link Süresi | Ne Zaman Kullanılır? |
| :--- | :---: | :--- | :--- |
| **`.m3u İndir` / LAN URL** | Hayır (PC açık olmalı) | Asla dolmaz | Ev içinde aynı Wi-Fi'da tüm kaynakları (Mega.nz, LAN/SMB dahil) izlerken. |
| **`PC Bağımsız .m3u`** | Evet | Sağlayıcıya bağlı | Google Drive veya doğrudan MP4/M3U8 linklerini dosyaya kaydedip taşırken. |
| **`Worker .m3u (7/24)`** | **Evet (7/24)** | **Otomatik yenilenir** | Ücretsiz Cloudflare Workers ile PC kapalıyken bile bulut linklerini süresiz izlemek için. |

---

## Rehber Sayfaları
- [[Cloudflare Worker 7/24 Kurulumu|Cloudflare-Worker-7-24]] — Bilgisayar kapalıyken bile süresiz 7/24 yayın
- [[Telegram Bot Kurulumu|Telegram-Bot-Kurulumu]] — `@BotFather`, video gönderme ve seçerek ekleme
- [[Video Adresleri ve Otomatik İçe Aktar|Video-Adresleri-ve-Otomatik-Ice-Aktar]] — Yandex, GPhotos, Drive, Mega, TeraBox, WebDAV, LAN/SMB, Web
- [[Smart TV, Telefon ve VLC Bağlantısı|Smart-TV-VLC-Baglantisi]] — Oynatıcı kurulumu, Docker/Render ve SSS
- [[English Guide|English-Guide]] — Complete English User Manual

---

**Geliştirici:** Erol Dizdar ([https://www.eroldizdar.tr](https://www.eroldizdar.tr)) • **Lisans:** MIT License
