# Apple Silicon Mac'lerde Endpoint Central Ajanı 'Bad CPU type' Hatası

**EN** — Endpoint Central Agent 'Bad CPU Type' Error on Apple Silicon Macs

- Kategori / Category — Güvenlik (`security`)
- Etiketler / Tags — Endpoint Central, macOS, Apple Silicon
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=endpoint-central-macos-apple-silicon-agent)
- [İlgili public depo veya belge ](https://github.com/seyfullahbilgic/ManageEngine-Endpoint-Central-macOS-Apple-Silicon-Agent-Installation-Guide)

## Hata mesajı ve belirtiler

Apple Silicon (M1/M2/M3) Mac'lere ManageEngine Endpoint Central ajanı kurulurken terminalde "Bad CPU type in executable" hatası alınıyor, ajan hiç çalışmıyor ve cihaz konsola kayıt olamıyordu.

**EN** — Installing the ManageEngine Endpoint Central agent on Apple Silicon (M1/M2/M3) Macs threw a "Bad CPU type in executable" error in the terminal; the agent wouldn't run at all and the device couldn't register with the console.

## Ortam ve ilgili teknolojiler

Endpoint Central, macOS, Apple Silicon. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Kullanılan Endpoint Central sunucu sürümü eski olduğu için yalnızca x86_64 (Intel) mimarisi için derlenmiş ajan paketi üretiyordu. ARM64 mimarili Apple Silicon işlemciler bu binary'i doğrudan çalıştıramadığından kurulum başarısız oluyordu.

**EN** — The Endpoint Central server version in use was old enough that it only generated agent packages compiled for x86_64 (Intel) architecture. ARM64-based Apple Silicon chips can't run that binary directly, so the installation failed.

## Teşhis komutları

```bash
arch -x86_64 /usr/bin/true
```

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Kalıcı çözüm sunucuyu ARM64 ajan üretebilen Build 11.2+ sürümüne yükseltmek olmakla birlikte, kısa vadede Rosetta 2 çeviri katmanı kuruldu: softwareupdate ile Rosetta 2 yüklendi ve arch -x86_64 ile doğrulandı. Ardından .zip paketi açılıp UEMS_MacAgent.pkg çalıştırıldı, dcagenttrayicon ile sunucuyla iletişim tetiklendi. Son olarak macOS Gizlilik ayarlarından Full Disk Access ve Login Items (arka plan) izinleri ajana verilerek kurulum tamamlandı. Adımların tam listesi ve güncellemeler <a href="https://github.com/seyfullahbilgic/ManageEngine-Endpoint-Central-macOS-Apple-Silicon-Agent-Installation-Guide" target="_blank" rel="noopener">bu rehber reposunda</a> paylaşılmıştır.

**EN** — The permanent fix is upgrading the server to Build 11.2+, which produces native ARM64 agents, but as a short-term fix the Rosetta 2 translation layer was installed: Rosetta 2 was installed via softwareupdate and verified with arch -x86_64. The .zip package was then extracted and UEMS_MacAgent.pkg was run, and dcagenttrayicon was used to trigger communication with the server. Finally, Full Disk Access and Login Items (background) permissions were granted to the agent under macOS Privacy & Security settings to complete the setup. The full step list and updates are shared in <a href="https://github.com/seyfullahbilgic/ManageEngine-Endpoint-Central-macOS-Apple-Silicon-Agent-Installation-Guide" target="_blank" rel="noopener">this guide repository</a>.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Apple Silicon Mac'lerde Endpoint Central Ajanı 'Bad CPU type' Hatası](https://seyfullahbilgic.com/blog.html?post=endpoint-central-macos-apple-silicon-agent)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
