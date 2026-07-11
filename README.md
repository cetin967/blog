# Defter — Basit Blog Şablonu

Kod yazmadan üçüncü parti bir platform kullanmadan, saf HTML/CSS ile hazırlanmış bir blog iskeleti.

## Dosya yapısı

```
blog/
├── index.html          → Ana sayfa (yazı listesi)
├── hakkinda.html        → Hakkında sayfası
├── posts/
│   └── ilk-yazi.html    → Örnek bir yazı sayfası
├── css/
│   └── style.css        → Tüm tasarım burada
└── images/
    └── placeholder.jpg  → Örnek görsel
```

## Yeni bir yazı nasıl eklenir?

1. `posts/ilk-yazi.html` dosyasını kopyala, yeni isim ver (örn. `posts/ikinci-yazi.html`).
2. İçindeki başlığı, tarihi ve metni değiştir.
3. Görsel eklemek istersen resmi `images/` klasörüne koy ve şu satırı kullan:
   ```html
   <figure>
     <img src="../images/dosya-adi.jpg" alt="Açıklama" />
     <figcaption>Görsel açıklaması</figcaption>
   </figure>
   ```
4. `index.html` içinde en üste yeni bir `<article class="post-row">` bloğu ekleyip
   tarihi, başlığı ve linki yeni yazına göre güncelle (örnekteki ikinci, boş
   bloğu referans alabilirsin).

## Yerelde önizleme

VSCode'da **Live Server** eklentisini kurup `index.html` üzerinde
"Open with Live Server" dersen, dosyayı değiştirdikçe tarayıcıda anlık
güncellenir.

Eklenti olmadan da doğrudan `index.html` dosyasına çift tıklayıp
tarayıcıda açabilirsin.

## Yayınlama (hosting)

Bu site tamamen statik dosyalardan oluşuyor, yani sunucu/veritabanı
gerektirmiyor. Ücretsiz seçenekler:

- **GitHub Pages** — bir GitHub reposuna bu klasörü yükle, Settings →
  Pages kısmından yayınla.
- **Cloudflare Pages** / **Netlify** — GitHub reponu bağlarsın, her
  `git push` sonrası otomatik yayınlanır.

Kendi alan adını (domain) bu servislerin herhangi birine DNS
ayarlarından yönlendirebilirsin.

## Tasarımı özelleştirme

Tüm renkler ve fontlar `css/style.css` dosyasının en üstündeki
`:root` bloğunda tanımlı — oradaki değerleri değiştirerek site
genelinde renk/tipografiyi güncelleyebilirsin.
