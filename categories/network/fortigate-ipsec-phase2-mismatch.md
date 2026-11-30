# Fortigate Site-to-Site VPN Phase 2 Uyuşmazlığı

**EN** — Fortigate Site-to-Site VPN Phase 2 Mismatch

- Kategori / Category — Ağ (`network`)
- Etiketler / Tags — Fortigate, VPN, Firewall
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=fortigate-ipsec-phase2-mismatch)

## Hata mesajı ve belirtiler

Merkez ofis ile şube arasındaki site-to-site VPN tüneli Fortigate arayüzünde 'up' görünüyordu ancak iki taraf arasında hiçbir trafik geçmiyordu.

**EN** — The site-to-site VPN tunnel between headquarters and a branch office showed as 'up' in the Fortigate interface, but no traffic passed between the two sides.

## Ortam ve ilgili teknolojiler

Fortigate, VPN, Firewall. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Phase 2 selector'ları (local/remote subnet tanımları) iki cihazda birbiriyle örtüşmüyordu; ayrıca PFS (Perfect Forward Secrecy) grup ayarı bir tarafta açık, diğerinde kapalıydı.

**EN** — The Phase 2 selectors (local/remote subnet definitions) didn't match between the two devices, and the PFS (Perfect Forward Secrecy) group setting was enabled on one side but disabled on the other.

## Teşhis komutları

```bash
get vpn ipsec tunnel details
diagnose vpn tunnel list
```

## Çözüm adımları

> **Dikkat** — IKE debug çıktısını kısa süre ve yetkili ortamda toplayın. İşiniz bitince diagnose debug disable ile kapatın.

diagnose vpn ike log ile Phase 2 negotiation hataları incelendi, her iki tarafta subnet tanımları ve PFS ayarları eşitlendi, tünel yeniden kuruldu ve iki taraf arasında ping/erişim testleriyle doğrulandı.

**EN** — Reviewed Phase 2 negotiation failures via diagnose vpn ike log, aligned the subnet definitions and PFS settings on both sides, re-established the tunnel and verified connectivity with ping/access tests between both sites.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Fortigate Site-to-Site VPN Phase 2 Uyuşmazlığı](https://seyfullahbilgic.com/blog.html?post=fortigate-ipsec-phase2-mismatch)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
