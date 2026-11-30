# Docker Compose servis adıyla erişim sorunu

**EN** — Docker Compose service discovery failure

- Kategori / Category — Docker (`docker`)
- Etiketler / Tags — Docker
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/docker-lab/blob/main/README.md#troubleshoot)

## Hata mesajı ve belirtiler

Compose ağı içinden web servisine erişilemiyor.

**EN** — The web service is unreachable from the Compose network.

## Ortam ve ilgili teknolojiler

Docker. Yalıtılmış portföy laboratuvarı.

## Kök neden

Yanlış servis adı veya host portunun kullanılması olası nedenlerdir.

**EN** — Using the wrong service name or host port is a possible cause.

## Teşhis komutları

```bash
docker compose ps
docker compose logs web
docker compose run --rm client
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Servis sağlığını ve logları kontrol et. Aynı Compose ağındaki istemciden servis adı ve container portuyla erişimi dene.

**EN** — Check service health and logs. From a client on the same Compose network, use the service name and container port.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Docker Compose servis adıyla erişim sorunu](https://seyfullahbilgic.com/blog.html?post=docker-compose-service-discovery)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
