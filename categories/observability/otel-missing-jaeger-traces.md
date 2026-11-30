# OpenTelemetry trace'lerinin Jaeger'da görünmemesi

**EN** — OpenTelemetry traces missing in Jaeger

- Kategori / Category — Observability (`observability`)
- Etiketler / Tags — Observability
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/observability-lab/blob/main/docs/incidents.md)

## Hata mesajı ve belirtiler

Jaeger'da yeni istek trace'i bulunamıyor.

**EN** — A fresh request trace cannot be found in Jaeger.

## Ortam ve ilgili teknolojiler

Observability. Yalıtılmış portföy laboratuvarı.

## Kök neden

Belirtilmemiş.

**EN** — Unspecified.

## Teşhis komutları

```bash
docker compose logs collector jaeger app
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Uygulama, Collector ve Jaeger loglarını karşılaştır. Collector başlatıldıktan sonra yeni istek gönder ve servisi Jaeger'da ara.

**EN** — Compare application, Collector, and Jaeger logs. Send a fresh request after the Collector is running and look up the service in Jaeger.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[OpenTelemetry trace'lerinin Jaeger'da görünmemesi](https://seyfullahbilgic.com/blog.html?post=otel-missing-jaeger-traces)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
