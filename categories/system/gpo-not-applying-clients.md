# Group Policy'lerin İstemcilere Uygulanmaması Sorunu

**EN** — Group Policies Not Applying to Client Machines

- Kategori / Category — Sistem (`system`)
- Etiketler / Tags — Windows Server, Active Directory, GPO
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=gpo-not-applying-clients)

## Hata mesajı ve belirtiler

Muhasebe departmanı OU'suna bağlanan yeni bir GPO (USB kısıtlaması) hiçbir istemciye uygulanmıyordu; gpresult çıktısında policy 'Denied' olarak görünüyordu.

**EN** — A new GPO (USB restriction) linked to the Accounting OU wasn't applying to any client; gpresult output showed the policy as 'Denied'.

## Ortam ve ilgili teknolojiler

Windows Server, Active Directory, GPO. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

GPO'nun Security Filtering ayarı yanlışlıkla 'Authenticated Users' yerine boş bir güvenlik grubuna kısıtlanmıştı; ayrıca eklenmiş bir WMI filtresi yanlış işletim sistemi sürümünü hedefliyordu.

**EN** — The GPO's security filtering was mistakenly restricted to an empty security group instead of 'Authenticated Users', and an attached WMI filter was targeting the wrong OS version.

## Teşhis komutları

```powershell
gpresult /h C:\gpreport.html
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Security filtering'e 'Authenticated Users' (Read + Apply Group Policy izinleriyle) eklendi, hatalı WMI filtresi kaldırılıp doğru sorgu ile yeniden oluşturuldu. gpupdate /force ile test istemcisinde uygulanma doğrulandı ve gpresult raporuyla kontrol edildi.

**EN** — Added 'Authenticated Users' back to security filtering (with Read + Apply Group Policy permissions), removed the faulty WMI filter and recreated it with the correct query. Verified application on a test client with gpupdate /force and confirmed via a gpresult report.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Group Policy'lerin İstemcilere Uygulanmaması Sorunu](https://seyfullahbilgic.com/blog.html?post=gpo-not-applying-clients)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
