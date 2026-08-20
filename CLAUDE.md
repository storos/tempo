# CLAUDE.md

Bu dosya, bu repoda çalışan Claude Code (ve katkı verenler) için rehberdir.

## Proje: Tempo

Tempo, birden fazla antrenörün (fizyoterapist / personal trainer) ve onların
üyelerinin bir araya geldiği, takvim/randevu odaklı çok-kiracılı bir platformdur
(mobil uygulama + web admin paneli).

## Kaynak Dokümanlar (önce bunları oku)

- **Ürün gereksinimleri:** [docs/requirement.md](docs/requirement.md) — tek
  doğruluk kaynağı (single source of truth). Roller, veri modeli, kurallar,
  ekranlar ve kararlar burada.
- **Mimari / teknoloji:** [docs/architecture.md](docs/architecture.md) — stack,
  monorepo yapısı, k8s, portlar.

Herhangi bir işe başlamadan önce [docs/requirement.md](docs/requirement.md)
dosyasını okuyup güncel gereksinimleri esas al.

## ⚠️ Değişiklik Kuralı (zorunlu)

**Her değişiklikte [docs/requirement.md](docs/requirement.md) güncellenmelidir.**

- Ürünün davranışını, kapsamını, kurallarını, veri modelini, ekranlarını veya
  kararlarını etkileyen **her değişiklik** requirement.md'ye yansıtılmalıdır.
- Teknoloji/mimari etkisi olan değişiklikler ayrıca
  [docs/architecture.md](docs/architecture.md)'ye işlenmelidir.
- Kod ile doküman **tutarsız kalmamalı**; PR/commit, ilgili doküman
  güncellemesini de içermelidir.
- Bir karar netleştiğinde ilgili **"Açık Sorular"** maddesini kapat ve
  ilgili bölümü güncelle. `Son güncelleme` tarihini de güncelle.

## Teknoloji Özeti

- Ön yüzler: React + TypeScript (mobil: React Native + Expo + TS)
- Backend: Go; tüm zamanlar UTC (GMT) saklanır, gösterimde yerel TZ'ye çevrilir
- Veritabanı: PostgreSQL (cluster içi pod, yedeksiz)
- Push: Expo
- Admin paneli: Metronic şablonu, çok dilli (varsayılan dil tarayıcıdan:
  TR ise TR, değilse EN), iki sabit rol (Admin / İşletme Yöneticisi),
  Ayarlar'da gerçek e-posta gönderimi aç/kapa + hatırlatma saati ve saat
  dilimi (vars. 20:00 UTC+3); lokasyon seçimi Google Maps (pin + Places)
- Config: her uygulama için dev/prod ayrımlı
- Altyapı: AWS + Kubernetes
- Repo: GitHub monorepo `storos/tempo`; her uygulama `src/<kebab-case>` altında,
  her uygulamada `Dockerfile` ve `k8s/` (deployment.yml, service.yml,
  ingress.yml); kökte `docker-compose.yml`. Geliştirme ve test **docker** üzerinden.
