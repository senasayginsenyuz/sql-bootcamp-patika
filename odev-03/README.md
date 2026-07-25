# Patika SQL Bootcamp — Ödev 3

Patika.dev SQL bootcamp'inin **3. ödevi**. `LIKE` / `ILIKE` operatörleri ve joker karakterlerle (`%`, `_`) desen eşleştirme (pattern matching).

**Örnek veritabanı:** DVD Rental (Pagila) — `country` ve `film` tabloları.

## 📌 Kapsanan Konular

- `LIKE` ile desen eşleştirme
- `ILIKE` ile büyük/küçük harf duyarsız eşleştirme (PostgreSQL)
- Joker karakterler: `%` (herhangi karakter dizisi), `_` (tek karakter)
- `AND` ile bileşik koşullar

## 📝 Sorgular

```sql
-- 'A' ile başlayıp 'a' ile biten ülkeler
SELECT * FROM country WHERE country LIKE 'A%a';

-- Sondan ikinci karakteri 'n' olan, en az 6 harfli ülkeler
SELECT country FROM country WHERE country LIKE '_____%n';

-- İçinde en az dört 't' geçen film başlıkları (harf duyarsız)
SELECT title FROM film WHERE title ILIKE '%t%t%t%t%';

-- 'C' ile başlayan, 90 dk üstü, 2.99 kiralama ücretli filmler
SELECT * FROM film
WHERE title LIKE 'C%' AND length > 90 AND rental_rate = 2.99;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
