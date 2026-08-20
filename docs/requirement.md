# Tempo — Ürün Gereksinim Dokümanı (Taslak)

> Ürün: **Tempo**
> Durum: Taslak · Son güncelleme: 2026-07-24
> Kaynak: Serdar & Servet (fizyoterapist / personal trainer) görüşmesi
> Mimari/teknoloji ayrıntısı: [architecture.md](./architecture.md)

Bu doküman, birden fazla antrenörün ve onların üyelerinin bir araya geldiği,
takvim/randevu odaklı bir mobil platformun (+ web admin paneli) ilk
gereksinimlerini toplar. İleride detaylandırılacak ("v2'de böleceğiz") alanlar
açıkça işaretlenmiştir.

---

## 1. Amaç ve Kapsam

Antrenörlerin (fizyoterapist / personal trainer) çalışma takvimlerini toplu
şekilde tanımlayabildiği; üyelerin bu uygunluklara göre randevu (seans)
rezerve edebildiği çok-kiracılı (multi-tenant) bir sistem.

- **Mobil uygulama:** Hem antrenör hem üye aynı uygulamadan giriş yapar; rolüne
  göre farklı ekranlar görür.
- **Web admin paneli:** İşletmeleri, üyeleri, antrenörleri, lokasyonları ve
  admin kullanıcılarını yöneten üst seviye panel. **Tüm tanım/CRUD yönetimi
  admin panelindedir**; antrenör mobilde yalnızca kendi takvimini ve
  paketlerini yönetir.
- Her şey bir **işletme** (tenant) altında yaşar; farklı işletmelerin verileri
  birbirinden izoledir.

---

## 2. Terminoloji

| Kavram | Seçilen terim | Alternatifler |
|---|---|---|
| Eğitmen | **Antrenör** (Trainer) | Eğitmen, Koç |
| "Öğrenci" | **Üye** (Member) | Danışan, Sporcu, Katılımcı |
| "Firma" | **İşletme** (Tenant) | Stüdyo, Merkez, Salon |
| Çalışma yeri | **Lokasyon** (Location) | Şube, Mekan |
| Uygunluk kaydı | **Uygunluk Saati** (Available Hour) | Slot |
| Randevu | **Seans** (Reservation) | Randevu, Rezervasyon |
| Antrenör-işletme bağı | **Antrenör Ataması** (Trainer Assignment) | — |
| Üye-işletme bağı | **Üyelik** (Membership) | Enrollment |
| Ders paketi | **Paket** (Package) | Ders Paketi |
| Üyenin paket alması | **Paket Alımı** (Package Purchase) | Talep |

> Not: **Üye ve Antrenör ayrı entity'lerdir** — bir üye antrenör olamaz, bir
> antrenör üye olamaz; rol kavramı yoktur (bkz. §4).

---

## 3. Roller ve Erişim

### 3.1 Admin Panel Kullanıcısı ve Roller
- Web admin panelinden **kullanıcı adı + şifre** ile giriş yapar (§5).
- Şifresini unutursa **"Şifremi unuttum"** akışıyla e-posta üzerinden sıfırlar
  (§5.1).
- **Rol modeli:** Her kullanıcının **tam olarak bir rolü** vardır (kullanıcı
  yaratılırken seçilir, §5.3). İki sabit rol tanımlıdır:
  - **Admin:** Tüm işletmeleri, antrenörleri, üyeleri ve lokasyonları görür ve
    yönetir. Listeleme ekranlarında **işletme filtresi** ve diğer önemli
    alanlarda filtreleme bulunur. Fiziksel **silme** yetkisi vardır (§5.5,
    §5.6).
  - **İşletme Yöneticisi (EN: Business Manager):** Kullanıcı yaratılırken
    ayrıca **yetkili olacağı işletme** seçilir. Login olduğunda rolünden
    tanınır (ileride farklı alanlarda da kullanılabilir); dashboard
    istatistikleri ve gördüğü antrenör/üye/lokasyonlar **yalnızca kendi
    işletmesiyle bağlantılı** olanlardır. Silme yerine **işletmeden çıkartma**
    yapar (§5.5, §5.6).
- Bootstrap `root` kullanıcısı **Admin** rolündedir.
- **İşletme yaratma/düzenleme/silme, admin kullanıcı yönetimi ve sistem
  ayarları yalnızca Admin rolündedir** (§5.4, §5.3, §5.7).
- Roller **sabittir**; özelleştirilebilir rol/yetki tanımlama v1 kapsamı
  dışındadır (§15).

### 3.2 Antrenör (Trainer)
Antrenörün fonksiyonları **kendi takvimini ve paketlerini oluşturmak/yönetmekle**
sınırlıdır; tanım yönetimi (üye, antrenör, lokasyon, işletme) admin panelindedir.

- Mobil uygulamadan giriş yapar (e-posta + e-posta OTP, bkz. §12).
- **Birden fazla işletmede** çalışabilir (antrenör ataması, §4); takviminde tüm
  işletmelerindeki slot/seansları görür.
- Kendi takvim uygunluklarını **toplu** olarak tanımlar (bkz. §6).
- Oluşturduğu uygunluk (slot) kayıtlarını silebilir (kısıt için §9).
- Gelen **rezervasyon isteklerini** görür; **kabul eder** veya bir **neden
  (reason) belirterek reddeder** (§7).
- **Otomatik kabul (auto-accept)** toggle'ını kendi profil sayfasından yönetir
  (§3.5, §7).
- Rezervasyonları iptal edebilir (üyeye push bildirimi gider, §11).
- **Paket tanımlar** (ör. onlu/yirmili/otuzlu paket); paketlerini listeler,
  **aktif/pasif** durumlarını yönetir (§8).
- Paketlerini alan üyeleri görür; her alım için **ödendi/ödenmedi** toggle'ını
  işaretleyerek ödeme takibi yapar (§8.3).
- Seanslarındaki üyelerin bilgilerini (fiziksel kısıtlama, ödev) **görüntüler**
  (düzenleme admin panelindedir).
- Uygulama dilini sağ üstten değiştirebilir; login'de bu tercih profiline
  kaydedilir ve push bildirimlerini bu dilde alır (§13).
- **Profilim** ekranından temel bilgilerini (ad-soyad, telefon, e-posta)
  görüntüler ve değiştirebilir (§10.7).
- Kendi profil ayarlarını yönetir (bkz. §3.5).
- Push alır: yeni rezervasyon isteği, üye iptali, paket alımı (§11).

### 3.3 Üye (Member)
- Mobil uygulamadan giriş yapar (telefon + e-posta OTP, bkz. §12).
- Üyesi olduğu işletmede çalışan **tüm antrenörleri görür**; **tek antrenöre
  bağımlılık yoktur**.
- Antrenörlerin **aktif paketlerini** görüntüler; bir paketi **"Talep Et"**
  düğmesi ile alır (uygulama içinde ödeme yoktur, §8).
- **Rezervasyon paket şartına bağlıdır:** Üye, yalnızca **paketini aldığı**
  antrenörlerin uygunluk saatlerini görür ve rezervasyon isteği gönderebilir
  (§7.1, §8.4).
- Seçtiği antrenörün uygun saatine **rezervasyon isteği** gönderir; istek
  antrenör tarafından **kabul/red** edilir (veya otomatik kabul edilir) (§7).
  Kabul anında paketindeki **kalan ders sayısı 1 azalır** (§8.4).
- Kendi takviminde rezervasyonlarını **durumlarıyla** (bekliyor / onaylı /
  reddedildi / iptal) görür.
- Login sonrası **aldığı paketleri** (toplam/kalan ders sayısıyla), paketini
  aldığı (kendisine atalı) **antrenörleri** ve **planlanmış derslerini**
  görüntüler (§10.5); paket detayında **geçmiş derslerini** görür.
- **Aktivitelerim** menüsünden tüm derslerini paket, antrenör, lokasyon,
  tarih ve slot bilgisiyle listeler (§10.6).
- **Profilim** ekranından temel bilgilerini (ad-soyad, telefon, e-posta)
  görüntüler ve değiştirebilir (§10.7).
- Antrenör başına aktif olarak en fazla **2 seans** rezerve edebilir (limit
  antrenör ayarına bağlı, §7).
- Rezervasyonunu iptal edebilir (aynı gün kuralı için bkz. §9); iptalde
  antrenöre push bildirimi gider (§11).
- Uygulama dilini sağ üstten değiştirebilir; tercih **üye kaydında
  (profilinde)** tutulur ve push bildirimleri bu dilde alır (§13).
- Ertesi gün onaylı seansı için hatırlatma bildirimi alır (§11).

### 3.4 Kimlik tekilliği
- **Üye kimliği globaldir** (telefon + e-posta): aynı üye birden fazla
  işletmede ayrı **Üyelik** kayıtlarıyla var olabilir.
- **Antrenör kimliği globaldir** (e-posta): aynı antrenör birden fazla
  işletmede ayrı **Antrenör Ataması** ile çalışabilir.
- Üye ve Antrenör **ayrı entity'lerdir**; aralarında ortak "kişi/rol" kavramı
  yoktur.

### 3.5 Antrenör Profil Ayarları
| Ayar | Varsayılan | Açıklama |
|---|---|---|
| Maksimum aktif seans limiti | 2 | Üye başına aynı anda kaç yaklaşan seans olabilir (antrenör başına) |
| Slot süresi | 60 dk | Uygunluk üretiminde kullanılan seans uzunluğu |
| Aynı gün iptale izin | Kapalı | Üye, onaylı seansı aynı gün iptal edebilir mi |
| Otomatik kabul (auto-accept) | Kapalı | Açıkken gelen rezervasyon istekleri onaysız, otomatik kabul edilir (§7) |

> Not: Antrenör ayarları **antrenöre globaldir** (işletme başına ayrışmaz).

---

## 4. Çok-Kiracılılık (Multi-tenancy) ve Veri Modeli Notları

Temel kurallar:
- **Üye ve Antrenör ayrı, global entity'lerdir** — rol kavramı yoktur.
- İşletmeye bağ, ayrı ilişki kayıtlarıyla kurulur: üye için **Üyelik**,
  antrenör için **Antrenör Ataması**. Her ikisi de **N:N**'dir (bir üye birden
  fazla işletmede üye, bir antrenör birden fazla işletmede çalışan olabilir).

Önerilen kavramsal entity'ler:

- **AdminKullanıcı (AdminUser)** — Web admin paneli kullanıcısı.
  - Alanlar: kullanıcı adı, ad, soyad, e-posta, telefon, şifre (**hash'li**),
    **rol** (`Admin` | `İşletme Yöneticisi`), **işletme referansı** (yalnızca
    İşletme Yöneticisi rolünde zorunlu, §3.1).
  - Giriş: kullanıcı adı + şifre (§12). Bootstrap kullanıcı: `root`
    (**Admin** rolünde, §5.1).

- **Şifre Sıfırlama Token'ı (PasswordResetToken)** — Admin "şifremi unuttum"
  akışı için tek kullanımlık, süreli token (§5.1).

- **Üye (Member)** — Global tekil üye kimliği.
  - Kimlik anahtarı: telefon + e-posta.
  - Alanlar: ad-soyad, telefon, e-posta, **dil tercihi** (TR / EN — mobil
    uygulama dilinden kaydedilir; admin panelinden yönetilmez, §13).
  - **Tekillik:** Telefon ve e-posta, üyeler arasında **unique**'tir. Her
    kayıt/güncellemede (admin paneli ve Profilim, §10.7) sistem tekillik
    kontrolü yapar; değer başka bir üyede kayıtlıysa **hata verir**.

- **Antrenör (Trainer)** — Global tekil antrenör kimliği.
  - Kimlik anahtarı: e-posta.
  - Alanlar: ad-soyad, e-posta, telefon, **dil tercihi** (TR / EN — mobil
    uygulama dilinden login sırasında kaydedilir/güncellenir, §13).
  - **Tekillik:** E-posta ve telefon, antrenörler arasında **unique**'tir.
    Her kayıt/güncellemede (admin paneli ve Profilim, §10.7) sistem tekillik
    kontrolü yapar; değer başka bir antrenörde kayıtlıysa **hata verir**.
  - Profil ayarları için bkz. §3.5.

- **İşletme (Tenant)** — Kiracı.
  - Alanlar: **yalnızca işletme adı** (isim bilgisi yeterli).
  - Altında Antrenör Atamaları, Üyelikler ve Lokasyonlar barındırır.

- **Lokasyon (Location)** — Bir işletmeye bağlı çalışma yeri.
  - **Tam olarak bir işletmeye aittir** (1:1 sahiplik; işletmeler arası
    paylaşılmaz).
  - Alanlar: ad, coğrafi koordinat `(x, y)` (enlem/boylam — Google Maps
    üzerinden pin ile seçilir, §5.4).
  - Yönetimi admin panelindedir (§5.4).

- **Antrenör Ataması (TrainerAssignment)** — Antrenör ↔ İşletme (N:N).
  - Bir antrenör birden fazla işletmede (farklı saatlerde) çalışabilir.

- **Üyelik (Membership)** — Üye ↔ İşletme (N:N) işletmeye özel kayıt.
  - **Antrenör referansı içermez** — üye, işletmedeki tüm antrenörlerden
    rezervasyon yapabilir.
  - İşletmeye özel alanlar:
    - Fiziksel kısıtlama (tek serbest metin alanı).
    - Ödev / homework (tek serbest metin alanı — v2'de parçalanacak).

- **Uygunluk Saati (Available Hour)** — Antrenörün tek slotluk uygunluğu.
  - Alanlar: antrenör, lokasyon, tarih, başlangıç saati (süre = antrenörün slot
    süresi), durum (**boş / bekliyor / rezerve**).
  - **Her gün ve her slot için ayrı kayıt** (bkz. §6).

- **Seans (Reservation)** — Bir üyenin bir Uygunluk Saati için rezervasyon
  isteği/kaydı.
  - Alanlar: üyelik, uygunluk saati, durum (**bekliyor / onaylı / reddedildi /
    iptal / geçmiş**), **red nedeni** (reddedildi ise), **hatırlatma bildirimi
    gönderildi mi** (idempotency, §11).

- **Paket (Package)** — Antrenörün tanımladığı ders paketi (§8).
  - Alanlar: antrenör, **paket adı**, **ders (seans) adedi** (rakamsal),
    **ücret tutarı** (rakamsal) + **para birimi** (**TRY | USD**),
    durum (**aktif / pasif**).
  - Ücret bilgilendirme amaçlıdır — tahsilat uygulama **dışında** gerçekleşir
    (§8.3).
  - Paket **antrenöre globaldir** (işletme başına ayrışmaz, §8.1).

- **Paket Alımı (PackagePurchase)** — Üyenin bir paketi alması (§8.2).
  - Alanlar: üyelik, paket, alım tarihi, **kalan ders sayısı** (başlangıçta
    paketin ders adedi; kabul edilen her seansta 1 azalır, §8.4),
    **ödeme durumu** (**ödendi / ödenmedi**; varsayılan **ödenmedi** —
    antrenör işaretler, §8.3).

- **Push Token (Cihaz)** — Push bildirim için cihaz token'ı; **hem üye hem
  antrenör** cihazları için tutulur.
  - Kullanıcı **ilk login olduğunda** (ve token yenilendiğinde)
    kaydedilir/güncellenir.
  - Scheduler ve olay bildirimleri bu token ile gönderilir (§11).

- **Sistem Ayarları (Settings)** — Sistem geneli anahtar/değer ayarları (tenant'a
  bağlı değildir).
  - `email_sending_enabled` (bool) — gerçek e-posta gönderimi açık/kapalı (§5.7).
  - `reminder_time` (saat, varsayılan `20:00`) — günlük hatırlatma saati
    (§5.7, §11).
  - `timezone_offset` (UTC ofseti, varsayılan `+3`) — hatırlatma ve gün
    hesapları için saat dilimi (§5.7, §13).

> Özet: İşletmeye özel üye bilgileri (kısıtlama, ödev) **Üyelik** kaydında;
> üye/antrenör kimlikleri ve **dil tercihleri** kendi global kayıtlarında
> tutulur.

---

## 5. Admin Paneli (Web)

> **Rol kuralı (tüm ekranlar için):** **Admin** rolündeki kullanıcılar tüm
> verileri görür; listeleme ekranlarında **işletme filtresi** ve diğer önemli
> alanlarda **filtreleme** bulunur. **İşletme Yöneticisi** rolündeki kullanıcılar
> yalnızca kendi işletmeleriyle bağlantılı verileri görür ve yönetir; işletme
> filtresi onlar için görünmez/sabittir (§3.1).

### 5.1 Kimlik, İlk Kurulum ve Şifre Sıfırlama
- Admin paneline **kullanıcı adı + şifre** ile giriş yapılır (OTP yok).
- Şifreler veritabanında **hash'li** tutulur.
- İlk (bootstrap) admin kullanıcısı seed ile yaratılır:
  - Kullanıcı adı: `root`
  - Şifre: `1q2w3eASD`
- **Güvenlik notu:** Bu değer yalnızca ilk kurulum içindir; ilk girişte
  değiştirilmesi önerilir.
- **Şifremi unuttum (forgot password):**
  1. Login ekranındaki "Şifremi unuttum" ile admin, kayıtlı **e-posta adresine
     sıfırlama linki** gönderilmesini ister.
  2. Linke tıklayınca açılan sayfada **yeni şifre** girilir ve kaydedilir
     (DB'de hash'li).
  3. Kayıt sonrası kullanıcı **login ekranına yönlendirilir**.
  - Sıfırlama linki tek kullanımlık ve sürelidir (PasswordResetToken, §4).
  - E-posta teslimi §5.7'deki **gerçek e-posta gönderimi** ayarına tabidir.

### 5.2 Dashboard (giriş sonrası ilk ekran)
Üç özet metrik gösterir:
- Aktif **işletme** sayısı
- Toplam **üye** sayısı
- Toplam **antrenör** sayısı

> İşletme Yöneticisi rolündeki kullanıcı için metrikler yalnızca kendi
> işletmesiyle bağlantılı verilerden hesaplanır.

### 5.3 Kullanıcı Yönetimi
- Admin panel kullanıcılarının listesi. **Yalnızca Admin rolündeki
  kullanıcılar** erişebilir (§3.1).
- **Yeni kullanıcı** yaratma.
  - Yaratma/düzenleme formunda **rol dropdown'ı**: **tam olarak bir rol**
    seçilir — **Admin** veya **İşletme Yöneticisi**.
  - **İşletme Yöneticisi** seçilirse ayrıca **yetkili olacağı işletme** listeden
    seçilir (zorunlu).
- Listeden **sil** (delete) butonu ile silme.
- **Düzenle** ile bilgileri değiştirme.
- **Şifre değiştir** butonu → açılan ekranda yeni şifre girilip kaydedilir
  (DB'de hash'li saklanır).
- Tutulan alanlar: kullanıcı adı, ad, soyad, e-posta, telefon, şifre (hash),
  rol, işletme (İşletme Yöneticisi için).
- Roller sabittir; özelleştirilebilir rol/yetki tanımlama yoktur (§15).

### 5.4 İşletme ve Lokasyon Yönetimi
- **İşletme listesi**: **yeni oluşturma / düzenleme / silme** aksiyonları.
  - İşletme için **yalnızca isim** bilgisi girilir.
  - İşletme CRUD'u **yalnızca Admin rolündedir** (§3.1); İşletme Yöneticisi
    kendi işletme tanımını değiştiremez.
- **Lokasyonlar (ayrı menü):** Admin panelinde üst menüde **ayrı bir
  "Lokasyonlar" listesi** bulunur (işletme listesinde lokasyon düğmesi
  **yoktur**); **ekle / düzenle / sil** buradan yapılır.
  - **Admin** rolü tüm lokasyonları görür; listede (antrenör/üye listelerindeki
    gibi) **işletme filtresi** bulunur.
  - **İşletme Yöneticisi** yalnızca kendi işletmesinin lokasyonlarını görür ve
    yönetir.
  - Lokasyon eklenirken **işletme seçilir** (İşletme Yöneticisi'nde otomatik
    kendi işletmesi). Her lokasyon **tam olarak bir işletmeye** aittir.
- **Lokasyon ekleme/düzenleme ekranı (Google Maps):**
  - Ekranda bir **Google Maps haritası** gösterilir; koordinat `(x, y)`
    haritaya **pin koyarak** seçilir.
  - Koordinat alanları **disabled (salt okunur)** durumdadır; pin
    koyulduğunda/taşındığında koordinat bilgisi **otomatik güncellenir**.
  - Harita üzerinde **Google Places araması** yapılabilir (aranan yer bulunup
    haritada gösterilir, oradan pin koyulur).
  - Lokasyon adı ayrıca elle girilir.
- Silme kuralları için bkz. §9.3 (kaskad yok).

### 5.5 Antrenör Yönetimi
- Admin panelinde **ayrı bir "Antrenörler" listesi** bulunur (işletmeden
  bağımsız üst menü).
- Listede **yeni yarat / düzenle** aksiyonları; Admin rolü için **işletme
  filtresi** ve önemli alanlarda filtreleme.
- Antrenör yaratılırken/düzenlenirken **çalışacağı işletme(ler) atanır**
  (Antrenör Ataması, N:N) — bir antrenör birden fazla işletmeye atanabilir.
- **Silme, role göre farklı çalışır:**
  - **Admin** rolü: **"Sil"** butonu — antrenör kaydı **fiziksel olarak
    silinir** (kaskad-yok kuralı geçerli, §9.3).
  - **İşletme Yöneticisi** rolü: "Sil" yerine **"İşletmeden Çıkart" (Remove
    from Business)** butonu — antrenörün **yalnızca kendi işletmesiyle olan
    ataması** kaldırılır; global antrenör kaydı silinmez.
- **İşletme Yöneticisi**, yalnızca kendi işletmesine atanmış antrenörleri görür;
  atamaları yalnızca **kendi işletmesi için** ekleyip kaldırabilir.
  - İşletme Yöneticisi yeni bir antrenör yarattığında, antrenörün **kendi
    işletmesiyle atama kaydı otomatik oluşturulur**.
- Antrenörler **yalnızca admin panelinden** yaratılır/yönetilir (mobilde
  antrenör yönetimi yoktur).

### 5.6 Üye Yönetimi
- Üye ekleme/yönetme işi **admin panelindedir** (antrenör üye yönetmez;
  self-servis kayıt v1'de yok).
- **Üye listesi**: **yeni yarat / düzenle** aksiyonları. Admin rolü tüm
  üyeleri görür (**işletme filtresi** ve önemli alanlarda filtreleme);
  İşletme Yöneticisi yalnızca kendi işletmesinin üyelerini görür.
- **Silme, role göre farklı çalışır** (antrenördeki mantıkla aynı, §5.5):
  - **Admin** rolü: **"Sil"** — üye kaydı fiziksel olarak silinir (§9.3).
  - **İşletme Yöneticisi** rolü: **"İşletmeden Çıkart" (Remove from
    Business)** —
    üyenin yalnızca kendi işletmesindeki **üyelik kaydı** kaldırılır; global
    üye kaydı silinmez.
- Üye eklenirken:
  - Kimlik bilgisi (telefon/e-posta ile eşleştirilir; varsa mevcut Üye'ye
    yeni üyelik bağlanır).
  - Üye olacağı **işletme** seçilir (Üyelik kaydı oluşur). İşletme Yöneticisi
    yarattığında üyelik **otomatik olarak kendi işletmesine** bağlanır.
  - Fiziksel kısıtlama alanı (tek metin).
  - Ödev alanı (tek metin).
- **Dil tercihi admin panelinden yönetilmez** — üyenin dili, üyenin mobil
  uygulamadaki kendi seçiminden gelir (§13).

### 5.7 Ayarlar
- **Yalnızca Admin rolündeki kullanıcılar** erişebilir (sistem geneli ayarlar).
- **Gerçek e-posta gönderimi** açık/kapalı seçilebilir (sistem geneli, §4).
  - **Kapalı** iken uygulama gerçek e-posta göndermez (ör. OTP e-postaları,
    şifre sıfırlama linki); geliştirme/test amaçlı loglanır. **Açık** iken
    gerçek gönderim yapılır.
  - Başlangıç değeri: **kapalı** (güvenli varsayılan).
- **Hatırlatma saati ve saat dilimi:**
  - Günlük hatırlatma bildiriminin **saati** buradan girilir (varsayılan
    **20:00**).
  - **Saat dilimi (UTC ofseti)** bilgisi de burada tutulur ve gösterilir —
    şu an **UTC+3**.
  - Scheduler bu iki ayara göre çalışır (§11); "aynı gün iptal" kuralındaki
    **gün** de bu saat dilimine göre hesaplanır (§9.1, §13).

### 5.8 Görünüm ve Dil
- Admin ekranı tasarım şablonu: **Metronic**.
- Admin paneli **çok dillidir**. Girişte varsayılan dil, kullanıcının
  **bilgisayarının (tarayıcısının) dilinden** belirlenir: Türkçe ise
  **Türkçe**, diğer tüm diller için **İngilizce** (§13).
- Kullanıcı dili panel içinden değiştirebilir; tercih **bir yere kaydedilmez**
  (her girişte tarayıcı dilinden yeniden belirlenir).

---

## 6. Takvim ve Uygunluk (Slot) Yönetimi

Antrenör giriş yaptığında kendi takvimini görür (birden fazla işletmesi varsa
hepsindeki slot/seanslar tek takvimde). Yeni uygunluk eklemek için
**"Yeni Giriş"** akışını kullanır:

1. **Lokasyon** seçer (dropdown; atandığı işletmelerin lokasyonları listelenir —
   lokasyon üzerinden işletme belirlenmiş olur).
2. **Başlangıç ve bitiş tarihi** seçer.
3. **Çift kulakçıklı çubuk (range slider)** ile **başlangıç ve bitiş saati**
   seçer.

Bu seçimin sonucunda sistem, seçilen **tarih aralığındaki her gün** için ve
seçilen **saat aralığındaki her slot** için **ayrı birer Uygunluk Saati kaydı**
üretir:

- Slot uzunluğu = antrenörün profilindeki **slot süresi** (varsayılan 60 dk).
  → Varsayılanda her saat için bir kayıt.
- Örnek: 21–23 Tem, 09:00–12:00, 60 dk slot →
  her gün 3 kayıt (09:00, 10:00, 11:00) × 3 gün = 9 Uygunluk Saati kaydı.
- Her kayıt seçilen lokasyona bağlıdır.

**Çakışma kuralı (atomik üretim):**
- Üretilecek slotlardan herhangi biri, aynı gün/saatte **mevcut bir slotla
  çakışırsa** (antrenörün tüm işletmelerindeki slotları dahil), antrenör
  ekranda **hata alır**.
- Bu durumda **hiçbir slot üretilmez** (çakışmayan boş slotlar da dahil) —
  işlem tümüyle iptal edilir (all-or-nothing).

**Slot süresi değişimi:**
- Slot süresi sonradan değişirse **mevcut kayıtlar geriye dönük etkilenmez**;
  yalnızca sonraki üretimlerde yeni süre kullanılır.

---

## 7. Rezervasyon (Seans) Akışı ve Kuralları

### 7.1 İstek / Kabul / Red Akışı

**Ön şart (paket):** Üye, bir antrenörün uygunluk saatlerini yalnızca o
antrenörün **paketini aldıysa** ve alımında **kalan ders sayısı > 0** ise
görebilir ve rezervasyon isteği gönderebilir (§8.4).

1. Üye, işletmesindeki **paketini aldığı antrenörün** boş Uygunluk Saati'ne
   **rezervasyon isteği** gönderir.
2. İstek oluştuğunda slot **"bekliyor"** durumuna geçer; diğer üyelere **dolu**
   olarak görünür ve aynı slota **birden fazla başvuru yapılamaz**. (Red veya
   iptal durumunda slot tekrar boşa çıkar ve boş görünür.) İstek anında
   **antrenöre push bildirimi** gider (§11).
3. Antrenör, takviminin yanı sıra **gelen rezervasyon isteklerini** görür ve:
   - **Kabul eder** → seans **onaylı** olur, slot **rezerve** olur; üyenin
     paketindeki **kalan ders sayısı 1 azalır** (§8.4); üyeye
     **push bildirimi** gider (§11). Üye, takviminde seansı **onaylı**
     statüsüyle görür.
   - **Reddeder** (bir **neden/reason** girerek) → seans **reddedildi** olur,
     slot tekrar **boş**a döner; ders hakkı **düşmez**; üyeye neden ile
     birlikte push bildirimi gider (§11).
4. **Otomatik kabul (auto-accept):** Antrenörün profilindeki toggle **açıksa**,
   gelen istek onay beklemeden **otomatik kabul** edilir (adım 3 atlanır;
   kabul push'u ve **ders düşümü** yine uygulanır).

### 7.2 Limitler ve Eş Zamanlılık
- **Maksimum aktif seans limiti:**
  - Varsayılan **2**, **antrenör başına** uygulanır (ilgili antrenörün profil
    ayarından yönetilir).
  - Üye, aynı antrenörde limiti aşan yeni istek gönderirse **hata** almalı.
- **"Aktif seans" tanımı:** Bir rezervasyon, seansı **henüz gerçekleşmemişse
  (gelecekte)** ve durumu **bekliyor veya onaylı** ise limite dahildir.
  Geçmiş, iptal edilmiş veya reddedilmiş seanslar limite sayılmaz.
- **Eş zamanlı rezervasyon:** Aynı slot **aynı anda birden fazla üye tarafından
  rezerve edilemez**. Yarış durumunda yalnızca bir istek başarılı olur;
  diğeri **hata** alır (slot atomik olarak kilitlenir).

---

## 8. Paketler (Ders Paketleri)

### 8.1 Paket Tanımı (Antrenör)
- Antrenör mobil uygulamada **paket tanımlar** — ör. "Onlu Paket",
  "Yirmili Paket", "Otuzlu Paket".
- Tanım alanları:
  - **Paket adı** (serbest metin).
  - **Ders (seans) adedi** — **rakamsal** girilir.
  - **Ücret:** rakamsal **tutar** + **para birimi** dropdown'ı (yalnızca
    **TRY** ve **USD**). Bilgilendirme amaçlıdır; tahsilat uygulama dışıdır.
  - **Durum: aktif / pasif.**
- Antrenör, tanımladığı paketleri **listeler/görüntüler**; düzenleyebilir ve
  aktif/pasif durumunu değiştirebilir.
- **Pasif paketler üyeler tarafından görüntülenemez**; yalnızca **aktif**
  paketler üyelere görünür.
- Paketler **antrenöre aittir ve antrenöre globaldir** (işletme başına
  ayrışmaz — antrenörün çalıştığı tüm işletmelerdeki üyeler aynı aktif paket
  listesini görür).

### 8.2 Üyenin Paket Alması
- Üye, işletmesindeki bir antrenörün **aktif paketlerini** görüntüler
  (ad, ders adedi, ücret + para birimi).
- Üye bir paketi **"Talep Et"** düğmesi ile alır (uygulama içinde gerçek bir
  ödeme yapılmadığı için düğme adı "Satın Al" değildir — karar: **"Talep Et"**
  / EN: **"Request"**).
- Bu işlem bir **Paket Alımı** kaydı oluşturur (üyelik + paket + alım tarihi);
  **kalan ders sayısı** paketin ders adediyle başlar. Ödeme uygulama
  **dışında** (elden) gerçekleşir.
- Alım anında **antrenöre push bildirimi** gider (§11).
- **Tekrar alım serbesttir** — aynı üye aynı paketi birden fazla kez alabilir
  (ör. paket bitince yeniden).

### 8.3 Alımlar, Ödeme Takibi ve Alım Silme (Antrenör)
- Antrenörün, paketlerini alan üyeleri ve **üyelerin paketlerini** gördüğü bir
  ekran vardır (hangi üye, hangi paket, ne zaman, kalan ders) (§10.4).
- Her paket alımında **"ödendi / ödenmedi" toggle'ı** bulunur; antrenör
  ödemeyi elden aldığında kendisi işaretler. Varsayılan: **ödenmedi**.
- Amaç: antrenörün **hangi üyenin ödeme yapmadığını** takip edebilmesi.
- Ödeme durumu yalnızca **antrenör tarafından** görülür ve yönetilir.
- Antrenör bu ekrandan bir üyenin **ders paketini (alım kaydını) silebilir**;
  silindiğinde **üyeye push bildirimi** gider (§11).
  - Silme ile üyenin o alımdan **kalan ders hakları geçersiz olur**; mevcut
    **onaylı seanslar otomatik iptal edilmez** (gerekirse antrenör ayrıca
    iptal eder).

### 8.4 Paket–Rezervasyon İlişkisi (Ders Düşümü)
- **Rezervasyonun ön şartı pakettir:** Üye, bir antrenörün uygunluk saatlerini
  yalnızca o antrenörün paketini aldıysa ve **kalan ders sayısı > 0** ise
  görür ve rezervasyon isteği gönderebilir (§7.1).
- **Düşüm anı:** Antrenör isteği **kabul ettiği anda** (otomatik kabul dahil)
  üyenin paketindeki **kalan ders sayısı 1 azalır**.
- **Red:** Ders hakkı düşmez.
- **İptal (onaylı seans):** Antrenör veya üye onaylı seansı iptal ederse
  düşülen ders hakkı **iade edilir** (kalan ders 1 artar).
- Üyenin aynı antrenörden **birden fazla aktif alımı** varsa düşüm/iade **en
  eski uygun alıma** (FIFO) uygulanır.
- Kalan ders sayısı **0'a düşen** alım yeni rezervasyona izin vermez; mevcut
  onaylı seanslar geçerli kalır. Üye yeni paket alarak devam edebilir.

### 8.5 Kısıtlar
- Üzerinde **Paket Alımı kaydı olan** bir paket tanımı **silinemez**
  (kaskad-yok kuralı, §9.3); yayından kaldırmak için **pasif** yapılır.

---

## 9. İptal ve Slot Silme

### 9.1 Seans İptali
- **Antrenör:** Kendi takviminde bekleyen/onaylı seansları görür ve **istediği
  seansı iptal edebilir** (zaman kısıtı yok). İptalde **üyeye push bildirimi**
  gider (§11).
- **Üye:** Onaylı seansını iptal edebilir, ancak **aynı gün iptal edemez**
  (gün sınırı, Ayarlar'daki saat dilimine göre — şu an UTC+3, §5.7).
  - Antrenör profilinde **"aynı gün iptale izin"** açıksa üye aynı gün de iptal
    edebilir.
  - **Bekleyen** (henüz kabul edilmemiş) isteğini ise her zaman geri
    çekebilir/iptal edebilir.
  - Üye iptalinde **antrenöre push bildirimi** gider (§11).
- İptal edilen seansın Uygunluk Saati tekrar **boş** duruma döner ve üyenin
  aktif seans sayısından düşer. **Onaylı** seans iptalinde düşülmüş **ders
  hakkı üyenin paketine iade edilir** (§8.4).

### 9.2 Slot Silme (Antrenör)
- Antrenör oluşturduğu uygunluk (slot) kayıtlarını silebilir.
- **Kısıt:** Slot üzerinde bekleyen/onaylı bir rezervasyon varsa, antrenör
  **önce rezervasyonu iptal etmeden (veya reddetmeden) slotu silemez**.

### 9.3 Genel Silme Kuralı (kaskad yok)
- Silme işlemleri **kaskad değildir**.
- Bir kaydın bağlı **alt kayıtları (child record)** varsa ve bunlar
  silinmemişse, silme işlemi **hata verir**.
  - Örn: üzerinde rezervasyon olan slot; antrenör ataması/üyeliği/lokasyonu
    olan işletme; slotu veya ataması olan antrenör; üyeliği olan üye;
    kullanımda olan lokasyon; üzerinde alım kaydı olan paket.
- Silmek için önce alt kayıtların silinmesi/çözülmesi gerekir.
- **"İşletmeden Çıkart" da aynı kurala tabidir** (§5.5, §5.6): antrenörün o
  işletmede slotu/seansı, üyenin o işletmede rezervasyonu gibi **bağlı bir
  kayıt kaldıysa**, işletmeden çıkartma işlemi **hata mesajı verir**; önce bu
  kayıtların çözülmesi gerekir.

---

## 10. Mobil Uygulama — Ekranlar

### 10.1 Giriş (Login)
- Hem antrenör hem üye aynı uygulamadan giriş yapar; kullanıcı tipi (üye /
  antrenör) girilen kimlikten otomatik belirlenir (ayrı entity'ler, §3.4).
- Kimlik doğrulama için bkz. §12.
- **Dil değiştirici (sağ üst):** Uygulamanın sağ üst köşesinde dil değiştirme
  bulunur. Varsayılan olarak **telefonun dili** seçili gelir (telefon dili
  Türkçe ise Türkçe, diğer tüm diller için İngilizce). Login sonrası dil
  değiştirilirse tercih kullanıcının **profiline kaydedilir** (antrenör →
  antrenör kaydı, üye → üye kaydı) (§13).

### 10.2 İlk Ekran: Takvim
- Giriş sonrası açılan ilk ekran **takvimdir**.
- Varsayılan olarak **bugünü** gösterir.
- Yukarıdan kaydırarak (swipe) sonraki günlere geçilebilir.
- Ayrıca bir **tarih seçici (date picker)** bulunur.
- **Üye görünümü:** işletmesindeki **antrenör listesi**; **paketini aldığı**
  antrenörlerin uygun slotları (paketi olmayan antrenörün slotları görünmez,
  §7.1) + üyenin kendi rezervasyonları (**bekliyor / onaylı / reddedildi /
  iptal** durumlarıyla). Birden fazla işletmede üyeliği varsa işletme seçimi
  yapılır.
- **Antrenör görünümü:** kendi takvimi (tüm işletmeleri) + **gelen rezervasyon
  istekleri** (kabul / neden girerek red aksiyonları) + onaylı seanslar
  (+ iptal aksiyonu).

### 10.3 Antrenör: Yeni Uygunluk (Yeni Giriş)
- Lokasyon dropdown + başlangıç/bitiş tarihi + çift kulakçıklı saat çubuğu (§6).

### 10.4 Antrenör: Paketlerim ve Alımlar
- Antrenörün tanımladığı paketlerin listesi (ad, ders adedi, ücret + para
  birimi, aktif/pasif).
- **Yeni paket** ekleme, **düzenleme**, **aktif/pasif** değiştirme (§8.1).
- **Alımlar / üyelerin paketleri** ekranı (§8.3): paketi alan üyeler — hangi
  üye, hangi paket, alım tarihi, **kalan ders** — her alım için
  **ödendi/ödenmedi toggle'ı** ve **alım silme** aksiyonu (silince üyeye push,
  §11).

### 10.5 Üye: Paketlerim
- Login sonrası üye **aldığı paketleri** görüntüler: paket adı, **toplam ve
  kalan ders sayısı**, paketin **antrenörü** (kendisine atalı antrenör).
- **Planlanmış (yaklaşan) derslerini** görüntüler.
- Üye, paketini aldığı **antrenör kaydına tıkladığında** o antrenörün uygun
  slotlarını görüntüler ve uygun bir saati seçip **rezervasyon isteği**
  gönderir (§7).
  - Antrenörün uygunlukları **birden fazla lokasyondaysa**, slotlar **lokasyon
    grupları** halinde gösterilir.
- **Paket detayında** alt kısımda **"Geçmiş Derslerim"** bölümü: o paketten
  kullanılan (gerçekleşmiş) dersler listelenir.
- Yeni paket almak için: antrenör seçilir → **aktif paketleri** listelenir
  (ad, ders adedi, ücret) → **"Talep Et"** (§8.2).

### 10.6 Üye: Aktivitelerim
- Ayrı bir menüden erişilir; üyenin tüm ders aktiviteleri listelenir:
  **paket, antrenör, lokasyon, tarih ve slot (saat)** bilgileriyle.

### 10.7 Profilim (Üye ve Antrenör)
- Login olmuş her kullanıcı (üye ve antrenör) **Profilim** ekranından temel
  bilgilerini (ad-soyad, telefon, e-posta) **görüntüler ve değiştirebilir**.
- **Tekillik kontrolü:** Telefon veya e-posta değişiminde sistem, yeni değerin
  **başka bir üye/antrenör tarafından kullanılmadığını** doğrular (§4);
  kullanılıyorsa değişiklik kaydedilmez ve kullanıcı **hata mesajı** alır.
- Antrenör için ek olarak §3.5'teki ayarlar bu ekrandadır: seans limiti, slot
  süresi, aynı gün iptale izin, **otomatik kabul (auto-accept) toggle**.

> Not: Mobilde antrenör/lokasyon/üye yönetim ekranları **yoktur**; tüm tanım
> yönetimi admin panelindedir (§5). Paket yönetimi ise antrenörün kendi
> sorumluluğunda, mobildedir (§8).

---

## 11. Bildirimler (Push Notification)

**Hatırlatma (scheduler):**
- **Onaylı** seansı olan üyeye, **seanstan 1 gün önce**, Ayarlar'daki
  **hatırlatma saatinde** (varsayılan **20:00**, saat dilimi **UTC+3** —
  §5.7) mobil push hatırlatma bildirimi gönderilir.
- Uygulama: her gün ayarlanan saatte, ertesi gün onaylı seansı olan üyeler
  bulunur ve bildirim gönderilir.
- **Tek gönderim (idempotency):** Her seans için hatırlatma **yalnızca bir kez**
  gönderilir. Scheduler, bildirimi gönderdiği seansları **işaretler** ve tekrar
  tetiklemez.

**Olay bildirimleri (anlık):**
- **Üye rezervasyon isteği gönderince** → **antrenöre** push (§7.1).
- Antrenör isteği **kabul edince** → **üyeye** push (otomatik kabulde de).
- Antrenör isteği **reddedince** → **üyeye** push (red nedeni ile).
- **Üye seansı iptal edince** → **antrenöre** push.
- **Antrenör seansı iptal edince** → **üyeye** push.
- **Üye paket alınca ("Talep Et")** → **antrenöre** push (§8.2).
- **Antrenör paket alımını silince** → **üyeye** push (§8.3).

**Genel:**
- **Push token kaydı:** Üye ve antrenör **ilk login olduğunda** (ve token
  yenilendiğinde) cihazın push token'ı backend'e kaydedilir.
- **Push sağlayıcı: Expo** (Expo Push Notifications).
- **Yalnızca push** kullanılır (e-posta/SMS yedek kanalı yok).
- Bildirimler **alıcının kayıtlı dil tercihine** göre gönderilir (§13):
  üye için üye kaydındaki dil, antrenör için antrenör kaydındaki dil.

---

## 12. Kimlik Doğrulama

- **Üye:** **Telefon numarası** ile giriş; doğrulama **e-postaya gönderilen OTP**
  ile. (Telefon = kimlik, e-posta = OTP kanalı.)
- **Antrenör:** **E-posta** ile giriş; doğrulama **e-posta OTP** ile.
- **Admin:** **Kullanıcı adı + şifre** ile (tüm admin kullanıcıları; OTP yok).
  Şifreler DB'de hash'li (§5). **Şifremi unuttum** akışı için bkz. §5.1.
- **OTP geçerlilik süresi:** **2 dakika** (üye ve antrenör OTP'leri). Süre
  dolunca kod geçersiz olur.

> Not: E-posta OTP ve şifre sıfırlama e-postalarının teslimi, §5.7'deki
> **gerçek e-posta gönderimi** ayarına bağlıdır; ayar kapalıyken gerçek e-posta
> gönderilmez (dev/test).

---

## 13. Yerelleştirme (i18n & Saat Dilimi)

**Dil (i18n)**
- Uygulama baştan **i18n** altyapısıyla geliştirilir.
- İlk etapta desteklenen diller: **Türkçe** ve **İngilizce**.
- **Mobil uygulama dili** (üye ve antrenör için aynı davranış):
  - Uygulama açıldığında varsayılan olarak **telefonun dili** seçili gelir —
    Türkçe ise Türkçe, diğer tüm diller için İngilizce (§10.1).
  - Kullanıcı login olduktan sonra dilini değiştirirse tercih **kendi kaydına
    (profiline)** yazılır: antrenör → antrenör kaydı, üye → üye kaydı.
  - **Dil tercihi admin panelinden yönetilmez** — yalnızca kullanıcının mobil
    uygulamadaki seçimidir.
- Gönderilen **push bildirimler, alıcının kayıtlı dilinde** olur (üye ve
  antrenör) (§11).
- **Admin paneli** de çok dillidir; varsayılan dil **tarayıcının dilinden**
  belirlenir (Türkçe ise Türkçe, diğer tüm diller için İngilizce), kullanıcı
  değiştirebilir, tercih kaydedilmez (§5.8).

**Saat dilimi (Timezone)**
- **Tüm zamanlar veritabanında ve backend'de her zaman GMT (UTC) tutulur.**
- Ekranlarda gösterilirken **UTC → cihazın yerel saat dilimine** çevrilir
  (GMT + cihaz ofseti).
- **İş kuralı hesapları** (hatırlatma saati, "aynı gün iptal" kuralındaki gün
  sınırı) Ayarlar'daki **saat dilimine** göre yapılır — şu an **UTC+3**
  (§5.7). Veriler yine UTC saklanır; bu ofset yalnızca hesap/tetikleme
  içindir.

---

## 14. Mimari ve Teknoloji (özet)

Ayrıntı için: [architecture.md](./architecture.md)

- **Ön yüzler:** React + TypeScript (mobil: React Native + TS; admin: React + TS)
- **Mobil:** React Native (Expo) + TypeScript
- **Backend:** Go
- **Veritabanı:** PostgreSQL (**yedekleme yok** — bilinçli karar)
- **Push:** Expo
- **Admin şablonu:** Metronic (çok dilli, varsayılan dil tarayıcıdan:
  TR ise TR, değilse EN)
- **Config:** her uygulama için **dev / prod** ayrımlı konfigürasyon
- **Altyapı:** AWS üzerinde Kubernetes cluster; PostgreSQL cluster içinde pod
- **Kaynak kod:** GitHub **monorepo** — `storos/tempo`

---

## 15. v1 Kapsam Dışı / Sonraya Bırakılanlar

- Ödev alanının yapısallaştırılması (tek metin → çoklu alan) — **v2**.
- Fiziksel kısıtlamanın ayrı entity'ye çıkarılması — şimdilik gereksiz.
- Üyenin kendi kendine kayıt olması (self sign-up).
- **Online ödeme / abonelik yönetimi** — paket ücreti bilgilendirme
  amaçlıdır; tahsilat uygulama dışında, takibi manuel ödendi/ödenmedi
  toggle'ı ile yapılır (§8.3).
- Antrenör-üye mesajlaşma.
- Admin panelinde **paket ve alımların görüntülenmesi/yönetimi** (paketler
  yalnızca antrenörün mobil uygulamasında, §8).
- Antrenöre günlük program hatırlatma bildirimi (üye hatırlatması vardır, §11).
- Admin panelinde **özelleştirilebilir** rol/yetki yönetimi (v1'de iki sabit
  rol vardır: **Admin** ve **İşletme Yöneticisi**, §3.1).
- Veritabanı yedekleme / felaket kurtarma.

---

## 16. Açık Sorular / Netleştirilecekler

Şu an **açık ürün sorusu kalmadı**. (Paket özelliği ve ders düşümü kuralları —
"Talep Et", ücret TRY/USD, alım silme, iptalde iade, FIFO düşüm, kalan-0
davranışı — 2026-07-24'te netleşti; bkz. §8.)

Kalan noktalar tümüyle uygulama/altyapı detayıdır — bkz.
[architecture.md](./architecture.md) §9.

---

## 17. İsim Kararları

- Ürün adı → **Tempo** ✔
- "Öğrenci" → **Üye** ✔
- "Firma" → **İşletme** ✔
