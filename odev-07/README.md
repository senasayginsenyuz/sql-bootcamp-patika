# Patika SQL Bootcamp — Ödev 7

Patika.dev SQL bootcamp'inin **7. ödevi**. `GROUP BY` ile gruplama ve `HAVING` ile grup bazlı filtreleme.

**Örnek veritabanı:** DVD Rental (Pagila) — `film`, `customer`, `city` tabloları.

## 📌 Kapsanan Konular

- `GROUP BY` ile veriyi gruplama
- `COUNT`, `MAX` toplama fonksiyonları
- `HAVING` ile grup sonuçlarını filtreleme
- `ORDER BY` + `LIMIT`

## 📝 Sorgular

```sql
-- Rating'e göre film sayısı
SELECT rating, COUNT(*) FROM film
GROUP BY rating
ORDER BY rating DESC;

-- 50'den fazla filme sahip değişim maliyetleri
SELECT replacement_cost, COUNT(*) FROM film
GROUP BY replacement_cost
HAVING COUNT(*) > 50;

-- Mağazaya göre müşteri sayısı
SELECT store_id, COUNT(*) FROM customer
GROUP BY store_id;

-- Ülkeye göre şehir istatistiği
SELECT country_id, COUNT(*), MAX(city) FROM city
GROUP BY country_id, city
ORDER BY MAX(city) DESC
LIMIT 1;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
