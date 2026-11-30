# Prometheus ile gecikme artışını inceleme

**EN** — Investigating a latency regression with Prometheus

- Kategori / Category — Monitoring (`monitoring`)
- Etiketler / Tags — Monitoring
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/observability-lab/blob/main/docs/incidents.md)

## Hata mesajı ve belirtiler

Ortalama gecikme, yavaş uç değerleri gizleyebilir.

**EN** — Mean latency can hide slow tail requests.

## Ortam ve ilgili teknolojiler

Monitoring. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvarda /slow ve normal isteklerin birlikte gönderilmesi dağılımı değiştirir.

**EN** — Mixing /slow requests with normal requests changes the distribution in the lab.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

P95 ve P99 değerlerini ortalamayla karşılaştır. Uçtan uca gecikmeyi dış servis gecikmesinden ayır. Histogram kovalarının yaklaşık sonuç verdiğini hesaba kat.

**EN** — Compare P95 and P99 against the mean. Compare end-to-end latency with external service latency separately. Account for histogram bucket approximations.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Prometheus ile gecikme artışını inceleme](https://seyfullahbilgic.com/blog.html?post=prometheus-latency-regression)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
