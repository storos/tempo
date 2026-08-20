# Tempo — Mimari ve Teknoloji Spesifikasyonu (Taslak)

> Ürün: **Tempo** · Durum: Taslak · Son güncelleme: 2026-07-24
> Ürün gereksinimleri: [requirement.md](./requirement.md)

Bu doküman Tempo'nun teknoloji seçimlerini ve üst seviye mimarisini toplar.

---

## 1. Teknoloji Yığını

| Katman | Teknoloji |
|---|---|
| Mobil uygulama | **React Native (Expo) + TypeScript** — iOS + Android |
| Web admin paneli | **React + TypeScript** + **Metronic** şablonu |
| Backend / API | **Go** |
| Veritabanı | **PostgreSQL** (yedekleme yok) |
| Push bildirim | **Expo** (Expo Push Notifications) |
| Harita | **Google Maps JS API + Places** (admin panel — lokasyon pin seçimi) |
| Altyapı | **AWS** üzerinde **Kubernetes (k8s)** cluster |
| Kaynak kod | **GitHub** — `storos/tempo` (monorepo) |

---

## 2. Üst Seviye Bileşenler

```mermaid
flowchart TD
    subgraph Clients
        MA["Mobil Uygulama<br/>(React Native / Expo)<br/>Antrenör + Üye"]
        AW["Web Admin Paneli"]
    end

    subgraph K8s["AWS — Kubernetes Cluster"]
        API["Backend API<br/>(Go)"]
        JOB["CronJob<br/>(günlük hatırlatma — ayarlanabilir saat, vars. 20:00 UTC+3)"]
        DB[("PostgreSQL<br/>(cluster içi pod, yedeksiz)")]
    end

    EXPO["Expo Push Service"]

    MA -->|REST / HTTPS| API
    AW -->|REST / HTTPS| API
    API --> DB
    API -->|olay bildirimleri: istek / kabul / red / iptal / paket| EXPO
    JOB --> DB
    JOB -->|ertesi gün onaylı seansı olan üyeler + dil| EXPO
    EXPO -->|push bildirim| MA
```

### 2.1 Sistemler ve Adlandırma

Yaratılacak sistemler ve resmi adları:

| # | Sistem | Kod adı (klasör) | k8s kaynak adı | Teknoloji | Çalışma şekli |
|---|---|---|---|---|---|
| 1 | Backend API | `backend` (`src/backend`) | `tempo-backend` | Go | k8s Deployment (port 8080) |
| 2 | Hatırlatma Job'ı | `backend` içinde alt-komut (`scheduler`) | `tempo-scheduler` | Go (aynı imaj) | k8s CronJob (günlük; saat ayarlardan, vars. 20:00 UTC+3) |
| 3 | Web Admin Paneli | `admin-web` (`src/admin-web`) | `tempo-admin-web` | React + TS + Metronic | k8s Deployment (port 3000) |
| 4 | Mobil Uygulama | `mobile` (`src/mobile`) | — (deploy edilmez) | React Native (Expo) + TS | Expo build/publish (iOS + Android) |
| 5 | Veritabanı | `database` (`src/database`) | `tempo-database` | PostgreSQL | k8s Deployment + PVC (port 5432) |

- Hatırlatma job'ı ayrı bir kod tabanı **değildir**: backend imajının
  `scheduler` alt-komutu olarak koşar (tek Go modülü, iki giriş noktası).
- Docker Compose servis adları klasör adlarıyla aynıdır: `backend`,
  `admin-web`, `mobile`, `database`.
- **Gateway / BFF katmanı yoktur** (bilinçli karar): mobil uygulama ve admin
  paneli **doğrudan** Backend API'ye (REST/HTTPS) bağlanır. TLS sonlandırma ve
  dış giriş noktası görevini k8s **Ingress** üstlenir; rol/yetki ayrımı API
  içinde endpoint seviyesinde yapılır.

---

## 3. Backend (Go)

- REST API; mobil uygulama ve admin paneli aynı API'yi kullanır.
- Sorumluluklar: kimlik doğrulama (OTP / admin şifre + şifre sıfırlama),
  işletme/üye/antrenör/lokasyon yönetimi (admin panel CRUD'ları), uygunluk
  üretimi, rezervasyon istek/kabul/red akışı (auto-accept dahil), rezervasyon
  kuralları (paket ön şartı, antrenör başına seans limiti, çakışma, iptal),
  **paket yönetimi** (antrenör paket tanımı, aktif/pasif, ücret TRY/USD, üye
  paket alımı "Talep Et", ödendi/ödenmedi işaretleme, alım silme, kabul
  anında ders düşümü / iptalde iade — requirement.md §8), profil görüntüleme/
  düzenleme (üye + antrenör; telefon/e-posta tekillik kontrolü ile —
  requirement.md §10.7), olay push bildirimleri (yeni istek/kabul/red/
  iptal/paket alımı/alım silme → Expo).
- **Multi-tenant izolasyon:** her sorgu işletme (tenant) bağlamıyla sınırlanır.
  Üye ↔ işletme (**membership**) ve antrenör ↔ işletme (**trainer_assignment**)
  ilişkileri N:N'dir; üye ve antrenör ayrı entity'lerdir (ortak person/rol yok).
- **Admin yetkilendirme (rol):** her admin panel kullanıcısının tek bir rolü
  vardır — `admin` veya `business_manager` (+ işletme FK'sı)
  (requirement.md §3.1). API, business_manager'ın tüm sorgu/komutlarını kendi
  işletmesiyle sınırlar; fiziksel silme yalnızca `admin` rolüne, işletmeden
  çıkartma (atama/üyelik silme) business_manager'a açıktır. Admin kullanıcı
  yönetimi, işletme CRUD'u ve sistem ayarları yalnızca `admin` rolüne açıktır.
- Admin şifreleri **hash'li** saklanır; **forgot password** akışı tek
  kullanımlık süreli token + e-posta sıfırlama linki ile çalışır
  (requirement.md §5.1).
- **Zaman:** tüm zamanlar **UTC (GMT)** saklanır; sunum katmanı **cihazın yerel
  TZ'sine** çevirir.
- **Push token kaydı:** üye ve antrenör login'de cihaz token'ını
  kaydeden/yenileyen endpoint.
- **Rezervasyon eşzamanlılığı:** aynı slot için atomik istek (DB kilidi /
  unique kısıt); istek slotu **bekliyor** durumuna kilitler, ikinci eşzamanlı
  istek hata alır. Red/iptal slotu tekrar boşa döndürür.
- **Silme:** kaskad yok; bağlı alt kayıt varsa hata (FK **RESTRICT**).
  İşletme Yöneticisi'nin **"İşletmeden Çıkart"** işlemi (atama/üyelik silme)
  de aynı kurala tabidir: o işletmede bağlı kayıt (slot, rezervasyon)
  kaldıysa hata döner (requirement.md §9.3).

### 3.1 Zamanlanmış İş (Scheduler)
- Her gün, Ayarlar'daki **hatırlatma saatinde** çalışır (varsayılan **20:00**,
  saat dilimi ayarı `timezone_offset` — varsayılan **UTC+3**; requirement.md
  §5.7).
- Ertesi gün **onaylı** seansı olan ve **henüz bildirilmemiş** üyeleri bulur;
  üyenin kayıtlı **push token'ı** ve **dil tercihine** göre Expo push gönderir.
- Gönderdiği seansları **işaretler** (idempotency) — aynı seans için tekrar
  bildirim göndermez.
- k8s **CronJob** olarak koşar (backend imajının bir alt-komutu olabilir).

---

## 4. Veritabanı (PostgreSQL)

- Cluster **içinde bir pod** olarak çalıştırılır (managed RDS değil — ürün kararı).
- **Yedekleme yok** (bilinçli karar). Kalıcılık için kalıcı volume (PV/PVC)
  kullanılır.
- Şema, requirement.md §4'teki kavramsal entity'leri temel alır:
  `admin_user` (+ `role`: admin/business_manager; `tenant_id` yalnızca
  business_manager için), `password_reset_token`, `member` (+ `language`;
  telefon ve e-posta **UNIQUE**), `trainer` (+ `language`; e-posta ve telefon
  **UNIQUE**), `tenant`,
  `trainer_assignment` (antrenör↔işletme N:N), `location` (tek işletmeye ait;
  ad + koordinat), `membership` (üye↔işletme N:N; kısıtlama/ödev),
  `available_hour` (durum: boş/bekliyor/rezerve), `reservation` (durum:
  bekliyor/onaylı/reddedildi/iptal/geçmiş; `reject_reason`, `notified_at`),
  `package` (antrenör FK; ad, seans adedi, ücret tutarı + para birimi
  TRY/USD, aktif/pasif), `package_purchase` (üyelik FK + paket FK; alım
  tarihi, `remaining_sessions` — kabulde -1 / iptalde +1, `paid` bool —
  varsayılan false), `push_token` (üye + antrenör), `settings`.
- **Zaman kolonları UTC** (`timestamptz`). Silmelerde FK **RESTRICT** (kaskad yok).

---

## 5. Repo Yapısı (Monorepo)

Tek GitHub reposu: **`storos/tempo`**. Her uygulama `./src` altında **kebab-case**
klasör adıyla durur; her uygulamanın kendi **Dockerfile**'ı ve **k8s** klasörü
vardır.

```
tempo/
├─ docker-compose.yml          # tüm stack'i ayağa kaldırır (dev + test)
├─ docs/
│  ├─ requirement.md
│  └─ architecture.md
└─ src/
   ├─ backend/                 # Go API + scheduler
   │  ├─ Dockerfile
   │  └─ k8s/
   │     ├─ deployment.yml
   │     ├─ service.yml
   │     └─ ingress.yml
   ├─ admin-web/               # Web admin paneli
   │  ├─ Dockerfile
   │  └─ k8s/
   │     ├─ deployment.yml
   │     ├─ service.yml
   │     └─ ingress.yml
   ├─ mobile/                  # React Native (Expo) — istemci
   │  └─ Dockerfile            # dev/build ortamı (k8s'e deploy edilmez)
   └─ database/                # PostgreSQL
      ├─ Dockerfile            # resmi postgres imajı temelli
      └─ k8s/
         ├─ deployment.yml
         ├─ service.yml
         └─ ingress.yml
```

**Kurallar**
- Her uygulama `./src/<kebab-case-ad>` altında.
- Her uygulamada bir **Dockerfile**.
- Kökte bir **docker-compose.yml** ile tüm stack ayağa kalkar.
- **Geliştirme ve test her zaman docker üzerinden** yapılır.
- Her uygulamada bir **k8s/** klasörü: `deployment.yml`, `service.yml`,
  `ingress.yml`.

> Not: `mobile` bir istemcidir; Expo ile build/publish edilir, k8s'e deploy
> edilmez. `database` için ingress genelde gerekmez (cluster içi erişim);
> yine de konvansiyon gereği klasör bulundurulur.

### 5.1 Portlar
| Servis | Port |
|---|---|
| backend (API) | 8080 |
| admin-web | 3000 |
| database (PostgreSQL) | 5432 |
| mobile (Expo dev) | 19000 / 19006 (yalnızca dev) |

> Portlar netleştikçe güncellenecek; docker-compose.yml bunlarla hizalı olmalı.

---

## 6. Admin Paneli

- Web tabanlı; backend API'yi kullanır.
- Tasarım şablonu: **Metronic**.
- **Çok dilli**; ilk girişte varsayılan dil **tarayıcı dilinden** belirlenir
  (TR ise TR, değilse EN) (requirement.md §5.8, §13).
- Frontend: **React + TypeScript** (Metronic'in React sürümü).
- Giriş: **kullanıcı adı + şifre** (bootstrap `root`, **Admin** rolünde) +
  **"Şifremi unuttum"** akışı (e-posta sıfırlama linki) (requirement.md §5.1).
- **Ayarlar** ekranı: gerçek e-posta gönderimi açık/kapalı (requirement.md §5.7).
- **Roller:** **Admin** tüm verileri görür (listelerde işletme + önemli alan
  filtreleri) ve fiziksel silme yapar; **İşletme Yöneticisi** yalnızca kendi
  işletmesini yönetir, silme yerine **"İşletmeden Çıkart"** aksiyonunu görür
  (requirement.md §3.1, §5.5, §5.6).
- **Tüm tanım yönetimi admin panelindedir** (requirement.md §5):
  - İşletme listesi: CRUD (yalnızca isim) (§5.4).
  - Ayrı **"Lokasyonlar"** listesi (üst menü): CRUD + Admin rolü için işletme
    filtresi; İşletme Yöneticisi yalnızca kendi işletmesinin lokasyonlarını
    görür (§5.4).
  - **Lokasyon ekranı:** Google Maps haritası + **Places araması**; koordinat
    alanları salt okunur, **pin** koyunca otomatik dolar (§5.4). Google Maps
    API anahtarı config/secret üzerinden verilir (§8).
  - Ayrı **"Antrenörler"** listesi: CRUD + işletme atamaları (N:N) (§5.5).
  - **Üye** listesi: CRUD + üyelik (işletme, kısıtlama, ödev) (§5.6).

---

## 7. Altyapı (AWS + Kubernetes)

- Tüm sunucu tarafı servisleri (API, scheduler, PostgreSQL) **AWS üzerinde k8s
  cluster**'da çalışır.
- PostgreSQL cluster içi pod olarak konumlanır (yedeksiz).
- Dağıtım/CI-CD detayları (image registry, manifest/Helm yönetimi) netleşecek.

---

## 8. Konfigürasyon (Ortam: dev / prod)

- Her uygulama için **dev** ve **prod** olmak üzere ayrıştırılabilir
  konfigürasyon bulunur.
- Ortama özgü değerler (API URL, DB bağlantısı, port, Expo anahtarları,
  **Google Maps API anahtarı**, e-posta ayarı vb.) ortam üzerinden yönetilir;
  kod ortamdan bağımsız kalır.
- **dev:** `docker-compose.yml` + dev config (lokal docker stack).
- **prod:** k8s `ConfigMap` / `Secret` + prod config (cluster).
- Öneri: her uygulamada `config/` altında `config.dev.*` ve `config.prod.*`
  (veya `.env.dev` / `.env.prod`) dosyaları; hassas değerler **secret** olarak.

## 9. Açık Teknik Sorular

1. CI/CD ve k8s manifest/Helm yönetimi, image registry.
2. Ortam değişkenleri / secret yönetimi (DB şifresi, Expo anahtarları,
   Google Maps API anahtarı).
