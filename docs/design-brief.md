# Tempo — Tasarım Brief'i (Claude Design için)

> Bu dosya tek başına yeterlidir; tasarım için başka kaynağa ihtiyaç yoktur.
> Kaynak: requirement.md (2026-07-24 sürümü) — davranış kuralları oradan
> derlenmiştir.

## Ürün Özeti

**Tempo**, fizyoterapist / personal trainer'lar (Antrenör) ile öğrencilerinin
(Üye) buluştuğu, takvim ve randevu odaklı çok-kiracılı bir platformdur.
Üyeler antrenörlerden **ders paketi** alır, antrenörün uygun saatlerine
**rezervasyon isteği** gönderir; antrenör kabul/red eder. İki yüzey
tasarlanacak:

1. **Mobil uygulama** (React Native / Expo — iOS + Android): Antrenör ve Üye
   aynı uygulamaya giriş yapar, rolüne göre farklı ekranlar görür.
2. **Web admin paneli** (React + Metronic şablonu): Sistem yöneticileri ve
   işletme yöneticileri için CRUD ağırlıklı yönetim paneli.

### Tasarım kısıtları
- **Admin paneli Metronic şablonu** üzerine kurulur (Metronic bileşen
  diliyle uyumlu tasarla: sol menü, üst bar, kart/tablo düzenleri).
- **Mobil için stil serbest**: temiz, modern, fitness/wellness estetiği;
  takvim odaklı.
- **İki dil: Türkçe ve İngilizce.** Tüm metinler iki dilde de düşünülmeli;
  aşağıdaki terminoloji tablosundaki buton adları sabittir.
- Saatler cihazın yerel saat diliminde gösterilir.
- Lokasyon seçimi admin panelinde **Google Maps** (pin + Places araması) ile.

### Terminoloji / sabit etiketler
| TR | EN | Nerede |
|---|---|---|
| Antrenör | Trainer | her yerde |
| Üye | Member | her yerde |
| İşletme | Business | admin panel |
| Lokasyon | Location | her yerde |
| Uygunluk Saati (slot) | Available Hour | takvim |
| Seans | Session/Reservation | takvim |
| Paket | Package | mobil |
| **Talep Et** | **Request** | üye paket alma butonu |
| **İşletmeden Çıkart** | **Remove from Business** | admin panel (İşletme Yöneticisi silme aksiyonu) |
| Ödendi / Ödenmedi | Paid / Unpaid | antrenör paket alımları |
| Aktif / Pasif | Active / Passive | paket durumu |

### Roller
- **Üye (mobil):** Paket alır, rezervasyon yapar.
- **Antrenör (mobil):** Takvimini ve paketlerini yönetir. Birden fazla
  işletmede çalışabilir.
- **Admin (web):** Her şeyi görür/yönetir; fiziksel silme yetkisi vardır.
- **İşletme Yöneticisi (web):** Yalnızca kendi işletmesinin verilerini
  görür/yönetir; silme yerine "İşletmeden Çıkart" görür.

### Durum (status) modeli — UI'da renk/rozetlerle ayrışmalı
- **Slot:** boş → bekliyor → rezerve (bekliyor/rezerve diğer üyelere "dolu"
  görünür).
- **Seans:** bekliyor / onaylı / reddedildi (nedeniyle) / iptal / geçmiş.
- **Paket:** aktif / pasif. **Paket alımı:** ödendi / ödenmedi; kalan ders
  sayısı.

---

## MOBİL UYGULAMA

### Ortak
- **M0. Giriş:** Tek login ekranı. Üye **telefon numarası**, antrenör
  **e-posta** girer (sistem kullanıcı tipini otomatik tanır). Doğrulama:
  e-postaya gelen **OTP** (2 dk geçerli, sayaç göster). Sağ üstte **dil
  değiştirici** (varsayılan: telefon dili TR ise TR, değilse EN).
- **M1. Profilim (üye + antrenör):** Ad-soyad, telefon, e-posta görüntüleme
  ve düzenleme. Telefon/e-posta başka kullanıcıda kayıtlıysa **hata durumu**
  tasarla ("bu numara/e-posta kullanımda"). Antrenörde ek olarak ayarlar:
  maksimum aktif seans limiti (vars. 2), slot süresi (vars. 60 dk), aynı gün
  iptale izin (vars. kapalı), **otomatik kabul toggle** (vars. kapalı).

### Üye akışları
- **M2. Ana ekran — Takvim:** Bugün açılır; günler arası swipe + tarih
  seçici. Üyenin rezervasyonları durum rozetleriyle görünür. Birden fazla
  işletmede üyeliği varsa **işletme seçici**. Yalnızca **paketini aldığı**
  antrenörlerin boş slotları görünür.
- **M3. Antrenörler & paket satın alma:** İşletmedeki antrenör listesi →
  antrenör detayında **aktif paketleri** (ad, ders adedi, ücret + TRY/USD) →
  **"Talep Et"** butonu → onay → alım oluşur. Not: gerçek ödeme yok; ödeme
  elden yapılır — UI'da fiyat bilgilendirme amaçlıdır. Aynı paket tekrar
  alınabilir.
- **M4. Paketlerim:** Aldığı paketler: paket adı, antrenör, **kalan/toplam
  ders** (ör. 7/10 progress göstergesi), planlanmış (yaklaşan) dersler.
  - **Paket detayı:** üst kısımda özet; alt kısımda **"Geçmiş Derslerim"**
    (o paketten kullanılan dersler).
  - **Antrenör kaydına tıklayınca** → antrenörün uygun slotları; birden
    fazla lokasyon varsa **lokasyon grupları** halinde listelenir → slot seç
    → **rezervasyon isteği gönder** → seans "bekliyor" durumuna düşer.
  - Kalan ders 0 ise yeni istek engellenir; "yeni paket al" yönlendirmesi.
- **M5. Rezervasyon durumu ve iptal:** Bekleyen istek her zaman geri
  çekilebilir. Onaylı seans iptal edilebilir ama **aynı gün iptal edilemez**
  (antrenör izin verdiyse edilebilir) — engellendiğinde açıklayıcı mesaj.
  İptalde ders hakkı pakete iade edilir.
- **M6. Aktivitelerim:** Ayrı menü; üyenin tüm dersleri: paket, antrenör,
  lokasyon, tarih, saat.
- **Üyeye gelen push'lar:** istek kabul edildi / reddedildi (nedeniyle) /
  antrenör iptal etti / paket alımı silindi / yarınki ders hatırlatması.

### Antrenör akışları
- **M7. Ana ekran — Takvim:** Tüm işletmelerindeki slot ve seanslar tek
  takvimde. **Gelen rezervasyon istekleri** belirgin şekilde ayrışmalı
  (rozet/bölüm): her istekte **Kabul Et** ve **Reddet** (reddetme bir
  **neden girme** alanı açar — zorunlu). Onaylı seanslarda **iptal**
  aksiyonu. Seans detayında üyenin **fiziksel kısıtlama** ve **ödev**
  bilgisi (salt okunur).
- **M8. Yeni Uygunluk (toplu slot üretimi):** 1) Lokasyon dropdown
  (atandığı işletmelerin lokasyonları), 2) başlangıç–bitiş **tarihi**,
  3) **çift kulakçıklı saat aralığı slider'ı**. Sistem aralıktaki her gün ×
  her slot için kayıt üretir (slot süresi profilden). **Çakışma hatası:**
  tek bir slot bile çakışırsa hiçbiri üretilmez — hata durumu tasarla.
- **M9. Slot silme:** Boş slot silinebilir; üzerinde bekleyen/onaylı
  rezervasyon varsa engellenir (önce iptal/red uyarısı).
- **M10. Paketlerim (antrenör):** Paket listesi (ad, ders adedi, ücret +
  para birimi TRY/USD, aktif/pasif). Yeni paket / düzenle / aktif-pasif
  değiştir. Alımı olan paket silinemez → pasif yapılır (bunu anlatan durum).
- **M11. Alımlar / Üyelerin Paketleri:** Paketi alan üyeler listesi: üye,
  paket, alım tarihi, **kalan ders**, **Ödendi/Ödenmedi toggle**
  (varsayılan ödenmedi — ödenmemişler görsel olarak öne çıkmalı) ve **alım
  silme** aksiyonu (onay diyaloğu; silinince üyeye push gider, kalan haklar
  geçersiz olur).
- **Antrenöre gelen push'lar:** yeni rezervasyon isteği / üye iptali / yeni
  paket alımı.

---

## WEB ADMİN PANELİ (Metronic)

> **Rol kuralı:** Admin her şeyi görür; listelerde **işletme filtresi** +
> önemli alan filtreleri bulunur. İşletme Yöneticisi yalnızca kendi
> işletmesini görür (filtre gizli/sabit); "Sil" yerine **"İşletmeden
> Çıkart"** aksiyonunu görür. Menüde göremeyeceği bölümler: Kullanıcılar,
> İşletmeler, Ayarlar.

- **A0. Login:** Kullanıcı adı + şifre. **"Şifremi unuttum"** linki →
  e-posta adresine sıfırlama linki gönderilir → linkten açılan sayfada yeni
  şifre girilir → kayıt sonrası login'e yönlenir. Panel dili tarayıcıdan
  algılanır (TR ise TR, değilse EN), üst bardan değiştirilebilir.
- **A1. Dashboard:** 3 metrik kartı: aktif işletme sayısı, toplam üye,
  toplam antrenör. (İşletme Yöneticisi'nde kendi işletmesinin verileri;
  işletme sayısı kartı anlamını yitirir — tekil işletme bilgisi
  gösterilebilir.)
- **A2. Kullanıcılar (yalnızca Admin):** Admin panel kullanıcıları listesi;
  yeni yarat / düzenle / sil / **şifre değiştir** (ayrı ekran). Formda **rol
  dropdown'ı** (Admin | İşletme Yöneticisi); İşletme Yöneticisi seçilirse
  **işletme seçimi** zorunlu alanı belirir.
- **A3. İşletmeler (yalnızca Admin):** Liste + yeni oluştur / düzenle /
  sil. Tek alan: **işletme adı**.
- **A4. Lokasyonlar (ayrı menü):** Liste (Admin: işletme filtresi; İY:
  yalnızca kendi işletmesi) + ekle / düzenle / sil.
  - **Ekleme/düzenleme ekranı:** İşletme seçimi (İY'de otomatik) + lokasyon
    adı + **Google Maps haritası**: Places arama kutusu, haritaya **pin**
    koyma; **koordinat alanları salt okunur** ve pin ile otomatik dolar.
- **A5. Antrenörler (ayrı menü):** Liste + filtreler. Yeni yarat / düzenle;
  formda **işletme atamaları** (çoklu seçim — bir antrenör birden fazla
  işletmede çalışabilir). Admin: **Sil** (fiziksel). İY: **İşletmeden
  Çıkart** (yalnızca kendi işletmesinden). Bağlı kayıt (slot/seans) varsa
  silme/çıkartma hata verir — hata durumu tasarla.
- **A6. Üyeler:** Liste + filtreler. Yeni yarat: telefon/e-posta ile
  eşleştirme (mevcut üye bulunursa yeni üyelik olarak bağlanır — bunu
  gösteren durum), işletme seçimi (İY'de otomatik), **fiziksel kısıtlama**
  (serbest metin), **ödev** (serbest metin). Düzenle. Admin: Sil; İY:
  İşletmeden Çıkart. (Dil tercihi panelden yönetilmez.)
- **A7. Ayarlar (yalnızca Admin):**
  - **Gerçek e-posta gönderimi** aç/kapa (vars. kapalı).
  - **Hatırlatma saati** (saat girişi, vars. 20:00) + **saat dilimi**
    göstergesi (UTC+3).

### Genel hata/boş durumları (her iki yüzeyde)
- Silme engellendi (bağlı kayıt var), slot çakışması (hiçbiri üretilmedi),
  seans limiti aşıldı (antrenör başına maks. 2), slot yarış durumu ("bu saat
  az önce doldu"), telefon/e-posta tekillik hatası, OTP süresi doldu,
  kalan ders 0. Boş durumlar: paket yok, slot yok, istek yok, aktivite yok.
