# Patika SQL Bootcamp — Ödev 4

Patika.dev SQL bootcamp'inin **4. ödevi**. `DISTINCT` ile benzersiz değerler ve `COUNT` ile koşullu satır sayımı.

**Örnek veritabanı:** DVD Rental (Pagila) — `film`, `country`, `city` tabloları.

## 📌 Kapsanan Konular

- `DISTINCT` ile benzersiz değerleri getirme
- `COUNT(DISTINCT ...)` ve `COUNT(*)`
- `WHERE` + `LIKE` / `ILIKE` ile desen bazlı filtreleme
- Joker karakterler (`%`, `_`) ve `AND`

## 📝 Sorgular

```sql
-- Benzersiz değişim maliyetleri
SELECT DISTINCT replacement_cost FROM film;

-- Benzersiz değişim maliyeti sayısı
SELECT COUNT(DISTINCT replacement_cost) FROM film;

-- 't' ile başlayan, rating 'G' film sayısı
SELECT COUNT(*) FROM film
WHERE title ILIKE 't%' AND rating = 'G';

-- Tam 5 harfli ülke sayısı
SELECT COUNT(*) FROM country WHERE country LIKE '_____';

-- 'r' ile biten şehir sayısı
SELECT COUNT(*) FROM city WHERE city ILIKE '%r';
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
