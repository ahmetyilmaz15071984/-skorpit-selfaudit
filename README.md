# İSKORPİT — Security Self-Audit

Yasal **güvenlik öz-denetimi (self-audit)** aracı. Kendi alan adının saldırı
yüzeyini *saldırganın gözüyle* tarar, zayıf noktaları önem derecesine göre listeler
ve her biri için **nasıl kapatılacağını** gösterir. Saldırı/exploit **içermez** —
yalnızca pasif, meşru kontroller yapar.

> ⚠️ Yalnızca **sahibi olduğun veya yetkili olduğun** sistemleri tara. İzinsiz
> tarama yasa dışıdır.

## Özellikler
- Canlı DNS / e-posta güvenliği kontrolleri (DNS-over-HTTPS ile): A, AAAA, MX, NS, TXT, CAA
- SPF / DKIM / DMARC analizi + DNSSEC durumu
- Önem dereceli bulgular: *Saldırgan gözüyle* + *Nasıl kapatılır*
- Sertleştirme kontrol listesi (HSTS, CSP, clickjacking, çerez bayrakları, TLS, yama, maruziyet)
- Kendi makinende çalıştıracağın manuel kontrol komutları (curl, openssl, nmap, dig)
- 6 dil: 🇹🇷 Türkçe · 🇬🇧 English · 🇩🇪 Deutsch · 🇫🇷 Français · 🇮🇹 Italiano · 🇵🇱 Polski
- PWA (telefonda "Ana ekrana ekle") + native Android APK

## Klasör yapısı
```
web/                      Web uygulaması (PWA) — GitHub Pages ile yayınlanabilir
android/                  Android Studio projesi (WebView) — APK derler
.github/workflows/        GitHub Actions: her push'ta otomatik APK
```

## APK nasıl alınır

### Yol 1 — GitHub Actions (önerilen, bilgisayar gerekmez)
1. Bu projeyi reponuza push edin.
2. **Actions** sekmesi → **Build APK** workflow'u çalışır (ya da *Run workflow*).
3. Bitince çalışmanın altındaki **Artifacts → iskorpit-debug-apk** dosyasını indirin.
4. ZIP içindeki `app-debug.apk`'yı telefona kurun (Bilinmeyen kaynaklara izin verin).

### Yol 2 — Android Studio
1. `android/` klasörünü Android Studio ile açın.
2. **Build → Build APK(s)** → çıktı: `android/app/build/outputs/apk/debug/`.

### Yol 3 — Komut satırı (Android SDK kurulu)
```bash
cd android
./gradlew assembleDebug
```

## Web (PWA) yayınlama — GitHub Pages
Repo **Settings → Pages** → Source: `main` / `/web` klasörü. Yayınlanan adresi
telefonda açıp tarayıcı menüsünden **Ana ekrana ekle** ile uygulama gibi kurun.

## Not
Bu araç saldırı yüzeyini dışarıdan görünür kısımlarıyla değerlendirir. Derinlemesine
test için kendi izole lab ortamında (Metasploitable + Armitage) yetkili çalışma yapın.
