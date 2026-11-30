# Exchange Sunucusunda Mail Kuyruğunun Tıkanması

**EN** — Exchange Server Mail Queue Getting Stuck

- Kategori / Category — E-posta (`email`)
- Etiketler / Tags — Exchange, Mail, Microsoft
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=exchange-mail-queue-stuck)

## Hata mesajı ve belirtiler

Kullanıcılar dışarıya e-posta gönderemiyordu; Exchange Toolbox'ta mesajlar 'Queued' durumunda saatlerce bekliyordu, gelen postalar ise sorunsuzdu.

**EN** — Users couldn't send emails externally; messages sat in 'Queued' status for hours in the Exchange Toolbox, while inbound mail worked fine.

## Ortam ve ilgili teknolojiler

Exchange, Mail, Microsoft. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Sunucudaki disk doluluk oranı %90 back pressure eşiğini aşmıştı; Exchange'in back pressure mekanizması bu yüzden yeni mesaj gönderimini otomatik olarak kısıtlamıştı.

**EN** — Disk usage on the server had crossed the 90% back pressure threshold; Exchange's back pressure mechanism had automatically throttled new message submissions as a result.

## Teşhis komutları

```powershell
Get-ExchangeDiagnosticInfo -Process EdgeTransport -Component ResourceThrottling
Get-Queue | Where-Object {$_.MessageCount -gt 0}
Get-TransportServer | Get-Queue
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Eski transaction log dosyaları ve gereksiz veriler temizlenerek disk alanı açıldı, Get-ExchangeDiagnosticInfo ile back pressure durumunun 'Normal'e döndüğü doğrulandı, kuyruktaki mesajların otomatik boşaldığı gözlemlendi. Disk doluluk oranı için proaktif bir izleme alarmı kuruldu.

**EN** — Freed up disk space by cleaning old transaction logs and unnecessary data, confirmed via Get-ExchangeDiagnosticInfo that back pressure had returned to 'Normal', and observed the queue draining automatically. Set up a proactive monitoring alert for disk usage going forward.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Exchange Sunucusunda Mail Kuyruğunun Tıkanması](https://seyfullahbilgic.com/blog.html?post=exchange-mail-queue-stuck)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
