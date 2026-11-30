# Kubernetes RBAC ve NetworkPolicy erişim teşhisi

**EN** — Checking Kubernetes RBAC and NetworkPolicy access

- Kategori / Category — Kubernetes (`kubernetes`)
- Etiketler / Tags — Kubernetes
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/kubernetes-lab/blob/main/scenarios/access/README.md)

## Hata mesajı ve belirtiler

API yetkisi veya Pod'lar arası HTTP erişimi beklenenden farklı.

**EN** — API permissions or Pod-to-Pod HTTP access differ from expectations.

## Ortam ve ilgili teknolojiler

Kubernetes. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda RBAC kaynak yetkilerini, NetworkPolicy ise istemci etiketine göre trafiği sınırlar.

**EN** — Lab RBAC limits resource permissions, while NetworkPolicy restricts traffic by client label.

## Teşhis komutları

```bash
kubectl auth can-i list pods -n NAMESPACE
kubectl get networkpolicy -n NAMESPACE
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Servis hesabının kaynak yetkilerini ayrı ayrı doğrula. Ağ politikasını destekleyen CNI'da izinli ve izinsiz test istemcilerinin HTTP sonucunu karşılaştır.

**EN** — Check resource permissions for the service account separately. On a CNI that supports network policy, compare HTTP results for allowed and denied test clients.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Kubernetes RBAC ve NetworkPolicy erişim teşhisi](https://seyfullahbilgic.com/blog.html?post=kubernetes-rbac-networkpolicy-access)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
