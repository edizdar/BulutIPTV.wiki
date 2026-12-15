# Video Adresleri ve Otomatik İçe Aktarma

BulutIPTV'de `+ Video Ekle` penceresindeki **Video Adresi** menüsünden veya **Otomatik İçe Aktar** sekmesinden tüm kaynakları yönetebilirsiniz.

## Desteklenen Video Adresleri

- **Yandex Disk:** Tekil paylaşım linki (`https://disk.yandex.com/i/...`, `yadi.sk/...`) veya herkese açık klasör linki tarama (en fazla 100 video).
- **Google Fotoğraflar:** Paylaşım linki (`https://photos.app.goo.gl/...`) veya paylaşılan albüm tarama. Tarayıcıda siyah ekrana yol açan ham HEVC indirmesi yerine otomatik olarak Range destekli **H.264 MP4** akışı seçilir.
- **Google Drive:** *"Bağlantıya sahip olan herkes → Görüntüleyen"* olarak paylaşılan dosya linkleri. Klasör taramak için **Ayarlar → Google Drive API Key** ekleyin.
- **Mega.nz:** Tekil dosya (`https://mega.nz/file/...`) ve iç içe klasör (`https://mega.nz/folder/...`) tarama. Şifreli akış yerel proxy üzerinden çözülür.
- **TeraBox:** `terabox.com/s/...` veya `1024terabox.com/s/...` linkleri için tarayıcı Geliştirici Araçlarından (F12 → Application → Cookies) aldığınız `ndus` çerezini **Ayarlar** sekmesine girin.
- **WebDAV (NAS / Nextcloud / Yandex):** `webdav://`, `webdavs://`, Nextcloud (`/remote.php/dav/...`), Synology/QNAP NAS ve Yandex WebDAV klasörleri (`PROPFIND` tarama). Kullanıcı adı/şifreyi **Ayarlar → WebDAV** alanına girebilirsiniz.
- **Ağdaki Cihaz / Yerel Dosya (LAN / SMB):** Ev ağınızdaki paylaşılan klasörleri (`\\192.168.1.50\Filmler\film.mp4`) veya diskinizdeki klasörleri (`D:\Videolar`) tarayıp Range (`206`) destekli yayınlayın.
- **İnternet Sitesi (Video Çıkarıcı):** İçinde video oynatıcısı olan bir web sayfasının adresini yapıştırın; BulutIPTV sayfa içindeki `.m3u8`, `.mp4`, `<video>` ve `og:video` akışlarını çıkarır.
- **Toplu URL & `.m3u` İçe Aktarma:** Her satıra bir URL veya `Film Adı | https://...` yazarak ya da mevcut `.m3u` / `.m3u8` dosyanızı yükleyerek toplu ekleme yapın.
