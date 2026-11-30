# Prometheus scrape kesintisini teşhis etme

**EN** — Diagnosing a Prometheus scrape outage

- Kategori / Category — Monitoring (`monitoring`)
- Etiketler / Tags — Monitoring
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/observability-lab/blob/main/docs/incidents.md#reproduce-a-scrape-outage)

## Hata mesajı ve belirtiler

DemoUnavailable alarmı tetiklenir ve hedef scrape edilemez.

**EN** — DemoUnavailable fires and the target cannot be scraped.

## Ortam ve ilgili teknolojiler

Monitoring. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda demo uygulaması durdurulur.

**EN** — In the lab the demo application is stopped.

## Teşhis komutları

```bash
docker compose ps app
docker compose logs app
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Alertmanager'da alarmı ve Grafana'da kesinti zamanını karşılaştır. Demo uygulamasını yeniden başlat. Prometheus'ta up değerinin 1 olduğunu ve alarmın kapandığını doğrula.

**EN** — Correlate the alert in Alertmanager with the outage in Grafana. Start the demo app again. Verify that Prometheus up returns to 1 and the alert clears.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Prometheus scrape kesintisini teşhis etme](https://seyfullahbilgic.com/blog.html?post=prometheus-scrape-outage)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
