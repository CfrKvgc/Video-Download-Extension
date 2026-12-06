[README.md](https://github.com/user-attachments/files/35947356/README.md)
<div align="center">

<img src="src/icons/icon-128.png" width="96" alt="Hızlı Video İndirici">

# Hızlı Video İndirici

**Tarayıcının içinde çalışan video indirici eklenti — sunucu yok, program kurulumu yok.**

YouTube, X (Twitter), TikTok, Instagram, Facebook ve 1800'den fazla siteden video ve ses indirir.<br>
Video bilgisini tarayıcıda WebAssembly ile çalışan **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** çıkarır.

[![Sürüm](https://img.shields.io/github/v/release/CfrKvgc/Video-Download-Extension?label=s%C3%BCr%C3%BCm)](https://github.com/CfrKvgc/Video-Download-Extension/releases/latest)
[![Lisans: AGPL-3.0](https://img.shields.io/badge/lisans-AGPL--3.0-blue)](LICENSE)
![Chrome 137+](https://img.shields.io/badge/Chrome%20%2F%20Edge%20%2F%20Brave-137%2B-4285F4)

[**⬇ Son sürümü indir**](https://github.com/CfrKvgc/Video-Download-Extension/releases/latest) · [Kurulum](#kurulum) · [Sürüm geçmişi](CHANGELOG.md) · [English](#english)

</div>

<p align="center">
  <img src="docs/screens/popup-youtube-menu.png" width="400" alt="Kalite seçimi">
  &nbsp;
  <img src="docs/screens/overlay.png" width="400" alt="Video üstünde indir düğmesi">
</p>

## Özellikler

- **Tek tıkla indirme:** Video sayfasında simgeye tıklayın; sayfa otomatik analiz edilir, videolar kalite listesiyle kart olarak gelir.
- **Video üstünde "İndir" düğmesi:** Her sitede, fare bir videonun üzerine gelince köşede küçük bir indirme düğmesi çıkar.
- **Kalite ve biçim seçimi:** MP4 / WEBM / MKV, 4K'ya kadar çözünürlük, **MP3 / M4A** ses, altyazılar (SRT), oynatma listeleri.
- **Hızlı:** 8–32 paralel bağlantı, HLS/DASH parçalarının eşzamanlı indirilmesi, yeniden kodlama yapmadan saniyeler içinde birleştirme (WebCodecs).
- **Her siteyle çalışır:** yt-dlp'nin tanımadığı sitelerde videoyu oynatmanız yeterli; HLS/DASH akışları ve video dosyaları ağ trafiğinden yakalanır.
- **Akışlarda doğru video:** X, TikTok, Instagram ve Facebook akışlarında o an oynayan videoyu bulur.
- **Büyük dosyalar sorun değil:** Veriler belleğe değil tarayıcının özel diskine (OPFS) yazılır.
- **Gizlilik:** Her şey bilgisayarınızda çalışır; hiçbir veri üçüncü bir sunucuya gönderilmez.
- Yeniden adlandırma, yıldızlama, indirme geçmişi, yan panel, Türkçe / İngilizce arayüz.

## Kurulum

> Chrome Web Mağazası YouTube indiricilerine izin vermediği için eklenti **paketlenmemiş** olarak kurulur. Bir kerelik, 1 dakikalık bir iştir.

1. [**Releases**](https://github.com/CfrKvgc/Video-Download-Extension/releases/latest) sayfasından `video-indirici.zip` dosyasını indirin.
2. Zip'i kalıcı bir klasöre çıkarın (klasörün içinde `manifest.json` görünmeli). **Klasörü sonradan silmeyin veya taşımayın.**
3. Tarayıcıda eklentiler sayfasını açın:
   - Chrome: `chrome://extensions` · Edge: `edge://extensions` · Brave: `brave://extensions`
4. Sağ üstten **Geliştirici modu**nu açın.
5. **Paketlenmemiş öğe yükle** düğmesine basın ve çıkardığınız klasörü seçin.
6. Yapboz simgesinden eklentiyi araç çubuğuna sabitleyin.

**Gereksinim:** Chrome / Edge / Brave **137 veya üstü** (WebAssembly JSPI desteği için).

**Güncelleme:** Yeni zip'i aynı klasöre çıkarın (eski dosyaların üzerine yazın), sonra eklentiler sayfasında eklentinin ↻ (yeniden yükle) düğmesine basın.

## Kullanım

- **Açılır pencere:** Video sayfasındayken simgeye tıklayın.
  - **Biçim hapı** (ör. `MP4 1080p`): kapsayıcı, kalite, ses ve altyazı seçimi.
  - **İndir ▾**: "Farklı kaydet…", "Sadece ses (MP3)", "Bağlantıyı kopyala", oynatma listesinde "Tüm listeyi indir".
  - ✏️ dosya adını değiştirir (Enter kaydeder, Esc vazgeçer), ⭐ yıldızlar, ✕ kartı kaldırır.
- **Video üstündeki düğme:** **İndir** varsayılan kaliteyle hemen indirir; **▾** paneli açar. Ayarlar → Algılama bölümünden kapatılabilir.
- **Simgedeki sayı**, sayfada yakalanan medya sayısını gösterir.
- Üyelik gerektiren videolar (ör. Instagram) için o sitede oturum açık olmalı ve "Tarayıcı oturumunu kullan" ayarı açık kalmalıdır.

<p align="center">
  <img src="docs/screens/popup-x.png" width="380" alt="X videosu indirildi">
  &nbsp;
  <img src="docs/screens/options.png" width="420" alt="Ayarlar">
</p>

## Sınırlamalar

- DRM korumalı içerik (Netflix, Disney+, Spotify ve Widevine kullanan siteler) **indirilemez**.
- Tarayıcı açıldıktan sonraki ilk analiz, motor yüklenirken birkaç saniye sürer; sonrakiler hızlıdır.
- "Uyumlu MP4" ve MP3 yeniden kodlama gerektirdiği için kopyalamaya göre daha yavaştır.
- Siteler yapılarını sık değiştirir; bir site çalışmazsa lütfen [hata bildirin](https://github.com/CfrKvgc/Video-Download-Extension/issues).

## Yasal uyarı

Bu eklenti yalnızca **indirme hakkınız olan** içerikler içindir: kendi videolarınız, açık lisanslı içerikler veya sahibinin izin verdiği videolar. Telif hakkıyla korunan içeriği izinsiz indirmek ve dağıtmak yasalara ve sitelerin kullanım koşullarına aykırı olabilir; sorumluluk kullanıcıya aittir. Eklenti DRM veya başka bir koruma önlemini aşmaz.

## Kaynaktan derleme

Node.js 22+ gerekir.

```bash
npm install
npm run build      # dist/ klasörünü üretir (Paketlenmemiş öğe yükle ile bu klasörü seçin)
npm run zip        # dist/ + video-indirici.zip
```

**Testler** (Playwright, internet gerekir): `npx playwright install chromium` ile tarayıcıyı kurun ve `test/sample.mp4` olarak kısa bir MP4 dosyası koyun. Ardından `npm test` (uçtan uca), `node test/ui2.mjs` (arayüz) veya `node test/sites.mjs all` (canlı siteler).

**yt-dlp'yi güncellemek:** `yt-dlp-src/` içindeki kaynağı yenileyin, tekerleği derleyin (`python3 -m build --wheel`) ve çıkan dosyayı `vendor/wheels/` içine koyun. `yt_dlp/networking/_fetch.py` dosyasındaki `yt_dlp_fetch_js` yamasını koruyun: eklenti sayfaları `eval` kullanımını yasaklar.

### Proje yapısı

| Yol | Görev |
|---|---|
| `src/sw.js` | Service worker: ağ yakalama, başlık kuralları (DNR), kaydetme, geçmiş, çerezler |
| `src/content.js` | Sayfadaki oynatıcıyı izler, video üstü indir düğmesi |
| `src/offscreen/` | Pyodide + yt-dlp motoru, paralel indirici, HLS ayrıştırıcı, Mediabunny ile birleştirme/dönüştürme |
| `src/sandbox.js` | YouTube JS doğrulamasını ağdan yalıtılmış sandbox'ta çalıştırır |
| `src/ui/` | Açılır pencere / yan panel, ayarlar, geçmiş sayfası |
| `yt-dlp-src/` | Tarayıcıya uyarlanmış (yamalı) yt-dlp kaynağı |
| `vendor/wheels/` | Derlenmiş Python paketleri (yt-dlp, mutagen, pycryptodome, yt-dlp-ejs) |
| `test/` | Range destekli test sunucusu ve Playwright testleri |

## Teşekkürler ve lisans

Bu proje şu açık kaynak projelerin üzerine kuruludur:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — Unlicense
- yt-dlp-wasm (yt-dlp'nin Pyodide/WebAssembly uyarlaması) — AGPL-3.0
- [Pyodide](https://pyodide.org) — MPL-2.0
- [Mediabunny](https://mediabunny.dev) — MPL-2.0
- [esbuild](https://esbuild.github.io), [Playwright](https://playwright.dev) — MIT / Apache-2.0

Hızlı Video İndirici **[GNU Affero General Public License v3.0](LICENSE)** ile lisanslanmıştır. Kodu değiştirip dağıtırsanız (veya bir hizmet olarak sunarsanız) kaynak kodunuzu da aynı lisansla paylaşmanız gerekir.

---

## English

**Hızlı Video İndirici** ("Fast Video Downloader") is a Chromium extension that downloads video and audio from YouTube, X (Twitter), TikTok, Instagram, Facebook and 1800+ other sites — entirely inside your browser. Media info is extracted by **yt-dlp running on WebAssembly** (Pyodide); no server, no native app.

**Features:** one-click analysis with quality list · hover "Download" button on every video · MP4 / WEBM / MKV up to 4K, MP3 / M4A, subtitles, playlists · 8–32 parallel connections and copy-only muxing via WebCodecs · catches HLS/DASH streams on unsupported sites · writes to OPFS, so multi-GB files are fine · nothing leaves your computer · Turkish / English UI.

**Install:** Download `video-indirici.zip` from [Releases](https://github.com/CfrKvgc/Video-Download-Extension/releases/latest) → extract it to a permanent folder → open `chrome://extensions` (or `edge://`, `brave://`) → enable **Developer mode** → **Load unpacked** → select the folder. Requires Chrome / Edge / Brave **137+**. (The Chrome Web Store does not allow YouTube downloaders, so the extension is installed unpacked.)

The UI language can be switched to English with the 🌐 button in the popup.

**Build from source:** `npm install && npm run build` (outputs `dist/`), `npm run zip` for the release archive.

**Disclaimer:** Only download content you have the right to download. The extension does not circumvent DRM. You are responsible for complying with copyright law and each site's terms of service.

**License:** [AGPL-3.0](LICENSE). Built on yt-dlp (Unlicense), yt-dlp-wasm (AGPL-3.0), Pyodide and Mediabunny (MPL-2.0).
