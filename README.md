# RuzgarMC iOS (beta) — iPhone / iPad için Minecraft Java başlatıcı

RuzgarMC'nin iPhone ve iPad (iOS / iPadOS 14.0+) sürümü. [AngelAuraMC/Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS) projesinin **GPL-3.0** lisanslı bir çatalıdır; uygulama adı **RuzgarMC**, paket kimliği `com.ruzgarpixel.ruzgarmc`, simgeleri ve sürümü (`2.0.0`) RuzgarMC markasına göre değiştirilmiştir. Sürüm yönetimi, Java çalışma zamanları (8 / 17 / 21 / 25), Fabric / Forge / Quilt kurulumu, özel kontroller ve oyunu başlatma Amethyst (Boardwalk / PojavLauncher soyu) çekirdeğinden gelir.

> **Önemli:** Bu bir beta derlemedir; Apple imzalı değildir (imzasız / ad-hoc). App Store'dan kurulamaz. Yalnızca TrollStore, AltStore, SideStore, StikDebug veya jailbreak gibi yan yükleme (sideload) yöntemleriyle kurulur. JIT etkinleştirilmeden oyun açılmaz. Bu ortamda fiziksel iPhone / iPad üzerinde kurulum ve oyun testi yapılmamıştır.

## İndirme

GitHub Actions derlemesi (`RuzgarMC iOS Build`) iki dosya üretir:

- `com.ruzgarpixel.ruzgarmc-2.0.0-ios.ipa` — normal imzasız IPA (AltStore / SideStore / StikDebug / jailbreak).
- `com.ruzgarpixel.ruzgarmc-2.0.0-ios-trollstore.tipa` — TrollStore için ek yetkilerle imzalanmış varyant (JIT'i kendisi açar).

Yan yükleme yöntemleri:

- **TrollStore:** `.tipa` dosyasını indir, Paylaş menüsünden TrollStore ile aç. JIT otomatik etkinleşir; en kolay yöntem.
- **AltStore / SideStore:** `.ipa` dosyasını yükle, JIT için AltServer / SideStore / StikDebug eşleştirmesini yap.
- **StikDebug / JitStreamer:** JIT'i uzaktan veya yerel ağdan etkinleştirir.

Ayrıntılı JIT ve kurulum yönergeleri için [Amethyst wiki](https://wiki.angelauramc.dev/wiki/getting_started/INSTALL.html#ios) ve [JIT SSS](https://wiki.angelauramc.dev/wiki/faq/ios/JIT.html) sayfalarına bakabilirsin; uygulama içi adlar RuzgarMC olarak görünür.

## Gereksinimler

- iOS / iPadOS 14.0 veya üzeri, arm64 cihaz (iPhone 6s ve sonrası, iPad 5. nesil ve sonrası, iPad mini 4 ve sonrası, tüm iPad Pro modelleri, iPod touch 7. nesil).
- İnternet bağlantısı (Java çalışma zamanları, oyun dosyaları ve kütüphaneler ilk oyunda indirilir).
- JIT etkinleştirme (TrollStore dışındaki yöntemlerde bilgisayar veya ikinci bir araç gerekir).

## Bu çatalda değişenler

- Uygulama adı `RuzgarMC`, paket kimliği `com.ruzgarpixel.ruzgarmc`, URL şeması `ruzgarmc`, sürüm `2.0.0`.
- Uygulama simgeleri (Light / Dark / Development / legacy PNG'ler) ve `AppLogo` görseli RuzgarMC logosuyla değiştirildi.
- Arayüz dizelerindeki `Amethyst` / `Angel Aura Amethyst` adları `RuzgarMC` yapıldı; "Hakkında" satırı ve kullanım açıklamaları güncellendi.
- Haberler sekmesi Amethyst changelog'u yerine RuzgarMC Releases sayfasını açar.
- Upstream'in self-hosted runner isteyen iş akışları kaldırıldı; yerine GitHub'ın `macos-15` runner'ında çalışan `.github/workflows/ruzgar-ios.yml` eklendi.

## Derleme (GitHub Actions)

1. `main` dalına push et veya **Actions → RuzgarMC iOS Build → Run workflow** seç.
2. Akış `macos-15` (Apple Silicon) runner'ında `ldid`, GNU make, Zulu JDK 8 ve Xcode ile arm64 için derler; JRE 8/17/21/25 paketlerini `assets.angelauramc.dev` adresinden indirir.
3. Artefakt olarak `RuzgarMC-iOS-2.0.0-unsigned` altında `.ipa` ve `.tipa` dosyalarını yükler.

Yerel macOS derlemesi için (Xcode + komut satırı araçları, `cmake`, `ldid`, GNU make, JDK 8 ve alt modüller gerekir):

```bash
git clone --recursive https://github.com/ruzgar-pixel/RuzgarMC-iOS.git
cd RuzgarMC-iOS
gmake -j$(sysctl -n hw.ncpu) dsym package PLATFORM=2
ls -lh artifacts/
```

## Kaynak ve lisans

- Bu çatal: https://github.com/ruzgar-pixel/RuzgarMC-iOS
- Üst proje: https://github.com/AngelAuraMC/Amethyst-iOS (Angel Aura Amethyst)
- Öncüler: [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher_iOS), [Boardwalk](https://github.com/zhuowei/Boardwalk)
- Lisans: **GPL-3.0** ([LICENSE](LICENSE)); değişiklikler ve kaynak kodu aynı lisans altında açıktır.

Üçüncü taraf bileşenler ve lisansları (Caciocavallo GPL-2.0, Boardwalk Apache-2.0, GL4ES MIT, Mesa MIT, MetalANGLE BSD-2, MoltenVK Apache-2.0, openal-soft LGPL-2.1, Azul Zulu JDK GPL-2.0+CE, LWJGL3 BSD-3, shaderc Apache-2.0, NRFileManager MPL-2.0, UnzipKit BSD-2 vb.) üst projenin README dosyasında ayrıntılıdır. RuzgarMC, Angel Aura Amethyst, Mojang veya Microsoft ile bağlantılı değildir. Minecraft, Mojang Studios'un ticari markasıdır.
