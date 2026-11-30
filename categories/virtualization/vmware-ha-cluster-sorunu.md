# VMware HA Cluster'ta Host Isolation Hatası

**EN** — VMware HA Cluster Host Isolation Error

- Kategori / Category — Sanallaştırma (`virtualization`)
- Etiketler / Tags — VMware, ESXi, HA, Cluster
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=vmware-ha-cluster-sorunu)

## Hata mesajı ve belirtiler

Kısa süreli bir ağ kesintisinin ardından vCenter'da bir ESXi host'u "isolated" durumuna düşüyor ve üzerindeki VM'ler beklenmedik şekilde yeniden başlatılıyordu.

**EN** — After a brief network outage, an ESXi host was marked as "isolated" in vCenter and its VMs were unexpectedly restarted.

## Ortam ve ilgili teknolojiler

VMware, ESXi, HA, Cluster. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

HA isolation response süresi (varsayılan) ağdaki kısa kesintileri tolere edemeyecek kadar düşüktü; ayrıca izolasyon adresi yalnızca varsayılan gateway'e ayarlıydı.

**EN** — The HA isolation response timeout (default) was too low to tolerate brief network blips, and the isolation address was only set to the default gateway.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — HA ayarları failover davranışını etkiler. Ayarları sürümünüz için doğrulayıp bakım penceresinde değiştirin.

das.isolationaddress ile ek bir izolasyon adresi tanımlandı, das.config.fdm.isolationpolicydelaysec değeri artırıldı ve host isolation response ihtiyaca göre ayarlandı. Değişiklik sonrası kısa kesintilerde yanlış pozitif izolasyon tetiklenmedi.

**EN** — Configured an additional das.isolationaddress, increased das.config.fdm.isolationpolicydelaysec, and set the host isolation response appropriately. After the change, brief outages no longer triggered false-positive isolation.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[VMware HA Cluster'ta Host Isolation Hatası](https://seyfullahbilgic.com/blog.html?post=vmware-ha-cluster-sorunu)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
