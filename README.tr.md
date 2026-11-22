# VAKANÜVİS — Dijital Tarih Müzesi & Medeniyetler Koleksiyonu

[![Canlı Site](https://img.shields.io/badge/Canlı%20Site-vakanuvis.tr-d4af37?style=flat-square&logo=googlechrome&logoColor=white)](https://vakanuvis.tr)
[![Durum](https://img.shields.io/badge/Durum-Kapalı%20Kaynak%20Vitrin-334155?style=flat-square)](#kapalı-kaynak-notu)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

---

## Genel Bakış

**VAKANÜVİS**, **[vakanuvis.tr](https://vakanuvis.tr)** adresinde yayında olan; dünya medeniyetlerini yüzeysel ansiklopedi özetleri yerine akademik derinlik ve dijital müze estetiğiyle sunan tam yığın (full-stack) bir Türkçe tarih platformudur. Her devlet, hükümdar, muharebe, antlaşma ve mimari eser; akademik kaynakçaları, tarihî haritaları ve isteğe bağlı sesli anlatımıyla ilişkisel bir bilgi grafiği içinde kurgulanmıştır.

> Bu depo **herkese açık mimari ve ürün vitrinidir**. Kaynak kodlar, veri setleri ve içerik üretim araçları gizlilik amacıyla private repoda tutulmaktadır.

---

## Kapsam Özeti

| Koleksiyon Alanı | Kürasyonu Yapılmış Veri |
|---|---|
| Tarihî Devletler & İmparatorluklar | **230+** medeniyet |
| Tarihî Şahsiyetler & Hükümdarlar | **15.500+** biyografi ve dosya |
| Savaşlar & Muharebeler | **6.390+** kayıtlı çatışma |
| Mimari Başyapıtlar | **3.010+** eser ve anıt |
| Veritabanı Mimarisi | **13** normalize ilişkisel SQLite tablosu |

---

## Temel Özellikler

- **Etkileşimli GeoJSON Dünya Haritası & Medeniyet Atlası:** Leaflet.js tabanlı harita katmanları, dönemlere göre gezinme ağacı ve duyarlı sergi çekmeceleri.
- **Derin Şahsiyet ve Devlet Dosyaları:** Kısa özetlerin ötesinde 5.000+ karakterlik kapsamlı tarih monografileri; hükümdarlık dönemleri, devlet erkânı/âlimler/mimarlar, ordu sistemi, devlet hiyerarşisi, saray hayatı, ekonomi ve toplum yapısı, antlaşmalar, isyanlar, birincil belgeler ve akademik kaynakça sekmeleri.
- **Medeniyet Karşılaştırma & Çağdaşlar Gezgini:** Devletleri yan yana karşılaştırma ekranı (`/karsilastir`) ve aynı çağda yaşamış liderleri/medeniyetleri keşfetme modülü.
- **Tarih Terimleri Sözlüğü, Makaleler & Trivia:** Özel kavram sözlüğü, kaynakçalı tarih makaleleri ve etkileşimli bilgi kartları.
- **Sesli Müze Rehberi (Edge-TTS):** İstek üzerine sesli anlatım üreten ve tekrarlayan sentezi önlemek için disk önbelleği (`.tts_cache`) kullanan ses motoru.
- **Müze Tipografisi & Okuma Ayarları:** Koyu müze teması içinde okuma fontu ve yazı boyutu kişiselleştirmesi.

---

## Çevrimdışı Yapay Zekâ & Medya Kürasyon Hattı

Canlı sunucuda gecikme ve API maliyeti yaratmadan binlerce varlığı tutarlı biçimde zenginleştirmek için tasarlanmıştır:

- **Yapay Zekâ Monografi Fabrikası:** **OpenAI `gpt-4o-mini`** destekli çevrimdışı Python hattı ile 13 tablonun tamamını besleyen yapılandırılmış biyografi, monografi ve kaynakça üretimi.
- **Wikimedia Commons & Wikidata Entegrasyonu:** Mimari eser görsellerini ve portreleri otomatik çeker; bayrak, harita ve SVG yer tutucuları filtreleyerek yalnızca yüksek nitelikli fotoğrafları kataloğa alır.

---

## Mühendislik & Performans Öne Çıkanları

- **SPA Rotaları İçin Dinamik Sunucu Taraflı SEO:** `/devlet/<id>`, `/sahsiyet/<id>`, `/eser/<id>`, `/muharebe/<id>`, `/mimari` ve `/karsilastir` yolları için dinamik başlık, meta açıklama, canonical URL, Open Graph, Twitter Card ve `sitemap.xml` üretimi.
- **Bellek İçi LRU Gzip + ETag API Önbelleği:** Yoğun okuma istekleri önceden sıkıştırılmış (`gzip`) ve ETag doğrulamalı şekilde doğrudan bellekten servis edilir.
- **Düşük Bellekli Konteyner Optimizasyonu:** Boşta kalan SQLite bağlantılarını/belleğini temizleyen periyodik tahliye mekanizması ve `MALLOC_ARENA_MAX=2` ayarı.
- **Güvenlik Sıkılaştırması:** Sıkı Content Security Policy (CSP) başlıkları, `no-referrer` politikası, canonical alan adı yönlendirmesi ve root olmayan kullanıcı (`appuser`) ile konteyner çalıştırma.
- **Canlı Dağıtım:** Railway üzerinde `/health` kontrolleriyle izlenen Docker + çok iş parçacıklı Gunicorn kurulumu.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Client["Kullanıcı Tarayıcısı (SPA, Leaflet.js GeoJSON Harita, Ses Oynatıcı)"]
    Server["Flask ve Gunicorn Sunucusu (Dinamik SEO, LRU Gzip + ETag Önbellek, Edge-TTS)"]
    Database["İlişkisel SQLite Arşivi (13 Tablo: Devlet, Şahsiyet, Muharebe, Eser, Kaynakça)"]
    Factory["Çevrimdışı YZ ve Medya Fabrikası (gpt-4o-mini, Wikidata, Wikimedia Commons)"]

    Client -->|"HTTPS İstekleri ve Derin Bağlantılar"| Server
    Server -->|"Önbellekli JSON, SSR Meta, MP3 Ses"| Client
    Server -->|"Optimize Okuma Sorguları"| Database
    Factory -->|"Yapılandırılmış Monografiler ve Filtreli Medya"| Database
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Backend** | Python 3.11, Flask 3, Werkzeug, Gunicorn |
| **Veritabanı** | SQLite (13 tablolu ilişkisel şema) |
| **Frontend** | Vanilla JavaScript, Tailwind CSS, Leaflet.js (GeoJSON), Lucide Icons |
| **Ses & YZ Kürasyonu** | Edge-TTS (disk önbellekli sesli rehber), OpenAI `gpt-4o-mini` (çevrimdışı fabrika), Wikimedia Commons & Wikidata API |
| **Altyapı** | Docker (`python:3.11-slim`, non-root), Railway |

---

## Ekran Görüntüleri & Demo

- **Canlı Platform:** [https://vakanuvis.tr](https://vakanuvis.tr)
- **Teknik İnceleme:** Uygulama içi harita görünümü, dosya sekmeleri ve sesli rehber deneyimi teknik görüşmeler sırasında canlı olarak sunulabilir. *(Herkese açık görseller hazırlandığında `assets/` klasörüne eklenebilir.)*

---

## Kapalı Kaynak Notu

> **Not:** Bu proje özel içerik kürasyon hatları ve arşiv varlıkları nedeniyle kapalı kaynaktır. Teknik görüşme sırasında **canlı demo ve kod incelemesi (code walkthrough)** yapılabilir.
