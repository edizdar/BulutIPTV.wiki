# Cloudflare Worker ile 7/24 PC Kapalıyken İzleme

Google Fotoğraflar, Yandex Disk, TeraBox ve Telegram videoları birkaç saat sonra süresi dolan geçici linkler verir. Ücretsiz **Cloudflare Workers** (günde 100.000 istek ücretsiz, kredi kartı gerekmez, uyku modu yok) üzerine BulutIPTV Worker'ını kurduğunuzda, **bilgisayarınız kapalıyken bile** TV veya telefonunuz her açışta taze video linkini otomatik alır.

---

## Kurulum Adımları

### Yöntem A — Tek Komutla Kurulum (En Hızlı — Wrangler CLI)
1. `cloudflare-worker/wrangler.toml.example` dosyasını `wrangler.toml` olarak kopyalayın ve `account_id` alanına Cloudflare hesap ID'nizi yazın.
2. Terminalde şu komutları çalıştırın:
   ```bash
   cd cloudflare-worker
   npx wrangler login
   npx wrangler deploy
   ```
3. Tarayıcıda açılan Cloudflare yetkilendirme ekranında **Allow** deyin. Komut sonunda size `https://bulutiptv.<adiniz>.workers.dev` adresini verecektir.

### Yöntem B — Tarayıcıdan Kurulum (CLI Olmadan)
1. [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create → Create Worker** tıklayıp adını `bulutiptv` yapın ve **Deploy** deyin.
2. **Edit Code** ekranını açın, mevcut kodu silip BulutIPTV içindeki **Ayarlar → Worker Kodunu Kopyala** butonundan aldığınız kodu yapıştırın ve **Deploy** deyin.

---

## Test Etme ve BulutIPTV'ye Bağlama
1. Tarayıcıda `https://bulutiptv.<adiniz>.workers.dev/` adresini açın. `{"ok": true, "app": "BulutIPTV Worker"}` yanıtını görmelisiniz.
2. BulutIPTV → **Ayarlar → Cloudflare Worker Adresi** kutusuna bu adresi yapıştırıp **Ayarları Kaydet** butonuna basın.
3. Liste başlığında beliren **`Worker .m3u (7/24)`** butonuna tıklayarak `.m3u` dosyasını indirin ve VLC, TiviMate veya Smart TV'ye atın.

---

## Otomatik Ayar Senkronizasyonu (Tek Tık)
BulutIPTV yerel bilgisayarınızda, Cloudflare Worker ise Cloudflare bulutunda çalıştığı için yerel ayarlarınız otomatik olarak Cloudflare'a gitmez. Bunu tek tıkla otomatikleştirmek için:
1. Cloudflare Panelinden (*My Profile → API Tokens → Create Token → Edit Cloudflare Workers şablonu*) bir **API Token** oluşturun ve **Account ID** bilginizi kopyalayın.
2. BulutIPTV **Ayarlar** sekmesindeki **Cloudflare Account ID** ve **Cloudflare API Token** alanlarını doldurun.
3. **Ayarları Kaydet** veya **Ayarları Worker'a Senkronize Et** dediğiniz anda `TELEGRAM_BOT_TOKEN`, `TERABOX_COOKIE`, `WEBDAV_USERNAME` ve `WEBDAV_PASSWORD` gizli anahtarları Worker'a otomatik yüklenir.

---

## Hangi Servis Worker'da Nasıl Çalışır?

| Video Adresi | Worker'da Çalışır mı? | Gizli Anahtar (Secret) Gerekir mi? |
| :--- | :--- | :--- |
| Google Fotoğraflar / Yandex Disk / Google Drive / Web / Direct | Evet (7/24 PC Kapalı) | Hayır (0 ayar) |
| Telegram (`tg://`) | Evet (7/24 PC Kapalı) | Evet (`TELEGRAM_BOT_TOKEN` — Otomatik Senkronizasyon destekli) |
| TeraBox | Evet (7/24 PC Kapalı) | Evet (`TERABOX_COOKIE` — Otomatik Senkronizasyon destekli) |
| WebDAV (Genel internet adresi) | Evet (7/24 PC Kapalı) | Şifreli ise `WEBDAV_USERNAME` / `WEBDAV_PASSWORD` (ve `WEBDAV_HOST` veya `WORKER_SECRET`) |
| Mega.nz / Ağdaki Cihaz (`\\192.168.x.x`) | Hayır (Yerel Proxy) | Şifreli akış veya ev ağı nedeniyle PC açıkken yerel proxy'den akar |
