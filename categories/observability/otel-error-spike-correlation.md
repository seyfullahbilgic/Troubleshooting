# HTTP hata artışını trace ve log ile inceleme

**EN** — Correlating an HTTP error spike with traces and logs

- Kategori / Category — Observability (`observability`)
- Etiketler / Tags — Observability
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/observability-lab/blob/main/docs/incidents.md)

## Hata mesajı ve belirtiler

Laboratuvarda HTTP hata oranı artar.

**EN** — The HTTP error rate increases in the lab.

## Ortam ve ilgili teknolojiler

Observability. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda /fail isteği hata üretir.

**EN** — Requests to /fail generate simulated errors in the lab.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Hata oranını kontrol et. Yanıtın trace kimliğiyle Jaeger span'ını ve Elasticsearch log kaydını eşleştir.

**EN** — Check the error rate. Correlate the response trace ID with its Jaeger span and Elasticsearch log record.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[HTTP hata artışını trace ve log ile inceleme](https://seyfullahbilgic.com/blog.html?post=otel-error-spike-correlation)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
