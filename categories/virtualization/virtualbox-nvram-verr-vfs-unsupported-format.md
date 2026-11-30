# VirtualBox NVRAM Hatası: VERR_VFS_UNSUPPORTED_FORMAT

**EN** — VirtualBox NVRAM Error: VERR_VFS_UNSUPPORTED_FORMAT

- Kategori / Category — Sanallaştırma (`virtualization`)
- Etiketler / Tags — VirtualBox, Virtualization, EFI, NVRAM
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=virtualbox-nvram-verr-vfs-unsupported-format)

## Hata mesajı ve belirtiler

EFI modunda çalışan bir sanal makine başlatılmaya çalışıldığında VirtualBox "Failed to load the NVRAM store from the file (VERR_VFS_UNSUPPORTED_FORMAT)" hatasıyla açılmayı reddediyor, E_FAIL (0x80004005) sonuç kodu görülüyordu (tam hata metni aşağıdaki kod bloğundadır).

**EN** — Trying to start a VM running in EFI mode, VirtualBox refused to boot with "Failed to load the NVRAM store from the file (VERR_VFS_UNSUPPORTED_FORMAT)", showing result code E_FAIL (0x80004005) (the full error text is in the code block below).

## Ortam ve ilgili teknolojiler

VirtualBox, Virtualization, EFI, NVRAM. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

UEFI değişkenlerini saklayan .nvram dosyası bozulmuş veya VirtualBox sürüm güncellemesi sonrası eski formatla uyumsuz hale gelmişti; dosya okunamadığı için VirtualBox NVRAM sürücüsünü başlatamıyordu.

**EN** — The .nvram file, which stores UEFI variables, had become corrupted or incompatible with the old format after a VirtualBox version update; since the file couldn't be read, VirtualBox couldn't start the NVRAM driver.

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Yapılandırma, servis, erişim ve veri değişiklikleri öncesinde hedefi, yedeği ve geri dönüş yolunu doğrulayın.

Sanal disk verilerine dokunmadan çözüldü: VirtualBox ve ilgili sanal makine tamamen kapatıldıktan sonra makinenin klasöründeki (Windows'ta C:\Users\<Kullanıcı>\VirtualBox VMs\<Makine>\, Linux/macOS'ta ~/VirtualBox VMs/<Makine>/) .nvram uzantılı dosya bulunup silindi (istenirse önce .nvram.old olarak yedeklendi). VirtualBox tekrar açılıp makine başlatıldığında eksik NVRAM dosyasını otomatik ve temiz şekilde yeniden oluşturdu, makine normal şekilde açıldı. Sorun devam ederse Extension Pack sürümünün VirtualBox ana sürümüyle eşleştiği ve VM klasöründe okuma/yazma izni olduğu kontrol edilmelidir.

**EN** — Solved without touching the virtual disk data: after fully closing VirtualBox and the affected VM, the .nvram file in the machine's folder (C:\Users\<user>\VirtualBox VMs\<machine>\ on Windows, ~/VirtualBox VMs/<machine>/ on Linux/macOS) was located and deleted (optionally backed up first as .nvram.old). Reopening VirtualBox and starting the machine caused it to regenerate a clean NVRAM file automatically, and the machine booted normally. If the issue persists, check that the Extension Pack version matches the main VirtualBox version and that you have read/write permission on the VM folder.

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[VirtualBox NVRAM Hatası: VERR_VFS_UNSUPPORTED_FORMAT](https://seyfullahbilgic.com/blog.html?post=virtualbox-nvram-verr-vfs-unsupported-format)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
