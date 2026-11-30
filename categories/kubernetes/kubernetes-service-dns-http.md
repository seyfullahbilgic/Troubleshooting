# Kubernetes Service DNS ve HTTP erişimi

**EN** — Diagnosing Kubernetes Service DNS and HTTP access

- Kategori / Category — Kubernetes (`kubernetes`)
- Etiketler / Tags — Kubernetes
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/kubernetes-lab/blob/main/scenarios/dns/README.md)

## Hata mesajı ve belirtiler

Küme içinden Service adı çözümlenmiyor veya HTTP başarısız.

**EN** — Service name resolution or HTTP fails inside the cluster.

## Ortam ve ilgili teknolojiler

Kubernetes. Yalıtılmış portföy laboratuvarı.

## Kök neden

Belirti resolver, EndpointSlice, readiness, port veya ağ politikasıyla ilişkili olabilir.

**EN** — Possible causes include the resolver, EndpointSlices, readiness, ports, and network policy.

## Teşhis komutları

```bash
kubectl get service SERVICE -n NAMESPACE
kubectl get endpointslices -n NAMESPACE -l kubernetes.io/service-name=SERVICE
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

DNS ve HTTP'yi istemci Pod'undan ayrı ayrı dene. DNS başarısızsa resolver ve küme DNS'ini, HTTP başarısızsa hazır endpoint, targetPort ve NetworkPolicy'yi kontrol et.

**EN** — Test DNS and HTTP separately from a client Pod. For DNS failures check the resolver and cluster DNS. For HTTP failures check ready endpoints, targetPort, and NetworkPolicy.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Kubernetes Service DNS ve HTTP erişimi](https://seyfullahbilgic.com/blog.html?post=kubernetes-service-dns-http)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
