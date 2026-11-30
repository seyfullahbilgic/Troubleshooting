# Endpoint Central Ajanlarının Sunucuyla İletişim Kesmesi

**EN** — Endpoint Central Agents Losing Communication with the Server

- Kategori / Category — Güvenlik (`security`)
- Etiketler / Tags — Endpoint Central, Patch, ITSM
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=endpoint-central-agent-offline)

## Hata mesajı ve belirtiler

Endpoint Central konsolunda çok sayıda istemci 'Not Contacted' durumuna düşmüş, yama dağıtımı ve donanım/yazılım envanteri günlerdir güncellenmiyordu.

**EN** — A large number of clients had gone to 'Not Contacted' status in the Endpoint Central console, and patch deployment plus hardware/software inventory hadn't updated in days.

## Ortam ve ilgili teknolojiler

Endpoint Central, Patch, ITSM. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Yakın zamanda yapılan bir ağ segmentasyonu değişikliği sonrası istemcilerin sunucuya ulaştığı yönetim portu yeni firewall kuralıyla bloklanmıştı.

**EN** — After a recent network segmentation change, the management port clients used to reach the server had been blocked by a new firewall rule.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Gerekli portlar için Fortigate üzerinde istisna kuralı eklendi, etkilenen istemcilerde ajan servisi yeniden başlatıldı, konsoldan 'Force Communication' ile senkronizasyon tetiklendi. Bu port artık değişiklik yönetimi kontrol listesine dahil edildi.

**EN** — Added an exception rule on the Fortigate for the required ports, restarted the agent service on affected clients, and triggered synchronization from the console via 'Force Communication'. This port is now included in the change management checklist.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Endpoint Central Ajanlarının Sunucuyla İletişim Kesmesi](https://seyfullahbilgic.com/blog.html?post=endpoint-central-agent-offline)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
