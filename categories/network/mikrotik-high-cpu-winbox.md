# Mikrotik Router'da Ani Yüksek CPU Kullanımı

**EN** — Sudden High CPU Usage on a Mikrotik Router

- Kategori / Category — Ağ (`network`)
- Etiketler / Tags — Mikrotik, RouterOS
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=mikrotik-high-cpu-winbox)

## Hata mesajı ve belirtiler

Şube ofisindeki Mikrotik router aniden %100 CPU kullanımına çıktı ve tüm ofisin internet erişimi kesildi.

**EN** — The Mikrotik router at a branch office suddenly spiked to 100% CPU usage, cutting off internet access for the entire office.

## Ortam ve ilgili teknolojiler

Mikrotik, RouterOS. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Winbox yönetim portu (8291) WAN arayüzünde dışarıya açık bırakılmıştı; router internetten sürekli tarama ve bağlantı denemesine maruz kalıyordu. Ayrıca RouterOS sürümü uzun süredir güncellenmemişti.

**EN** — The Winbox management port (8291) had been left open on the WAN interface; the router was being continuously scanned and probed from the internet. The RouterOS version also hadn't been updated in a long time.

## Teşhis komutları

```bash
/tool profile
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

WAN arayüzünde yönetim portları (winbox, ssh, www) için input chain'de drop kuralları eklenip erişim yalnızca güvenilir IP'lerle sınırlandırıldı, /tool profile ile CPU'yu tüketen süreç teşhis edildi, RouterOS güncel sürüme yükseltildi.

**EN** — Added drop rules in the input chain for management ports (winbox, ssh, www) on the WAN interface and restricted access to trusted IPs only, used /tool profile to identify the process consuming CPU, and upgraded RouterOS to the latest version.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Mikrotik Router'da Ani Yüksek CPU Kullanımı](https://seyfullahbilgic.com/blog.html?post=mikrotik-high-cpu-winbox)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
