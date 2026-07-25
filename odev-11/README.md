# Patika SQL Bootcamp — Ödev 11

Patika.dev SQL bootcamp'inin **11. ödevi**. Küme işlemleri (set operations) ile iki sorgu sonucunu birleştirme, kesiştirme ve fark alma.

**Örnek veritabanı:** DVD Rental (Pagila) — `actor` ve `customer` tabloları.

## 📌 Kapsanan Konular

- `UNION ALL` — iki sonuç kümesini birleştirme (tekrarlar dahil)
- `INTERSECT ALL` — her iki kümede de bulunan kayıtlar
- `EXCEPT ALL` — ilk kümede olup ikincide olmayan kayıtlar

## 📝 Sorgular

```sql
-- 1. Tüm verileri birleştirme
SELECT first_name FROM actor
UNION ALL
SELECT first_name FROM customer;

-- 2. Kesişen veriler
SELECT first_name FROM actor
INTERSECT ALL
SELECT first_name FROM customer;

-- 3. İlk tabloda olup ikincide olmayan veriler
SELECT first_name FROM actor
EXCEPT ALL
SELECT first_name FROM customer;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
