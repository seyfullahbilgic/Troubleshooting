# Veeam Yedekleme İşlerinin VSS Hatasıyla Başarısız Olması

**EN** — Veeam Backup Jobs Failing with VSS Errors

- Kategori / Category — Yedekleme (`backup`)
- Etiketler / Tags — Veeam, Backup, DR
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=veeam-backup-vss-failure)

## Hata mesajı ve belirtiler

Kritik bir uygulama sunucusu için günlük yedekleme işi art arda 'VSS snapshot creation failed' hatasıyla başarısız oluyordu; sunucunun kendisi normal çalışıyordu.

**EN** — The daily backup job for a critical application server kept failing with a 'VSS snapshot creation failed' error, even though the server itself was running normally.

## Ortam ve ilgili teknolojiler

Veeam, Backup, DR. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Sunucudaki üçüncü parti antivirüs yazılımı VSS writer'larını bozmuştu; vssadmin list writers çıktısında ilgili writer'lar 'Error' durumunda görünüyordu.

**EN** — Third-party antivirus software on the server had corrupted the VSS writers; the affected writers showed as 'Error' state in the vssadmin list writers output.

## Teşhis komutları

```bash
vssadmin list writers
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

VSS ile ilgili servisler (VSS, SWPRV) yeniden başlatıldı, bozuk writer'lar için ilgili COM+ bileşenleri yeniden kaydedildi, antivirüs istisna listesine Veeam ve VSS dizinleri eklendi. Sonraki yedekleme işi başarıyla tamamlandı.

**EN** — Restarted the VSS-related services (VSS, SWPRV), re-registered the relevant COM+ components for the corrupted writers, and added the Veeam and VSS directories to the antivirus exclusion list. The next backup job completed successfully.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Veeam Yedekleme İşlerinin VSS Hatasıyla Başarısız Olması](https://seyfullahbilgic.com/blog.html?post=veeam-backup-vss-failure)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
