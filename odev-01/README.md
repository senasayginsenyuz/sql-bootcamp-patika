# Patika SQL Bootcamp — Ödev 1

Patika.dev SQL bootcamp'inin **1. ödevi**. Temel `SELECT` ve `WHERE` sorguları ile mantıksal operatörler kullanılarak filtreleme çalışması.

**Örnek veritabanı:** DVD Rental (Pagila) — `film` ve `customer` tabloları.

## 📌 Kapsanan Konular

- `SELECT` ile kolon seçimi
- `WHERE` ile koşullu filtreleme
- Mantıksal operatörler: `AND`, `OR`, `NOT`
- Karşılaştırma operatörleri: `>`, `<`, `=`

## 📝 Sorgular

```sql
-- Film başlık ve açıklamaları
SELECT title, description FROM film;

-- Uzunluğu 60-75 dk arası filmler
SELECT * FROM film WHERE length > 60 AND length < 75;

-- Belirli kiralama / değişim maliyetleri
SELECT rental_rate, replacement_cost FROM film
WHERE rental_rate = 0.99 AND replacement_cost = 12.99 OR replacement_cost = 28.99;

-- Adı 'Mary' olan müşteriler
SELECT first_name, last_name FROM customer WHERE first_name = 'Mary';

-- NOT operatörü ile filtreleme
SELECT length, rental_rate FROM film
WHERE NOT (length > 50 AND rental_rate = 2.99 OR rental_rate = 4.99);
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
