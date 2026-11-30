# Cloudflare'de TLS 1.0/1.1 Kapalı Ama SSL Labs Hâlâ "Açık" Gösteriyor

**EN** — Cloudflare TLS 1.0/1.1 Disabled but SSL Labs Still Shows It as Enabled

- Kategori / Category — Güvenlik (`security`)
- Etiketler / Tags — SSL/TLS, Cloudflare, SSL Labs, OpenSSL
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=ssllabs-cache-eski-tls-sonucu)

## Hata mesajı ve belirtiler

Bir subdomain için Cloudflare üzerinde Minimum TLS Version = TLS 1.2 olarak ayarlandı ve TLS 1.3 açıldı. Ancak SSL Labs (ssllabs.com/ssltest) taraması hâlâ TLS 1.0 ve TLS 1.1'in destekleniyor olduğunu gösteriyordu. Ayrıca yerel makineden openssl s_client ile "-tls1" bayrağıyla yapılan manuel test "no protocols available" hatası veriyordu; bu da ilk bakışta sunucu tarafında bir sorun varmış izlenimi yaratıyordu.

**EN** — Minimum TLS Version on a subdomain was set to TLS 1.2 in Cloudflare with TLS 1.3 enabled. Yet an SSL Labs (ssllabs.com/ssltest) scan still reported TLS 1.0 and TLS 1.1 as supported. On top of that, a manual test from a local machine using openssl s_client with the "-tls1" flag failed with "no protocols available", which at first glance looked like a server-side misconfiguration.

## Ortam ve ilgili teknolojiler

SSL/TLS, Cloudflare, SSL Labs, OpenSSL. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

İki farklı, birbiriyle alakasız sebep aynı anda karışmıştı: 1) SSL Labs sonuçlarını 24 saate kadar cache'ler; Cloudflare ayarı değiştirildikten hemen sonra yapılan bir tarama eski (cache'lenmiş) sonucu gösterebilir. 2) Yerel makinedeki OpenSSL 3.x sürümü, varsayılan güvenlik seviyesinde TLS 1.0/1.1'i istemci tarafında tamamen devre dışı bırakmıştır; bu yüzden "openssl s_client -tls1" komutu sunucuya hiç bağlanmadan "no protocols available" hatası verir. Bu hata sunucunun TLS 1.0 destekleyip desteklemediği hakkında hiçbir şey söylemez, sadece istemcinin o protokolü teklif edemediğini gösterir.

**EN** — Two unrelated causes were tangled together: 1) SSL Labs caches results for up to 24 hours, so a scan run right after changing the Cloudflare setting can still show the old (cached) result. 2) The local machine's OpenSSL 3.x build disables TLS 1.0/1.1 entirely on the client side at its default security level, so "openssl s_client -tls1" fails with "no protocols available" without ever reaching the server. That error says nothing about whether the server supports TLS 1.0 - it only means the client couldn't offer that protocol.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

1) Cloudflare panelinde SSL/TLS > Edge Certificates altında Minimum TLS Version'ın gerçekten TLS 1.2 (ve TLS 1.3 açık) olduğu doğrulandı; bu ayar zaten doğruydu. 2) SSL Labs'ın cache'lenmiş sonucunu atlamak için tarama "clearCache=on&startNew=on" parametreleriyle zorla yeniden başlatıldı: https://www.ssllabs.com/ssltest/analyze.html?d=ALANADI&clearCache=on&startNew=on — bu birkaç dakika süren taze bir tarama başlatır ve sonuçta TLS 1.0/1.1 "No" olarak görünür. 3) Yerel OpenSSL testinin güvenilir olmadığı durumlarda sunucu tarafını doğrudan test etmek için nmap'in ssl-enum-ciphers script'i veya doğrudan SSL Labs/testssl.sh gibi sunucu taraflı bağımsız araçlar kullanılmalı; istemci tarafı bir hatayı sunucu hatası sanmamak gerekir.

**EN** — 1) In Cloudflare, under SSL/TLS > Edge Certificates, the Minimum TLS Version was confirmed to genuinely be TLS 1.2 (with TLS 1.3 enabled) - that setting was already correct. 2) To bypass SSL Labs' cached result, the scan was force-restarted with the clearCache=on&startNew=on parameters: https://www.ssllabs.com/ssltest/analyze.html?d=DOMAIN&clearCache=on&startNew=on - this triggers a fresh scan that takes a few minutes, after which TLS 1.0/1.1 show up as "No". 3) When the local OpenSSL test can't be trusted, test the server side directly with nmap's ssl-enum-ciphers script or a server-side independent tool like SSL Labs/testssl.sh, instead of mistaking a client-side limitation for a server misconfiguration.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Cloudflare'de TLS 1.0/1.1 Kapalı Ama SSL Labs Hâlâ "Açık" Gösteriyor](https://seyfullahbilgic.com/blog.html?post=ssllabs-cache-eski-tls-sonucu)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
