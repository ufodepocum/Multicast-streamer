# Ufuk Multicast Streamer

Windows x64 için UDP multicast yayın aracı.  IPTV ağlarında geçici yedek yayın açmak, Ucretsiz acik IP TV yayinlarini multicast olarak sisteminizde yayinlayabilirsiniz. Multicast hattını test etmek ve TV'lere duyuru yayını göndermek için kullanılabilir. Arayüz Türkçe ve İngilizcedir.

[Windows x64 ZIP indir / Download](https://github.com/ufodepocum/Multicast-streamer/releases/latest)

## Kullanım

ZIP'i çıkarıp EXE'yi açın. Üst panelden bir kanal seçin, kaynağı ve multicast IP ile UDP portunu girin. **Kanalı Kaydet** ayarları saklar. **Yayınla** seçili kanalı, **Tümünü Başlat** kayıtlı kanalları yayına alır. Windows hizmetini kurmak veya kaldırmak için EXE'yi yönetici olarak çalıştırın.

### Düğme kılavuzu / Button guide

| Düğme / Button | İşlev |
| --- | --- |
| **M3U Listesi Yükle / Import M3U playlist** | URL'den veya yerel M3U/M3U8 dosyasından kanal listesi açar. Hazır Türkiye listelerinde IPTV-org ve Free-TV seçenekleri vardır. |
| **Ekran Seç / Select screen** | Bağlı ekranlardan birini kaynak yapar. Ekran yayını uygulama açıkken çalışır. |
| **JPG Resmi Seç / Choose JPG image** | Bir JPG/JPEG dosyasını sürekli ve sessiz 720p H.264 yayın olarak gönderir. |
| **Hedefleri Yönet / Manage destinations** | Kanal adı, IP, port ve içe aktarma grubunu gösterir. **Bu Listeyi Seç** bir grubu işaretler. Seçili hedefler silinebilir veya M3U olarak aktarılabilir. |
| **Kanalı Kaydet / Save channel** ve **Kanalı Sil / Remove channel** | Seçili kanalın ayarlarını kaydeder veya kanal kaydını silip yerel yayını durdurur. |
| **Yayınla / Start streaming** ve **Durdur / Stop** | Seçili yayını başlatır veya durdurur. |
| **Tümünü Başlat / Start all** ve **Tümünü Durdur / Stop all** | Kanalları topluca başlatır veya durdurur. |
| **Dosya Seç / Browse for media** | MP4, AVI ve MKV gibi yerel videoları seçer. Dosya kendi konumundan okunur. |
| **Kanal Listesi / Channel List** ve **Yayın sesi / Audio track** | Uygun kaynaklarda yayın veya ses parçası seçer. |
| **FFmpeg Seç / Browse for FFmpeg** | Uygun bir FFmpeg EXE'si seçer. İlk kullanımda paketli araçlar hazırlanır. |
| **Eski TV Ayarları / Older TV settings** | Tek yayın modunda eski alıcılara yönelik FFmpeg ayarlarını uygular. |
| **Multicast Test** | IP ve port ile yayını önizler. Ses düzeyi, varsa ses ve altyazı parçaları, kayıt zaman çizelgesi ve tam ekran kontrolleri sunar. |
| **Windows Servisi Oluştur / Create Windows Service** | Kayıtlı yayınları arka planda başlatır ve Windows açılışında otomatik çalıştırır. Yayın listesi değişirse ayarları kaydedip işlemi tekrar uygulayın. |
| **Servisi Kaldır / Remove Service** | Arka plan yayınını durdurur ve hizmeti kaldırır. |
| **Günlüğü Aç / Open Log** | Kaynağın açılması, yayın motoru ve hatalar hakkında günlük gösterir. |

### M3U içe ve dışa aktarma

- **Linki Aç** liste URL'sini, **Dosya Aç** yerel listeyi açar. Hazır listeden **Türkiye (IPTV-org)** veya **Türkiye (Free-TV)** seçildiğinde liste otomatik yüklenir.
- Kanalları işaretleyin veya **Tümünü Seç** düğmesini kullanın. **Yukarı Taşı / Aşağı Taşı** ile sıralamayı değiştirin. Örneğin başlangıç adresi **239.1.1.80** ve UDP portu **1234** ise hedefler sırayla atanır, dolu hedefler atlanır. Eşleştirmeyi kontrol edip **Seçilenleri Kaydet** ile panele ekleyin.
- **Hedefleri Yönet → M3U Dışa Aktar** kanal adlarını, multicast IP'lerini ve portlarını kaydeder. Seçim yoksa tüm kayıtlar aktarılır. VLC biçimi **udp://@239.1.1.80:1234**, IPTV biçimi **udp://239.1.1.80:1234** kullanır.

### Yayın ayarları

Kaynak olarak HLS M3U8, HTTP(S) medya, RTSP, YouTube veya yerel dosya kullanılabilir. **VLC · Akıt** yeniden kodlamadan yayın verir. Üst paneldeki **Kopyala** ve **H.264** seçenekleri, akış kopyalama ve yeniden kodlama profillerini açar. Tek yayın modundaki **FFmpeg · Ayarlanabilir** ile çözünürlük, bit hızı, ses, kodlayıcı ve tampon seçilebilir. Tampon **0 saniye** ise gönderim doğrudan başlar.

### English quick start

Extract the Windows x64 ZIP, select a channel, enter a media source and a multicast IP and port, then save and start streaming. **Import M3U playlist** lets you select and reorder channels before saving automatic destination assignments. **Manage destinations → Export M3U** exports the checked channels, or all saved channels when none are checked. Choose the VLC or IPTV format in the save dialog.

## Örnek ekranlar / Example views

Temsili ekranlarda örnek kanal adları ve IP adresleri kullanılmıştır. / These illustrations use sample channel names and IP addresses.

![Çoklu kanal paneli ve yayın ayarları](docs/examples/yayin-ayarlari.svg)

![M3U içe aktarma ve multicast hedef önizlemesi](docs/examples/m3u-aktarim.svg)

![Multicast hedeflerini yönetme ve M3U dışa aktarma](docs/examples/hedef-yonetimi.svg)

![Multicast Test ve oynatma kontrolleri](docs/examples/multicast-test.svg)

## Paketli araçlar / Bundled tools

VLC, FFmpeg, yt-dlp ve QuickJS-NG pakete dahildir. Üçüncü taraf bildirimleri gömülü araç arşivindedir. / Third-party notices are included in the embedded tools archive.

- [VLC](https://download.videolan.org/pub/videolan/vlc/3.0.23/)
- [FFmpeg](https://ffmpeg.org/)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [QuickJS-NG](https://github.com/quickjs-ng/quickjs)
