# Patika SQL Bootcamp — Ödev 6

Patika.dev SQL bootcamp'inin **6. ödevi**. Toplama (aggregate) fonksiyonları ile özet istatistik çıkarma.

**Örnek veritabanı:** DVD Rental (Pagila) — `film` tablosu.

## 📌 Kapsanan Konular

- `AVG`, `COUNT`, `MAX` toplama fonksiyonları
- `COUNT(DISTINCT ...)` ile benzersiz değer sayımı
- `ROUND` ile ondalık yuvarlama
- `WHERE` + `ILIKE` ile filtreleme

## 📝 Sorgular

```sql
-- Ortalama kiralama ücreti (2 ondalık)
SELECT ROUND(AVG(rental_rate), 2) FROM film;

-- 'C' ile başlayan film sayısı
SELECT COUNT(title) FROM film WHERE title ILIKE 'C%';

-- 0.99 ücretli en uzun film
SELECT MAX(length) FROM film WHERE rental_rate = 0.99;

-- 150 dk üstü filmlerde benzersiz değişim maliyeti sayısı
SELECT COUNT(DISTINCT replacement_cost) FROM film WHERE length > 150;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
