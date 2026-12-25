# Özel Saraykent Ağız ve Diş Sağlığı Polikliniği

Türkçe, mobil uyumlu, çok sayfalı ve GitHub Pages üzerinde yayımlanabilir statik web sitesi.

## Sayfalar

- `index.html` — ana sayfa, tedavi alanları, klinik yaklaşımı ve Google Haritalar bağlantısı
- `implant.html` — Venüs, NucleOSS ve Medigma implant sistemleri için ayrı bilgilendirme sayfası
- `galeri.html` — kategori ayrımı olmayan tek galeri akışı; fotoğraf seçerek yerel önizleme ve kalıcı ekleme yönergesi
- `randevu.html` — mobil öncelikli WhatsApp iletişim sayfası, ad-soyad-telefon-soru formu ve sıkça sorulan sorular
- `kvkk.html` — web formunun teknik veri akışı açıklaması ve tamamlanması gereken gizlilik taslağı

## Yerel olarak görüntüleme

`index.html` dosyasını tarayıcıda açabilirsiniz. Galeri fotoğrafları ve marka görselleri dahil bazı öğelerin yüklenmesi için internet bağlantısı gerekir.

## GitHub Pages'e yükleme

1. GitHub'da yeni bir repository oluşturun.
2. ZIP içindeki tüm dosya ve klasörleri repository'nin ana dizinine yükleyin. `index.html` doğrudan kök dizinde bulunmalıdır.
3. **Settings → Pages** bölümüne gidin.
4. **Deploy from a branch** seçeneğinde `main` branch ve `/(root)` klasörünü seçin.
5. Kaydedin. GitHub Pages adresiniz birkaç dakika içinde aktif olur.

## İletişim bilgilerini güncelleme

İletişim telefonları `0554 466 03 03` (WhatsApp) ve `0312 543 03 03` (sabit hat) olarak girilmiştir. Değiştirmek gerekirse HTML dosyalarındaki `905544660303` (WhatsApp) ve `+903125430303` (telefon) ifadelerini güncelleyin.

WhatsApp bağlantısı, ziyaretçinin cihazında WhatsApp uygulamasını veya WhatsApp Web'i açar. Form gönderildiğinde ad, soyad, telefon ve soru metni WhatsApp mesajı olarak hazırlanır; ziyaretçi mesajı kontrol edip kendisi gönderir. Bu statik web sitesi form yanıtlarını veri tabanında saklamaz veya kliniğe otomatik göndermez.

## Fotoğraf nasıl eklenir?

### Kolay yol

1. GitHub repository'sinde `assets/gallery/` klasörünü açın. Klasör görünmüyorsa klasör içinde `README.md` dosyası vardır.
2. **Add file → Upload files** seçeneğiyle yeni fotoğraf dosyalarınızı yükleyin.
3. `assets/js/gallery-data.js` dosyasını açın.
4. `window.SARAYKENT_GALLERY` dizisine her fotoğraf için şu biçimde satır ekleyin:

```js
{ src: "assets/gallery/klinik-genel-01.webp", alt: "Kliniğin genel görünümü", caption: "Klinikten bir kare" },
```

5. **Commit changes** ile kaydedin. Galeri fotoğrafları kategori olmadan tek akışta görüntülenir.

Galerideki **Fotoğraf seç / önizle** alanı bilgisayarınızdan seçtiğiniz görselleri sadece bulunduğunuz tarayıcıda geçici olarak gösterir. Dosyaları internete yüklemez. Kalıcı yayınlama için GitHub'a eklemeniz gerekir.

### Logo değiştirme

`assets/images/logo.svg` dosyasını kliniğin onaylı SVG logosuyla değiştirin. Yeni logo dosya adı farklı olacaksa HTML dosyalarında `assets/images/logo.svg` geçen yerleri güncelleyin.

## İmplant markası görselleri ve kaynakları

İmplant sayfasında üç üreticinin herkese açık ürün görselleri uzaktan yüklenir; kaynak siteler dış sitede gösterimi engellerse ilgili görsel yerine marka adı görünür. Ürün bilgileri de üretici sayfalarından özetlenmiştir:

- Venüs / VenüsCon: https://venusimplant.com/venuscon-implant-sistemi/
- NucleOSS: https://www.nucleoss.com/urunler/
- Medigma: https://www.medigma-implants.com/products/

Ürün özellikleri modele göre değişir. Marka sayfası marka üstünlüğü veya kişiye özel tedavi önerisi sunmaz. Yayımdan önce üretici ürün bilgileri güncel katalog ve klinik stok bilgisiyle kontrol edilmelidir.

## Fotoğraf, veri ve yayımlama notları

- Gerçek klinik fotoğrafları henüz eklenmemiştir. Galeri boş başlar; fotoğraflar eklendikçe dolar.
- Google Haritalar işletme bağlantısı kullanılır; Google yorum metni veya puanı kopyalanmaz.
- `kvkk.html` kurumsal aydınlatma metni değildir. Veri sorumlusu unvanı, işleme amaçları, hukuki sebepler, saklama süreleri, alıcılar ve aktarım süreçleri gerçek işleyişe göre tamamlanmadan resmî KVKK metni olarak yayımlanmamalıdır.
- Sağlıkla ilgili hassas bilgi, röntgen, sağlık raporu, kimlik numarası veya hasta fotoğrafını genel soru formuna yazmayın.
- Görsellerin kliniğe ait ve yayımlanma iznine sahip olduğundan emin olun. Hasta görüntüsü veya tedavi öncesi/sonrası görselleri eklemeden önce ilgili mevzuat ve gerekli izinler ayrıca değerlendirilmelidir.
- Sağlık hizmetlerinde tanıtım ve bilgilendirme mevzuatı açısından sayfa yayına alınmadan önce gözden geçirilmelidir.

## Teknik yapı

- HTML, CSS ve sade JavaScript; derleme veya npm kurulumu gerektirmez.
- Duyarlı mobil tasarım, klavye ile erişilebilir odak stilleri ve küçültülmüş hareket tercihi içerir.
- Harici analiz/pixel veya reklam kütüphanesi eklenmemiştir.
