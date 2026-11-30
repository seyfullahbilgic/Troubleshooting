# Domain Controller Arızası Sonrası FSMO Rollerinin Kurtarılması

**EN** — Recovering FSMO Roles After a Domain Controller Failure

- Kategori / Category — Sistem (`system`)
- Etiketler / Tags — Windows Server, Active Directory
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=ad-fsmo-role-recovery)

## Hata mesajı ve belirtiler

Şirketin tek domain controller'ı (aynı zamanda tüm FSMO rollerini üzerinde barındırıyordu) anakart arızası sonucu kapandı ve bir daha açılmadı. Kullanıcı girişleri, AD replikasyonu ve Group Policy uygulamaları etkilendi.

**EN** — The company's only domain controller (which also held all FSMO roles) went down due to a motherboard failure and never came back up. User logons, AD replication and Group Policy application were all affected.

## Ortam ve ilgili teknolojiler

Windows Server, Active Directory. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Ortamda yalnızca tek bir DC bulunuyordu ve tüm FSMO rolleri bu sunucuda toplanmıştı; ikincil bir DC'ye devir planı veya düzenli sistem durumu yedeği (system state backup) yoktu.

**EN** — The environment had only one DC and all FSMO roles were concentrated on it; there was no failover plan to a secondary DC and no regular system state backup.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — FSMO seize işlemini eski rol sahibi kalıcı olarak devre dışıysa ve AD kurtarma planı hazırsa değerlendirin.

İkincil bir domain controller kurularak AD ortamına dahil edildi. Arızalı DC'ye graceful transfer yapılamadığı için roller ntdsutil ile ikincil DC'ye 'seize' edildi. Ardından arızalı DC, AD Sites and Services ve metadata cleanup ile ortamdan tamamen temizlendi, DNS kayıtları ve replikasyon durumu doğrulandı. Kalıcı çözüm olarak roller iki farklı DC'ye dağıtıldı ve düzenli system state yedeği planlandı.

**EN** — A secondary domain controller was deployed and joined to the AD environment. Since a graceful transfer wasn't possible, the FSMO roles were seized onto the new DC using ntdsutil. The failed DC was then fully removed via metadata cleanup and AD Sites and Services, and DNS records/replication were verified. As a permanent fix, roles were distributed across two DCs and regular system state backups were scheduled.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Domain Controller Arızası Sonrası FSMO Rollerinin Kurtarılması](https://seyfullahbilgic.com/blog.html?post=ad-fsmo-role-recovery)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
