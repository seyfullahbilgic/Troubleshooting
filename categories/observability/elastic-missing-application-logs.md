# Elasticsearch'te uygulama loglarının bulunamaması

**EN** — Application logs missing from Elasticsearch

- Kategori / Category — Observability (`observability`)
- Etiketler / Tags — Observability
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/observability-lab/blob/main/docs/incidents.md)

## Hata mesajı ve belirtiler

Uygulama logu arama sonuçlarında görünmüyor.

**EN** — Application logs do not appear in search results.

## Ortam ve ilgili teknolojiler

Observability. Yalıtılmış portföy laboratuvarı.

## Kök neden

Belirtilmemiş.

**EN** — Unspecified.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Logstash ve Elasticsearch loglarını kontrol et, hedef indeksin mevcut olduğunu doğrula ve indeks yenilendikten sonra tekrar ara.

**EN** — Check Logstash and Elasticsearch logs, confirm that the target index exists, and search again after the index refresh.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Elasticsearch'te uygulama loglarının bulunamaması](https://seyfullahbilgic.com/blog.html?post=elastic-missing-application-logs)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
