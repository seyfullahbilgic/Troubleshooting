# SharePoint & OneDrive - Yeniden Aktif Edilen Hesaplarda Erişim Sorunu

**EN** — SharePoint & OneDrive - Access Issues on Reactivated Accounts

- Kategori / Category — Sistem (`system`)
- Etiketler / Tags — SharePoint, OneDrive, Microsoft 365, PowerShell
- Yayın durumu — Yayımlanmış çözüm

## Kaynak

- [Kaynak ](https://seyfullahbilgic.com/blog.html?post=sharepoint-onedrive-reactivated-account-access)
- [İlgili public depo veya belge ](https://github.com/seyfullahbilgic/sharepoint-onedrive-access-fixer)

## Hata mesajı ve belirtiler

Bir kullanıcı hesabı Microsoft 365'te önce pasif (disabled) duruma getirilip daha sonra tekrar aktif edildiğinde, SharePoint ve OneDrive üzerinde daha önce paylaşılmış dosya/klasörlere erişimde "Access Denied" benzeri hatalar alınmaya başlıyordu. Kullanıcının Azure AD'deki hesabı ve grup üyelikleri doğru görünmesine rağmen sorun devam ediyordu.

**EN** — When a user account in Microsoft 365 was first disabled and later reactivated, "Access Denied"-style errors started appearing when accessing previously shared files/folders on SharePoint and OneDrive. The problem persisted even though the user's Azure AD account and group memberships looked correct.

## Ortam ve ilgili teknolojiler

SharePoint, OneDrive, Microsoft 365, PowerShell. Ayrıntılı ortam ve sürüm bilgisi kaynakta verildiği kadarıyla aşağıda yer alır.

## Kök neden

SharePoint/OneDrive her site koleksiyonunda kullanıcıları kendi "User Information List" (People.aspx) önbelleğinde eski SID/Identity bilgisiyle tutar. Hesap pasif edilip yeniden aktif edildiğinde Azure AD tarafında kimlik güncellenmiş olsa da, site koleksiyonlarındaki bu önbellek eski kimlikle eşleşmeye devam ettiği için erişim reddi yaşanır (User Profile Mismatch).

**EN** — SharePoint/OneDrive caches each user in a site collection's own "User Information List" (People.aspx) using the old SID/identity. Even though the identity is refreshed on the Azure AD side once the account is reactivated, this per-site-collection cache keeps matching the stale identity, causing access to be denied (a user profile mismatch).

## Teşhis komutları

Belirtilmemiş.

## Çözüm adımları

> **Dikkat** — Remove-SPOUser kullanıcı yetkilerini kaldırabilir. Önce tek bir siteyle kapsamı doğrulayın ve izinleri kaydedin.

SharePoint Online Management Shell üzerinden tüm site koleksiyonları taranarak, sorunlu kullanıcının her site koleksiyonundaki eski profil kaydı Remove-SPOUser ile temizlendi; kullanıcı bir sonraki erişiminde SharePoint tarafından güncel kimlikle otomatik olarak yeniden eklendi ve erişim sorunu çözüldü. Yüzlerce siteyi tek tek elle yapmak yerine bu süreci otomatikleştiren bir PowerShell script'i (Fix-OneDriveAccess.ps1) yazıldı: SharePoint Admin yetkisiyle bağlanıp Get-SPOSite -Limit All ile tüm siteleri listeliyor ve her birinde Remove-SPOUser çalıştırıyor.<br><br>Script ve tam kaynak: <a href="https://github.com/seyfullahbilgic/sharepoint-onedrive-access-fixer" target="_blank" rel="noopener">GitHub - sharepoint-onedrive-access-fixer</a>

**EN** — All site collections were scanned via SharePoint Online Management Shell, and the affected user's stale profile record was removed from each one with Remove-SPOUser; on their next access, SharePoint automatically re-added the user with the current identity, resolving the access issue. Instead of doing this manually across hundreds of sites, a PowerShell script (Fix-OneDriveAccess.ps1) was written to automate it: it connects with SharePoint Admin rights, lists every site with Get-SPOSite -Limit All, and runs Remove-SPOUser against each one.<br><br>Script and full source: <a href="https://github.com/seyfullahbilgic/sharepoint-onedrive-access-fixer" target="_blank" rel="noopener">GitHub - sharepoint-onedrive-access-fixer</a>

## Doğrulama

Belirtilmemiş.

**EN** — Unspecified.

## Önleyici tedbirler

Belirtilmemiş.

## İlgili dokümanlar

- [Çözümler arşivi](https://seyfullahbilgic.com/blog.html)

## Website URL

[SharePoint & OneDrive - Yeniden Aktif Edilen Hesaplarda Erişim Sorunu](https://seyfullahbilgic.com/blog.html?post=sharepoint-onedrive-reactivated-account-access)

## Son doğrulama durumu

Doğrulanmadı. Teknik adımlar bu aktarımda yeniden çalıştırılmadı.
