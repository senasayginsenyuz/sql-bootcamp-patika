# Patika SQL Bootcamp — Ödev 9

Patika.dev SQL bootcamp'inin **9. ödevi**. `INNER JOIN` ile iki tabloyu ortak anahtar üzerinden birleştirme.

**Örnek veritabanı:** DVD Rental (Pagila) — `city`/`country`, `customer`/`payment`, `customer`/`rental` tabloları.

## 📌 Kapsanan Konular

- `INNER JOIN` ile tablo birleştirme
- `ON` ile birleştirme koşulu (foreign key ilişkisi)
- Farklı tablolardan kolonları tek sorguda seçme

## 📝 Sorgular

```sql
-- Şehir ve ülke isimleri birlikte
SELECT city, country FROM city
INNER JOIN country ON city.country_id = country.country_id;

-- Ödeme ID + müşteri adı
SELECT payment_id, first_name, last_name FROM customer
INNER JOIN payment ON payment.customer_id = customer.customer_id;

-- Kiralama ID + müşteri adı
SELECT rental_id, first_name, last_name FROM customer
INNER JOIN rental ON rental.customer_id = customer.customer_id;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
