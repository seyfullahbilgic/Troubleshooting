# SQL Server Veritabanının 'Suspect' Duruma Düşmesi

**EN** — SQL Server Database Going into 'Suspect' Mode

- Kategori / Category — Veritabanı (`database`)
- Etiketler / Tags — SQL Server, MSSQL
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=sql-server-suspect-database)

## Hata mesajı ve belirtiler

Ani bir elektrik kesintisinin ardından üretim veritabanı SQL Server Management Studio'da 'Suspect' olarak görünmeye başladı; uygulama veritabanına hiç bağlanamıyordu.

**EN** — After a sudden power outage, the production database started showing as 'Suspect' in SQL Server Management Studio; the application couldn't connect to it at all.

## Ortam ve ilgili teknolojiler

SQL Server, MSSQL. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Kesinti anında transaction log tutarsız kalmış, SQL Server yeniden başladığında veritabanı recovery sürecini tamamlayamamıştı.

**EN** — The transaction log was left in an inconsistent state during the outage, and SQL Server couldn't complete the recovery process when it restarted.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — WITH REPLACE mevcut veritabanını üzerine yazar. Önce yedeği ayrı ortamda doğrulayın ve veri kaybı riskini değerlendirin.

Veritabanı önce EMERGENCY moduna alınıp DBCC CHECKDB ile hasar tespiti yapıldı. Veri kaybı riski taşıyan REPAIR_ALLOW_DATA_LOSS son çare olarak değerlendirildi; onun yerine güncel tam yedekten restore tercih edilerek veri bütünlüğü korundu. Sonrasında UPS izleme ve SQL Server için düzgün kapatma prosedürü kuruldu.

**EN** — The database was first set to EMERGENCY mode and DBCC CHECKDB was run to assess the damage. Rather than risking data loss with REPAIR_ALLOW_DATA_LOSS as a last resort, a restore from the latest full backup was preferred to preserve data integrity. Afterwards, UPS monitoring and a proper shutdown procedure for SQL Server were put in place.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[SQL Server Veritabanının 'Suspect' Duruma Düşmesi](https://seyfullahbilgic.com/blog.html?post=sql-server-suspect-database)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
