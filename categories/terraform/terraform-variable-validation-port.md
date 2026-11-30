# Terraform port değişkeni doğrulama hatası

**EN** — Terraform port variable validation failure

- Kategori / Category — Terraform (`terraform`)
- Etiketler / Tags — Terraform
- Yayın durumu — Lab senaryosu

## Kaynak

- [Kaynak ](https://github.com/seyfullahbilgic/terraform-lab/blob/main/README.md#walkthrough)

## Hata mesajı ve belirtiler

terraform plan port=80 girdisini reddeder.

**EN** — terraform plan rejects the input port=80.

## Ortam ve ilgili teknolojiler

Terraform. Yalıtılmış portföy laboratuvarı.

## Kök neden

Laboratuvar modülünün değişken doğrulama kuralı bu değeri kabul etmez.

**EN** — The lab module's variable validation rule rejects that value.

## Teşhis komutları

```bash
terraform validate
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Değişken kuralını incele ve izin verilen bir port gir. Önce doğrulamayı, ardından yeni planı çalıştır ve planı gözden geçir.

**EN** — Inspect the variable rule and supply an allowed port. Run validation, generate a new plan, and review it.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Terraform port değişkeni doğrulama hatası](https://seyfullahbilgic.com/blog.html?post=terraform-variable-validation-port)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
