# Patika SQL Bootcamp — Ödev 5

Patika.dev SQL bootcamp'inin **5. ödevi**. `ORDER BY` ile sıralama, `LIMIT` ve `OFFSET` ile sonuç sayfalama (pagination).

**Örnek veritabanı:** DVD Rental (Pagila) — `film` ve `customer` tabloları.

## 📌 Kapsanan Konular

- `ORDER BY` ile artan (`ASC`) / azalan (`DESC`) sıralama
- `LIMIT` ile satır sayısını sınırlama
- `OFFSET` ile satır atlama (sayfalama)
- `LIKE` ile desen eşleştirme

## 📝 Sorgular

```sql
-- 'n' ile biten en uzun 5 film
SELECT * FROM film
WHERE title LIKE '%n'
ORDER BY length DESC
LIMIT 5;

-- Sayfalama: 6-10. sıradaki filmler
SELECT title, length FROM film
WHERE title LIKE '%n'
ORDER BY length ASC
OFFSET 5 LIMIT 5;

-- 1. mağazadaki müşteriler (soyada göre, ilk 4)
SELECT last_name, store_id FROM customer
WHERE store_id = 1
ORDER BY last_name DESC
LIMIT 4;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
