# 📚 Kütüphane Yönetim Sistemi Veritabanı (KutuphaneDB)

Bu proje, **Doğuş Üniversitesi Bilgisayar Programcılığı** programı **Veri Tabanı Yönetim Sistemleri** dersi kapsamında **MySQL** kullanılarak geliştirilmiştir. Kütüphanelerdeki kitap, kategori, üye, personel, ödünç alma ve gecikme cezası süreçlerini ilişkisel veri bütünlüğü içinde yönetmeyi amaçlar.

## 📌 Proje Özellikleri
- **6 İlişkisel Tablo:** `Kategori`, `Kitap`, `Uye`, `Personel`, `Odunc`, `Ceza`
- **3NF Normalizasyon:** Veri tekrarı ve tutarsızlığı önlemek için Üçüncü Normal Form (3NF) kurallarına uygun olarak tasarlanmıştır.
- **30 Farklı SQL Sorgusu:** Temel CRUD işlemlerinden `JOIN`, `GROUP BY`, `HAVING`, `LIKE`, `BETWEEN`, `IN`, `LIMIT` ve toplama fonksiyonlarına (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) kadar geniş bir sorgu seti içerir.

## 🗂️ Veritabanı Mimarisi ve Tablolar
- **`Kategori`**: Kitap türleri ve açıklamalarını tutar.
- **`Kitap`**: ISBN, kitap adı, yazar, yayın yılı, stok adedi ve fiyat bilgilerini saklar (`Kategori` tablosuna bağlı).
- **`Uye`**: Kütüphane üyelerinin kimlik, iletişim ve üyelik bilgilerini tutar.
- **`Personel`**: Kütüphane çalışanlarının unvan, maaş ve işe başlama bilgilerini içerir.
- **`Odunc`**: Hangi kitabın, hangi üyeye, hangi personel tarafından verildiğini ve teslim durumunu takip eder (`Kitap`, `Uye`, `Personel` tablolarına bağlı).
- **`Ceza`**: Gecikmeli teslim edilen ödünç işlemlerine ait ceza tutarlarını ve ödeme durumlarını tutar (`Odunc` tablosuna bağlı).

## 🛠️ Kullanılan Teknolojiler
- **VTYS:** MySQL Server 8.0
- **Araç:** MySQL Workbench
- **Dil:** SQL

## 🚀 Kurulum ve Çalıştırma
1. Bu depodaki `.sql` dosyasını bilgisayarınıza indirin.
2. **MySQL Workbench**'i açıp yerel sunucunuza bağlanın.
3. İndirdiğiniz `.sql` dosyasını açarak **Execute (⚡)** butonu ile çalıştırın.
4. `KutuphaneDB` veritabanı, tüm tablolar ve örnek veriler otomatik olarak oluşturulacaktır.
5. Ardından sorgu dosyasındaki 30 farklı SQL sorgusunu tek tek çalıştırarak test edebilirsiniz.

## 📄 Proje Dokümantasyonu
Bu depoda aşağıdaki dosyalar yer almaktadır:
- Veritabanı kurulum ve örnek veri ekleme kodları (`.sql`)
- 30 farklı SQL sorgusu (`.sql`)
- ER Diyagramı ve Normalizasyon şemaları
- Proje Raporu (`.pdf`)
-