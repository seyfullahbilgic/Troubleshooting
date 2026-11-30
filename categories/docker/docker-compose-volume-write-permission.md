# Docker Compose volume yazma izni sorunu

**EN** — Docker Compose volume write permission issue

- Kategori / Category — Docker (`docker`)
- Etiketler / Tags — Docker
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/docker-lab/blob/main/README.md#troubleshoot)

## Hata mesajı ve belirtiler

Non-root servis volume'a yazamıyor.

**EN** — The non-root service cannot write to its volume.

## Ortam ve ilgili teknolojiler

Docker. Yalıtılmış portföy laboratuvarı.

## Kök neden

Volume izinleri laboratuvarın runtime UID 10001 değerine uygun olmayabilir.

**EN** — Volume permissions may not allow writes by the lab runtime UID 10001.

## Teşhis komutları

```bash
docker compose exec web id -u
docker compose exec web ls -ld /data
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Çalışan UID ve mount izinlerini karşılaştır. Volume'u hedef UID ile yazılabilir hale getir ve yeniden oluşturma sonrası sayacın korunduğunu doğrula. Volume silme veriyi kaybettirir.

**EN** — Compare the running UID and mount permissions. Make the volume writable by the intended UID and verify the counter survives recreation. Removing the volume destroys data.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Docker Compose volume yazma izni sorunu](https://seyfullahbilgic.com/blog.html?post=docker-compose-volume-write-permission)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
