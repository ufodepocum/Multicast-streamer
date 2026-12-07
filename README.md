# Ufuk Multicast Streamer

Windows x64 uygulaması. M3U8, doğrudan HTTP(S) medya bağlantılarını ve MP4, AVI, MKV gibi yerel video dosyalarını UDP multicast olarak yayınlar. YouTube bağlantıları için paket içindeki yt-dlp kullanılır. Arayüz Türkçe ve İngilizcedir.

Windows x64 app for streaming M3U8, direct HTTP(S) media links and local video files such as MP4, AVI and MKV over UDP multicast. YouTube URLs are resolved with the bundled yt-dlp. The interface is available in English and Turkish.

[Windows x64 indir / Download](https://github.com/ufodepocum/MulticastYayin/releases)

## Örnek ekranlar / Example views

Üst panelde **Tek yayın** ve 01–16 numaralı kanal yuvaları yer alır. Örneklerde temsili multicast adresleri kullanılmıştır.

The upper panel lists **Single stream** and channel slots 01–16. The examples use sample multicast addresses.

![Çoklu kanal paneli ve yayın ayarları / Multi-channel panel and stream settings](docs/examples/yayin-ayarlari.svg)

![Multicast Test ve oynatma kontrolleri / Multicast Test with playback controls](docs/examples/multicast-test.svg)

## Türkçe

1. EXE’yi yönetici olarak çalıştırın. Kaynak alanına bağlantıyı yapıştırın veya **Dosya Seç** ile yerel videoyu seçin.
2. Hedef multicast IP ve UDP portunu girin. **VLC · Akıt** için VLC ayrıca kurulmaz. **FFmpeg · Ayarlanabilir** kullanacaksanız **FFmpeg Seç** ile kendi FFmpeg EXE’nizi gösterin.
3. **Windows Servisi Oluştur** mevcut ayarları kaydeder, yayını arka planda başlatır ve Windows açılışında arayüzü açmadan otomatik yayın yapar. **Servisi Kaldır** yayını durdurur, hizmeti kaldırır ve kayıtlı ayarları saklar. MP4 gibi yerel dosyalar seçildikleri konumdan okunur. Tampon 0 saniye ise FFmpeg doğrudan gönderir.

## English

1. Run the EXE as administrator. Paste a media URL or choose a local video with **Browse for media**.
2. Enter the multicast IP and UDP port. VLC is bundled. If you select **FFmpeg · Configurable**, use **Browse for FFmpeg** to select your own FFmpeg executable.
3. **Create Windows Service** saves the current settings, starts streaming in the background, and restarts it at Windows startup without opening the app. **Remove Service** stops streaming and removes the service while keeping the saved settings. Local files such as MP4 are read from their selected location. A zero-second FFmpeg buffer sends directly over UDP.

## Included components / İçerilen bileşenler

The EXE contains separate upstream executables. Their notices are included in the embedded archive. / EXE, ayrı çalıştırılan bileşenleri ve lisans bildirimlerini kendi arşivinde içerir.

- [VideoLAN VLC 3.0.23 downloads and corresponding source](https://download.videolan.org/pub/videolan/vlc/3.0.23/)
- [yt-dlp 2026.11.23 binaries, notices and source](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.11.23)
- [QuickJS-NG v0.18.0 binaries and source](https://github.com/quickjs-ng/quickjs/releases/tag/v0.18.0)
