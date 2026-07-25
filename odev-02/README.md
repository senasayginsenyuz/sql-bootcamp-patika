# Patika SQL Bootcamp — Ödev 2

Patika.dev SQL bootcamp'inin **2. ödevi**. `BETWEEN`, `IN` ve `AND` operatörleriyle aralık ve liste bazlı filtreleme çalışması.

**Örnek veritabanı:** DVD Rental (Pagila) — `film` ve `actor` tabloları.

## 📌 Kapsanan Konular

- `SELECT` ile kolon / tüm veri seçimi
- `WHERE` ile filtreleme
- `BETWEEN` ile aralık sorgusu (dahil)
- `IN` ile liste eşleştirme
- `AND` ile koşul birleştirme

## 📝 Sorgular

```sql
-- Değişim maliyeti 12.99 - 16.99 arası filmler
SELECT replacement_cost FROM film
WHERE replacement_cost BETWEEN 12.99 AND 16.99;

-- Belirli isimli aktörler
SELECT first_name, last_name FROM actor
WHERE first_name IN ('Penelope', 'Nick', 'Ed');

-- Kiralama ve değişim maliyeti liste eşleştirme
SELECT * FROM film
WHERE rental_rate IN (0.99, 2.99, 4.99)
  AND replacement_cost IN (12.99, 15.99, 28.99);
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
