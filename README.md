# Troubleshooting

DevOps ve IT altyapısı sorun giderme arşivi. Yayımlanmış vaka çözümleri ve yeniden üretilebilir portföy lab senaryoları sabit slug ile tutulur.

- [Web sitesi Çözümler arşivi](https://seyfullahbilgic.com/blog.html)
- [Makine tarafından okunabilir indeks](index.json)
- [Kaynak envanteri](inventory.json)
- [12 taslak](drafts)

GitHub dosya aramasında slug, ürün veya hata mesajını arayın. Kategori içinde ilgili Markdown dosyasını açarak kaynak ve doğrulama durumunu inceleyin.

| Kategori | Makale |
| --- | ---: |
| [Sistem](#system) | 4 |
| [Ağ](#network) | 3 |
| [Sanallaştırma](#virtualization) | 3 |
| [Güvenlik](#security) | 4 |
| [Yedekleme](#backup) | 1 |
| [E-posta](#email) | 1 |
| [Veritabanı](#database) | 1 |
| [Kubernetes](#kubernetes) | 5 |
| [Docker](#docker) | 2 |
| [Observability](#observability) | 3 |
| [Monitoring](#monitoring) | 2 |
| [Terraform](#terraform) | 1 |

<a id="system"></a>

## Sistem

- [Domain Controller Arızası Sonrası FSMO Rollerinin Kurtarılması](categories/system/ad-fsmo-role-recovery.md)
- [Group Policy'lerin İstemcilere Uygulanmaması Sorunu](categories/system/gpo-not-applying-clients.md)
- [Linux Sunucuda Log Dosyalarının Diski Doldurması](categories/system/linux-disk-full-log-rotation.md)
- [SharePoint & OneDrive - Yeniden Aktif Edilen Hesaplarda Erişim Sorunu](categories/system/sharepoint-onedrive-reactivated-account-access.md)

<a id="network"></a>

## Ağ

- [Fortigate Site-to-Site VPN Phase 2 Uyuşmazlığı](categories/network/fortigate-ipsec-phase2-mismatch.md)
- [Mikrotik Router'da Ani Yüksek CPU Kullanımı](categories/network/mikrotik-high-cpu-winbox.md)
- [Sunucu Taşıma Sonrası İç Ağda DNS Çözümleme Sorunları](categories/network/dns-resolution-after-migration.md)

<a id="virtualization"></a>

## Sanallaştırma

- [VMware HA Cluster'ta Host Isolation Hatası](categories/virtualization/vmware-ha-cluster-sorunu.md)
- [VirtualBox "Document is empty" Hatası (E_FAIL 0x80004005)](categories/virtualization/virtualbox-document-is-empty-e-fail.md)
- [VirtualBox NVRAM Hatası: VERR_VFS_UNSUPPORTED_FORMAT](categories/virtualization/virtualbox-nvram-verr-vfs-unsupported-format.md)

<a id="security"></a>

## Güvenlik

- [Endpoint Central Ajanlarının Sunucuyla İletişim Kesmesi](categories/security/endpoint-central-agent-offline.md)
- [Wazuh Dashboard'da 'illegal_argument_exception' Hatasının Çözümü](categories/security/wazuh-dashboard-illegal-argument-exception.md)
- [Apple Silicon Mac'lerde Endpoint Central Ajanı 'Bad CPU type' Hatası](categories/security/endpoint-central-macos-apple-silicon-agent.md)
- [Cloudflare'de TLS 1.0/1.1 Kapalı Ama SSL Labs Hâlâ "Açık" Gösteriyor](categories/security/ssllabs-cache-eski-tls-sonucu.md)

<a id="backup"></a>

## Yedekleme

- [Veeam Yedekleme İşlerinin VSS Hatasıyla Başarısız Olması](categories/backup/veeam-backup-vss-failure.md)

<a id="email"></a>

## E-posta

- [Exchange Sunucusunda Mail Kuyruğunun Tıkanması](categories/email/exchange-mail-queue-stuck.md)

<a id="database"></a>

## Veritabanı

- [SQL Server Veritabanının 'Suspect' Duruma Düşmesi](categories/database/sql-server-suspect-database.md)

<a id="kubernetes"></a>

## Kubernetes

- [Kubernetes CrashLoopBackOff teşhisi](categories/kubernetes/kubernetes-crashloopbackoff.md)
- [Kubernetes ImagePullBackOff teşhisi](categories/kubernetes/kubernetes-imagepullbackoff.md)
- [Kubernetes Service DNS ve HTTP erişimi](categories/kubernetes/kubernetes-service-dns-http.md)
- [Kubernetes Deployment sürümünü geri alma](categories/kubernetes/kubernetes-rollout-rollback.md)
- [Kubernetes RBAC ve NetworkPolicy erişim teşhisi](categories/kubernetes/kubernetes-rbac-networkpolicy-access.md)

<a id="docker"></a>

## Docker

- [Docker Compose servis adıyla erişim sorunu](categories/docker/docker-compose-service-discovery.md)
- [Docker Compose volume yazma izni sorunu](categories/docker/docker-compose-volume-write-permission.md)

<a id="observability"></a>

## Observability

- [OpenTelemetry trace'lerinin Jaeger'da görünmemesi](categories/observability/otel-missing-jaeger-traces.md)
- [Elasticsearch'te uygulama loglarının bulunamaması](categories/observability/elastic-missing-application-logs.md)
- [HTTP hata artışını trace ve log ile inceleme](categories/observability/otel-error-spike-correlation.md)

<a id="monitoring"></a>

## Monitoring

- [Prometheus scrape kesintisini teşhis etme](categories/monitoring/prometheus-scrape-outage.md)
- [Prometheus ile gecikme artışını inceleme](categories/monitoring/prometheus-latency-regression.md)

<a id="terraform"></a>

## Terraform

- [Terraform port değişkeni doğrulama hatası](categories/terraform/terraform-variable-validation-port.md)

## Yeni çözüm ekleme

1. Kategori ve slug için indeksi kontrol edin. Var olan çözümün slug değerini koruyun.
2. Aynı kategorideki bir Markdown makalesini örnek alın. TR ve EN başlıkları, belirtileri, kaynağı, ortamı, teşhisi, çözümü ve doğrulama durumunu ekleyin.
3. Yayımlanabilir içeriği `categories/` altında, taslağı `drafts/` altında tutun. `index.json` kaydını güncelleyin ve değişikliği PR ile incelemeye açın.

Gerçek kimlik bilgisi, müşteri veya kurum adı, sunucu adı, IP ve özel yapılandırma eklemeyin. Riskli adımların etkisini, kapsamını ve geri dönüş yolunu yazın. Kaynakta eksik bilgi varsa açıkça belirtin.

## Kaynak önceliği

GitHub Markdown merkezi dokümantasyon kaynağıdır. Web sitesinde mevcut makaleler için Supabase yayımlama durumu ve içerik önceliklidir. Anonimleştirilen DNS makalesi mevcut site davranışı gereği yerel kayıttan sunulur. Supabase erişilemediğinde site yerel arşivi kullanır. GitHub kaynaklı lab ekleri ayrı JSON çıktısıyla, yalnızca slug boşsa gösterilir. Üretim verisi senkronizasyon aracı tarafından yazılmaz.

Bu geçişte yerel JSON ile Supabase'deki 17 aynı slug eşleştirildi. Wazuh, macOS ajanı ve SharePoint/OneDrive belgeleri mevcut üç kayda ek kaynak oldu. Tarihsel `Virtualization` dosyası boştu.
