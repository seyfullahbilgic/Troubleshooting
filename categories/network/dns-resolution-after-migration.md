# Sunucu Taşıma Sonrası İç Ağda DNS Çözümleme Sorunları

**EN** — Internal DNS Resolution Issues After a Server Migration

- Kategori / Category — Ağ (`network`)
- Etiketler / Tags — Windows Server, Active Directory, DNS
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=dns-resolution-after-migration)

## Hata mesajı ve belirtiler

Eski DC planlı bakım sonrası kapatıldıktan sonra bazı istemciler dahili sunucu adlarını çözemez oldu ve dosya paylaşımlarına 'sunucu bulunamadı' hatasıyla erişemedi.

**EN** — After the old DC was decommissioned following planned maintenance, some clients could no longer resolve internal server names and got 'server not found' errors accessing file shares.

## Ortam ve ilgili teknolojiler

Windows Server, Active Directory, DNS. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Bazı istemcilerde DNS sunucu adresi statik olarak eski DC'nin IP adresine sabitlenmişti; DHCP scope seçeneklerindeki DNS sunucu listesi de güncellenmemişti.

**EN** — Some clients had their DNS server address statically configured to the old DC's IP, and the DNS server list in the DHCP scope options hadn't been updated either.

## Teşhis komutları

```powershell
Get-DhcpServerv4OptionValue -OptionId 6
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

DHCP scope'daki DNS sunucu seçenekleri yeni DC IP adresleriyle güncellendi, statik yapılandırılmış istemciler tespit edilip DHCP'ye geçirildi veya elle düzeltildi, ipconfig /flushdns ve /registerdns ile önbellek ve kayıtlar tazelendi.

**EN** — Updated the DNS server options in the DHCP scope to the new DC IP addresses, identified statically configured clients and either moved them to DHCP or corrected them manually, and refreshed the cache/records with ipconfig /flushdns and /registerdns.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Sunucu Taşıma Sonrası İç Ağda DNS Çözümleme Sorunları](https://seyfullahbilgic.com/blog.html?post=dns-resolution-after-migration)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
