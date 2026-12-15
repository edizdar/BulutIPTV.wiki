# Smart TV, Telefon ve VLC Bağlantısı

## 1. IPTV Oynatıcılara Bağlama
- **VLC Media Player (PC / Mobil):** *Ortam → Ağ Akışı Aç* (`Ctrl+N`) bölümüne **IPTV Bağlantısı** sekmesindeki LAN M3U adresini yapıştırın veya indirdiğiniz `.m3u` dosyasını açın.
- **TiviMate / OTT Navigator (Android TV):** *Oynatma Listesi Ekle → M3U Oynatma Listesi → URL Girin* (veya indirdiğiniz `.m3u` dosyasını seçin).
- **IPTV Smarters / Smart TV Uygulamaları:** *Load Your Playlist or File/URL → M3U URL* veya dosya yükleme seçeneğini kullanın.

---

## 2. Docker / Render ile Kendi Sunucunuzda Yayınlama
Projede hazır `Dockerfile`, `docker-compose.yml` ve `render.yaml` bulunur. Kendi VPS sunucunuzda 7/24 çalıştırmak için:
```bash
docker compose up -d
```

---

## 3. Yedekleme ve Geri Yükleme
Tüm listeleriniz ve ayarlarınız `data/db.json` dosyasında saklanır. **Ayarlar → Yedek İndir (.json)** ile istediğiniz zaman yedek alabilir, **Yedek Yükle** ile geri yükleyebilirsiniz.

---

## 4. Sorun Giderme (SSS)
- **TV bilgisayara bağlanamıyor:** TV ile bilgisayarın aynı Wi-Fi ağında olduğundan, **IPTV Bağlantısı** sekmesinde fiziksel Wi-Fi/Ethernet IP adresinizin göründüğünden ve Windows Güvenlik Duvarı'nda **Özel ağlar** izninin açık olduğundan emin olun.
- **Ağdaki klasör (`\\192.168.x.x`) açılmıyor:** Windows Dosya Gezgini'nde o ağ paylaşımına en az bir kez bağlanıp erişim izni verdiğinizden emin olun.
- **Google Fotoğraflar siyah ekran veriyor:** v1.2.0 çalıştığından emin olun (eski bir BulutIPTV süreci port `8090`'da açık kalmış olabilir).
- **Port 8090 kullanımda hatası:** Arka planda açık kalan eski BulutIPTV penceresini kapatıp yeniden başlatın.
