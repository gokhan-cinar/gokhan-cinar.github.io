# GitHub Pages sitesi (gokhan-cinar.github.io)

Bu klasörün içeriği `gokhan-cinar.github.io` deposunun köküne kopyalanır.

- `.nojekyll`: GitHub Pages'in `.well-known` klasörünü yayınlaması için gerekli.
- `.well-known/assetlinks.json`: Android App Link doğrulaması. `package_name` ve
  `sha256_cert_fingerprints` uygulamanın paket adı ve imza sertifikasıyla aynı olmalı.
  - Şu an: `com.huzurvakti` + debug anahtarı (geliştirme).
  - Yayından önce: yeni paket adı + Play Console > Uygulama bütünlüğü > Uygulama imzalama
    sayfasındaki "Uygulama imzalama anahtarı sertifikası" SHA-256'sı eklenir.
- `h/index.html`: Davet linkinin açılış sayfası (`/h/?c=KOD`). Uygulama yüklüyse link doğrudan
  uygulamayı açar; değilse bu sayfa "Uygulamada aç" ve "Uygulamayı indir" seçeneklerini gösterir.
- `og.png`: WhatsApp önizleme görseli.
- Gizlilik politikası sayfası (`gizlilik/`) yayın hazırlığında eklenecek.

Paket adı değişince bu dosyalarda `com.huzurvakti` geçen her yer güncellenmeli.
