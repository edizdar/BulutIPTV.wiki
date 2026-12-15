# Telegram Bot Kurulumu ve Video Seçerek Ekleme

Telegram botları kişisel sohbetlerinize erişemez; yalnızca **kendi sohbetine gönderilen** veya **yönetici olduğu kanal/gruptaki** videoları görebilir.

## Adım Adım Kurulum

1. **Bot Oluşturma (`@BotFather`):**
   - Telegram arama kutusuna `@BotFather` yazıp sohbeti açın ve `/newbot` komutunu gönderin.
   - Önce bir görünen ad (ör. *Benim IPTV Botum*), ardından sonunda `bot` geçen bir kullanıcı adı (ör. `benimiptv_bot`) girin.
   - İşlem bitince size `123456789:ABCdef...` biçiminde bir **Bot Token** verir.

2. **Token'ı BulutIPTV'ye Kaydetme:**
   - BulutIPTV → **Ayarlar → Telegram Bot Token** kutusuna bu token'ı yapıştırıp **Ayarları Kaydet** butonuna basın.

3. **Botu Başlatma ve Videoları Gönderme:**
   - Telegram'da `@BotFather`'ın verdiği `t.me/benimiptv_bot` linkine tıklayıp bot sohbetini açın ve **Start (Başlat)** butonuna basın.
   - İzlemek istediğiniz videoları doğrudan bu sohbete gönderin veya başka sohbet/kanallardan bota **İlet (Forward)** yapın.
   - *(Alternatif: Özel bir Telegram kanalı açıp botunuzu kanala **Yönetici** olarak ekleyebilir ve videoları o kanala yükleyebilirsiniz.)*

4. **Videoları Çekme ve Seçerek Ekleme:**
   - BulutIPTV → **Otomatik İçe Aktar → Telegram Bot Video Çekme** bölümünden hedef listenizi seçip **Telegram Videolarını Çek** butonuna basın.
   - Bulunan videolar hemen eklenmez; sayfanın altında **Bulunan Videolar (Seçerek Ekle)** önizleme listesinde onay kutucuklarıyla açılır.
   - İstemediğiniz videoların işaretini kaldırıp **Seçilenleri Listeye Ekle** dediğinizde yalnızca seçtikleriniz listenize eklenir (yinelenen videolar otomatik atlanır).

---

## Önemli Notlar
- **20 MB Sınırı:** Resmi Telegram Bot API sunucusu `20 MB` altındaki videoları doğrudan akıtır. 20 MB üstü (2 GB'a kadar) videolar önizlemede `>20 MB (Local Bot API gerekir)` uyarısıyla görünür; bunlar için kendi Local Telegram Bot API sunucunuzu kurup adresini **Ayarlar → Telegram Bot API Adresi** alanına yazabilirsiniz.
- **24 Saat Penceresi:** Telegram `getUpdates` son 24 saatteki mesajları tutar; daha eski bir videoyu çekmek için bota yeniden iletmeniz yeterlidir.
- **Güvenlik:** Bot Token'ınızı kimseyle paylaşmayın. Cloudflare Worker kullanıyorsanız **Ayarlar** sekmesindeki [[Cloudflare Worker Otomatik Senkronizasyonu|Cloudflare-Worker-7-24]] ile token'ınızı güvenle Worker'a aktarabilirsiniz.
