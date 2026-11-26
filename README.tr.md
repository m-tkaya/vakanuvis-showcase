# VAKANÜVİS — Dijital Tarih Müzesi & Medeniyetler Koleksiyonu

[![Canlı Site](https://img.shields.io/badge/Canlı%20Site-vakanuvis.tr-d4af37?style=flat-square&logo=googlechrome&logoColor=white)](https://vakanuvis.tr)
[![Durum](https://img.shields.io/badge/Durum-Kapalı%20Kaynak%20Vitrin-334155?style=flat-square)](#kapalı-kaynak-notu)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

---

## Genel Bakış

**VAKANÜVİS**, **[vakanuvis.tr](https://vakanuvis.tr)** adresinde yayında olan; dünya medeniyetlerini yüzeysel ansiklopedi özetleri yerine akademik derinlik ve dijital müze estetiğiyle sunan tam yığın (full-stack) bir Türkçe tarih platformudur. Her devlet, hükümdar, muharebe, antlaşma ve mimari eser; akademik kaynakçaları, tarihî sınır haritaları ve etkileşimli kitap okuma deneyimiyle normalize edilmiş bir ilişkisel bilgi grafiği içinde kurgulanmıştır.

> Bu depo **herkese açık mimari ve ürün vitrinidir**. Kaynak kodlar, veri setleri ve içerik üretim araçları gizlilik amacıyla private repoda tutulmaktadır.

---

## Kapsam Özeti

| Koleksiyon Alanı | Kürasyonu Yapılmış Veri |
|---|---|
| Tarihî Devletler & İmparatorluklar | **1.100** medeniyet ve hanedan |
| Tarihî Şahsiyetler & Hükümdarlar | **28.637** biyografi ve dosya |
| Savaşlar & Muharebeler | **11.472** kayıtlı çatışma |
| Mimari Başyapıtlar | **9.096** eser ve anıt |
| Küratöryel Yayınlar & Makaleler | **6.494** yapılandırılmış metin |
| Antlaşmalar, Vakalar & Belgeler | **5.242** antlaşma · **4.303** iç vaka · **4.051** birincil belge |
| Evrensel FTS5 Arama İndeksi | **33** ilişkisel SQLite tablosu üzerinde **56.799** indekslenmiş kayıt |

---

## Temel Özellikler

- **6.500 Yıllık Kartografik Zaman Makinesi & Tarihî Sınır Haritası:** Leaflet.js tabanlı çağ/dönem GeoJSON sınır katmanları, 6 medeniyet havzası filtresi, etkileşimli zaman sürgüsü ve tematik sergiler.
- **Derin Şahsiyet & Devlet Dosyaları ve Muharebe Ayrımı:** Uzun soluklu monografiler, saltanat dönemleri, devlet erkânı/âlimler/mimarlar, ordu sistemi, saray hayatı, ekonomi-toplum, antlaşmalar, iç vakalar, birincil belgeler ve akademik kaynakça sekmeleri. Şahsiyet dosyalarında **bizzat komuta edilen muharebeler** ile **saltanat dönemindeki diğer cepheler** net biçimde ayrılır; zafer / mağlubiyet / sonuçsuz / berabere durumları doğru sınıflandırılır ve yaşam aralığı dışı anakronizmler süzülür.
- **Etkileşimli Kitap Okuyucu & Sessiz Okuma Rehberi:** Masaüstünde çift sayfa açılımlı, mobilde kaydırılabilir tek sayfa kitap okuyucu; ayarlanabilir serif tipografi, koyu/sepya/açık müze temaları ve dikkati dağıtmayan ayarlanabilir hızda (WPM) sessiz sarı okuma rehberi.
- **Sıfır RAM Tüketimli Evrensel FTS5 Arama:** 56.799 devlet, şahsiyet, muharebe, mimari eser ve yayında veriyi belleğe yüklemeden milisaniyeler içinde tam metin arama.
- **Medeniyet Karşılaştırma & Çağdaşlar Gezgini:** Devletleri yan yana karşılaştırma ekranı (`/karsilastir`) ve aynı çağda yaşamış liderleri/medeniyetleri keşfetme modülü.
- **Bağlamsal Tarih Sözlüğü & Bilgi Testi:** Günlük Türkçe kelimelerde yanlış tetiklenmeyi engelleyen sınır/kök kontrollü 436 terimlik tarih sözlüğü ve 303 etkileşimli bilgi testi sorusu.

---

## Çevrimdışı Yapay Zekâ & Medya Kürasyon Hattı

Canlı sunucuda gecikme ve çalışma zamanı API maliyeti yaratmadan on binlerce varlığı tutarlı biçimde zenginleştirmek için tasarlanmıştır:

- **Çok Aşamalı Kürasyon ve İlişkisel Onarım Hattı:** **OpenAI `gpt-4o-mini`** destekli çevrimdışı monografi üretimini; deterministik hükümdar/komutan eşleştirme, kaynakça normalize etme ve yaşam aralığı / anakronizm doğrulama aşamalarıyla birleştirir.
- **Wikimedia Commons & Wikidata Entegrasyonu:** Mimari fotoğraf ve portreleri otomatik çeker; bayrak, harita ve SVG yer tutucuları eler ve vitrin portrelerini yüz odaklı kadraj kalibrasyonuyla sunar.

---

## Mühendislik & Performans Öne Çıkanları

- **Ultra Hafif Çalışma Zamanı (~50 MB Canlı RAM):** Üretimde yalnızca `Flask`, `Werkzeug` ve `Gunicorn` kullanır. Konteyner açılışında (`start.py`) salt-okunur SQLite arşivi özel S3 uyumlu depodan kalıcı `/data` hacmine çekilir, açılış API uçları önceden sıkıştırılmış (`.json.gz`) statik anlık görüntüler olarak diske yazılır, işletim sistemi sayfa önbelleği `posix_fadvise` ile serbest bırakılır ve `MALLOC_ARENA_MAX=2` uygulanır.
- **SPA Rotaları İçin Dinamik Sunucu Taraflı SEO:** `/devlet/<id>`, `/sahsiyet/<id>`, `/eser/<id>`, `/muharebe/<id>`, `/mimari` ve `/karsilastir` yolları için dinamik başlık, meta açıklama, JSON-LD yapısal veri, canonical URL, Open Graph ve `sitemap.xml` üretimi.
- **Yerel (Self-Hosted) Varlıklar & GPU Katman Optimizasyonu:** Fontlar, ikonlar ve Tailwind çıktısı yerel olarak sunulur; kart hover zoom geçişleri Chromium alt kenar kırpmasını önleyen `overflow: clip`, `contain: paint` ve `will-change: transform` kurallarıyla çalışır.
- **Güvenlik & Cloudflare Uç Önbellekleme:** Sıkı Content Security Policy (CSP) başlıkları, `no-referrer` politikası, canonical alan adı yönlendirmesi, root olmayan konteyner (`appuser`) ve Cloudflare ETag / `s-maxage` önbellekleme.
- **Canlı Dağıtım:** Railway üzerinde kalıcı disk hacmi ve `/health` kontrolleriyle izlenen Docker + çok iş parçacıklı Gunicorn kurulumu.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Client["Kullanıcı Tarayıcısı (SPA, Leaflet.js Tarihî Sınır Haritası, Kitap Okuyucu & Okuma Rehberi)"]
    Edge["Cloudflare Uç Ağı (TLS, CDN & API Önbelleği)"]
    Server["Flask ve Gunicorn Sunucusu (Dinamik SSR SEO, FTS5 Arama, Ön-Sıkıştırılmış Anlık Görüntüler)"]
    Database["Salt-Okunur SQLite + FTS5 Arşivi (33 Tablo · 56.799 İndeksli Kayıt · /data Hacmi)"]
    Factory["Çevrimdışı Kürasyon ve İlişkisel Onarım Hattı (gpt-4o-mini, Wikidata, Wikimedia -> S3 Bucket)"]

    Client -->|"HTTPS İstekleri ve Derin Bağlantılar"| Edge
    Edge -->|"Önbellekli / Kaynak İstekleri"| Server
    Server -->|"Sıfır-RAM FTS5 ve İndeksli Sorgular"| Database
    Factory -->|"Sıkıştırılmış DB Anlık Görüntüleri (.db.gz)"| Database
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Backend** | Python 3.11, Flask 3, Werkzeug, Gunicorn |
| **Veritabanı & Arama** | SQLite (33 tablolu ilişkisel şema + FTS5 tam metin arama) |
| **Frontend** | Vanilla JavaScript, Self-Hosted Tailwind CSS, Leaflet.js (Tarihî GeoJSON), Yerel SVG İkon & Fontlar |
| **Çevrimdışı Kürasyon** | OpenAI `gpt-4o-mini`, Wikimedia Commons & Wikidata API, Python ilişkisel doğrulama betikleri |
| **Altyapı** | Docker (`python:3.11-slim`, non-root), Railway (kalıcı hacim + S3 bucket bootstrap), Cloudflare |

---

## Ekran Görüntüleri & Demo

- **Canlı Platform:** [https://vakanuvis.tr](https://vakanuvis.tr)
- **Teknik İnceleme:** Tarihî sınır haritası, kitap okuma deneyimi ve veritabanı/arama mimarisi teknik görüşmeler sırasında canlı olarak sunulabilir.

---

## Kapalı Kaynak Notu

> **Not:** Bu proje özel içerik kürasyon hatları ve arşiv varlıkları nedeniyle kapalı kaynaktır. Teknik görüşme sırasında **canlı demo ve kod incelemesi (code walkthrough)** yapılabilir.
