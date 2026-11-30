# Kubernetes Deployment sürümünü geri alma

**EN** — Rolling back a Kubernetes Deployment

- Kategori / Category — Kubernetes (`kubernetes`)
- Etiketler / Tags — Kubernetes
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/kubernetes-lab/blob/main/scenarios/rollout/README.md)

## Hata mesajı ve belirtiler

Deployment revizyonundan sonra önceki yapılandırmaya dönmek gerekiyor.

**EN** — A Deployment revision needs to be reverted.

## Ortam ve ilgili teknolojiler

Kubernetes. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda ortam değişkeni güncellemesi yeni revizyon oluşturur.

**EN** — An environment variable change creates a new lab revision.

## Teşhis komutları

```bash
kubectl rollout history deployment/DEPLOYMENT -n NAMESPACE
kubectl rollout status deployment/DEPLOYMENT -n NAMESPACE
```

## Çözüm adımları

> **Dikkat** — Rollback çalışan iş yükünü değiştirir. Küme bağlamını, namespace ve hedef revizyonu doğrulayın.

Revizyon geçmişini incele. Bakım ve geri dönüş planıyla hedef revizyona geri dön. Rollout status ve ortam değişkeni listesini kontrol et.

**EN** — Inspect revision history. Roll back to the intended revision with a maintenance and recovery plan. Check rollout status and the environment variable list.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Kubernetes Deployment sürümünü geri alma](https://seyfullahbilgic.com/blog.html?post=kubernetes-rollout-rollback)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
