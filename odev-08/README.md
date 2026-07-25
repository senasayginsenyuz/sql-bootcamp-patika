# Patika SQL Bootcamp — Ödev 8

Patika.dev SQL bootcamp'inin **8. ödevi**. Veri tanımlama (DDL) ve veri işleme (DML): tablo oluşturma, kayıt ekleme, güncelleme ve silme.

## 📌 Kapsanan Konular

- `CREATE TABLE` — tablo tanımı, `PRIMARY KEY`, `NOT NULL`, veri tipleri (`VARCHAR`, `INTEGER`, `DATE`)
- `INSERT INTO` — toplu kayıt ekleme
- `UPDATE ... WHERE` — koşullu güncelleme (`<`, `=`, `ILIKE`)
- `DELETE ... WHERE` — koşullu silme, `RETURNING` ile silinen satırları döndürme

## 📝 İşlem Türleri (örnek)

```sql
CREATE TABLE employee (
  id       INTEGER PRIMARY KEY,
  name     VARCHAR(50) NOT NULL,
  birthday DATE,
  email    VARCHAR(100)
);

INSERT INTO employee (id, name, birthday, email)
VALUES (1, 'Ada Lovelace', '1990-05-12', 'ada@example.com');

UPDATE employee SET email = 'new@example.com'
WHERE name ILIKE 'ada%';

DELETE FROM employee
WHERE id = 1
RETURNING *;
```

## 👤 Yazar

**Sena Saygın Şenyüz** — Endüstri Mühendisi & Veri Analisti | ECBA® Sertifikalı
