# Wazuh Dashboard'da 'illegal_argument_exception' Hatasının Çözümü

**EN** — Fixing Wazuh Dashboard's 'illegal_argument_exception' Error

- Kategori / Category — Güvenlik (`security`)
- Etiketler / Tags — Wazuh, OpenSearch, SIEM, Monitoring
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=wazuh-dashboard-illegal-argument-exception)
- [İlgili public depo veya belge ](https://github.com/seyfullahbilgic/Wazuh-Mapping-Fix)

## Hata mesajı ve belirtiler

Wazuh Dashboard'ta bazı görselleştirmeler yüklenirken ve manager.name/agent.name gibi alanlara göre sıralama yapılırken "illegal_argument_exception: Text fields are not optimised for operations that require per-document field data..." hatası alınıyor, etkilenen paneller boş kalıyordu.

**EN** — Certain Wazuh Dashboard visualizations failed to load, and sorting by fields like manager.name/agent.name threw "illegal_argument_exception: Text fields are not optimised for operations that require per-document field data...", leaving the affected panels empty.

## Ortam ve ilgili teknolojiler

Wazuh, OpenSearch, SIEM, Monitoring. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

manager.name gibi alanların keyword tipinde olması beklenirken, yüklenen özel index şablonları veya bir sistem güncellemesi sonrası OpenSearch bu alanları text tipine dönüştürmüştü. Text tipi alanlar varsayılan olarak aggregation/sorting için gereken fielddata desteğine sahip değildir.

**EN** — While fields like manager.name were expected to be of type keyword, after custom index templates or a system update OpenSearch had converted them to type text. Text-type fields don't support the fielddata required for aggregation/sorting by default.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Sorun iki aşamada çözüldü: (1) priority:500 ile öncelikli bir index template tanımlanarak bundan sonra oluşacak wazuh-alerts-4.x-* indexlerinde manager.name alanının keyword olarak eşlenmesi garanti altına alındı. (2) Zaten var olan indexlerde manager.name alanına geçici olarak fielddata:true eklenerek mevcut veriler üzerinde de sıralama/aggregation çalışır hale getirildi. Son olarak Stack Management > Index Patterns üzerinden wazuh-alerts-* pattern'i için 'Refresh field list' yapılarak Dashboard'un düzeltilmiş alan tiplerini tanıması sağlandı. Adımların tamamı ve güncel script <a href="https://github.com/seyfullahbilgic/Wazuh-Mapping-Fix" target="_blank" rel="noopener">Wazuh-Mapping-Fix reposunda</a> paylaşılmıştır.

**EN** — Solved in two phases: (1) A high-priority (priority: 500) index template was created to guarantee that manager.name is mapped as keyword in all future wazuh-alerts-4.x-* indices. (2) On already-existing indices, fielddata:true was temporarily enabled on manager.name so sorting/aggregation would also work on existing data. Finally, 'Refresh field list' was run for the wazuh-alerts-* index pattern under Stack Management > Index Patterns so the Dashboard would pick up the corrected field types. The full steps and an up-to-date script are shared in the <a href="https://github.com/seyfullahbilgic/Wazuh-Mapping-Fix" target="_blank" rel="noopener">Wazuh-Mapping-Fix repository</a>.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[Wazuh Dashboard'da 'illegal_argument_exception' Hatasının Çözümü](https://seyfullahbilgic.com/blog.html?post=wazuh-dashboard-illegal-argument-exception)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
