# Kubernetes ImagePullBackOff teşhisi

**EN** — Diagnosing Kubernetes ImagePullBackOff

- Kategori / Category — Kubernetes (`kubernetes`)
- Etiketler / Tags — Kubernetes
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/kubernetes-lab/blob/main/scenarios/image-pull/README.md)

## Hata mesajı ve belirtiler

ErrImagePull ardından ImagePullBackOff görülür.

**EN** — ErrImagePull is followed by ImagePullBackOff.

## Ortam ve ilgili teknolojiler

Kubernetes. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda imaj etiketi registry'de mevcut değildir.

**EN** — The lab image tag does not exist in the registry.

## Teşhis komutları

```bash
kubectl describe pod POD -n NAMESPACE
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Pod olaylarında registry yanıtını kontrol et. Gerçekten mevcut ve erişilebilir bir etiket kullanıp Pod durumunu yeniden kontrol et.

**EN** — Inspect the registry response in Pod events. Use an existing, accessible tag and recheck the Pod status.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Kubernetes ImagePullBackOff teşhisi](https://seyfullahbilgic.com/blog.html?post=kubernetes-imagepullbackoff)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
