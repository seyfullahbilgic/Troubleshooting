# VirtualBox "Document is empty" Hatası (E_FAIL 0x80004005)

**EN** — VirtualBox "Document is empty" Error (E_FAIL 0x80004005)

- Kategori / Category — Sanallaştırma (`virtualization`)
- Etiketler / Tags — VirtualBox, Virtualization, Snapshot
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=virtualbox-document-is-empty-e-fail)

## Hata mesajı ve belirtiler

VirtualBox'ta bir sanal makine başlatılmaya çalışıldığında "Document is empty" hatası alınıyor, makine hiç açılmıyordu. Hata detaylarında .vbox dosyasının 1. satır, 0. sütununda boş olduğu ve E_FAIL (0x80004005) sonuç kodu görülüyordu (tam hata metni aşağıdaki kod bloğundadır).

**EN** — Trying to start a VM in VirtualBox threw a "Document is empty" error and the machine wouldn't open at all. The error details showed the .vbox file was empty at line 1, column 0, with result code E_FAIL (0x80004005) (the full error text is in the code block below).

## Ortam ve ilgili teknolojiler

VirtualBox, Virtualization, Snapshot. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

Sistemin ani kapanması (elektrik kesintisi, mavi ekran vb.) veya bir disk hatası, VirtualBox'ın XML tabanlı .vbox ayar dosyasını kaydederken yazma işlemini yarıda bırakmış ve dosya 0 KB olarak bozulmuştu.

**EN** — An unexpected system shutdown (power outage, blue screen, etc.) or a disk error interrupted VirtualBox while it was writing the XML-based .vbox settings file, leaving it corrupted at 0 KB.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

İki yöntemle çözüldü. Yöntem 1 (önerilen): VirtualBox tamamen kapatıldı, ilgili VM klasöründeki hatalı 0 KB'lık .vbox dosyası silindi, VirtualBox'ın otomatik oluşturduğu .vbox-prev yedek dosyasının adındaki '-prev' ifadesi kaldırılarak dosya .vbox olarak yeniden adlandırıldı; VirtualBox tekrar açıldığında makine sorunsuz görüntülendi. Yedek dosya da bozuksa Yöntem 2 kullanıldı: hatalı makine VirtualBox listesinden 'Yalnızca listeden sil' seçeneğiyle (dosyalar silinmeden) kaldırıldı, aynı isim ve işletim sistemi türüyle yeni bir makine oluşturuldu ve 'Var olan bir sanal sabit disk dosyasını kullan' seçeneğiyle orijinal .vdi dosyası bağlanarak veri kaybı olmadan makine yeniden ayağa kaldırıldı. Önlem olarak önemli işlemlerden sonra Snapshot alınması ve sanal makine açıkken ana bilgisayarın aniden kapatılmaması öneriliyor.

**EN** — Solved with two methods. Method 1 (recommended): VirtualBox was fully closed, the corrupted 0 KB .vbox file in the VM's folder was deleted, and VirtualBox's auto-generated .vbox-prev backup file was renamed by removing the '-prev' suffix so it became the new .vbox file; the machine showed up fine after reopening VirtualBox. When the backup was also corrupted, Method 2 was used instead: the broken machine was removed from the VirtualBox list using 'Remove only' (without deleting files), a new machine was created with the same name and OS type, and the original .vdi file was reattached via 'Use an existing virtual hard disk file', bringing the machine back up without any data loss. As a precaution, taking a Snapshot after important operations and avoiding abrupt host shutdowns while a VM is running is recommended going forward.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[VirtualBox "Document is empty" Hatası (E_FAIL 0x80004005)](https://seyfullahbilgic.com/blog.html?post=virtualbox-document-is-empty-e-fail)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
