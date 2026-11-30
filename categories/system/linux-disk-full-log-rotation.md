# Linux Sunucuda Log Dosyalarının Diski Doldurması

**EN** — Log Files Filling Up Disk on a Linux Server

- Kategori / Category — Sistem (`system`)
- Etiketler / Tags — Linux, Bash
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=linux-disk-full-log-rotation)

## Hata mesajı ve belirtiler

Bir uygulama sunucusunda disk kullanımı %100'e ulaşmış, servisler 'No space left on device' hatasıyla çöküyordu.

**EN** — Disk usage on an application server reached 100%, and services were crashing with 'No space left on device' errors.

## Ortam ve ilgili teknolojiler

Linux, Bash. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

logrotate yapılandırması eksikti ve bir uygulamanın debug log seviyesi yanlışlıkla production ortamında açık bırakılmıştı; bu yüzden günde onlarca GB log üretiliyordu.

**EN** — logrotate wasn't configured, and an application's debug log level had accidentally been left enabled in production, generating tens of gigabytes of logs per day.

## Teşhis komutları

```bash
du -sh /var/log/* | sort -rh | head -10
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

En büyük log dosyaları sıkıştırılıp arşivlendi, uygulamanın log seviyesi info'ya düşürüldü, /etc/logrotate.d altına günlük döngü/sıkıştırma/saklama kuralları eklendi. Ayrıca disk kullanımı %80'i geçince e-posta uyarısı gönderen basit bir cron scripti eklendi.

**EN** — Compressed and archived the largest log files, lowered the application's log level to info, and added daily rotation/compression/retention rules under /etc/logrotate.d. Also added a simple cron script that emails an alert once disk usage crosses 80%.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Linux Sunucuda Log Dosyalarının Diski Doldurması](https://seyfullahbilgic.com/blog.html?post=linux-disk-full-log-rotation)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
