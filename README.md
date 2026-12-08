# ZepMevsimler

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Sunucuya dönemsel mevsim döngüsü ekleyen ve ürün fiyatlarını aktif mevsime göre otomatik güncelleyen eklenti. EconomyShopGUI ve Farmer eklentileriyle senkronize çalışarak canlı bir tarım ekonomisi oluşturur.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Dinamik Mevsim Döngüsü:** Belirlenen sürelerde otomatik geçiş yapan mevsimler ve yönetici tarafından manuel mevsim değiştirme.
- **Mevsime Bağlı Fiyat Senkronizasyonu:** `prices.yml` üzerinden her mevsim için ürün bazlı fiyat çarpanları veya sabit fiyat tanımlama.
- **EconomyShopGUI ve Farmer Uyumu:** Mevsim değiştiğinde EconomyShopGUI ve Farmer satış fiyatlarını otomatik günceller.
- **Bilgi ve Fiyat Menüleri:** Oyuncuların aktif mevsimi, kalan süreyi ve güncel ürün fiyatlarını görebileceği ayrı GUI menüleri.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| EconomyShopGUI / EconomyShopGUI-Premium | Opsiyonel (fiyat senkronizasyonu) |
| Farmer | Opsiyonel (çiftçi satış fiyatı senkronizasyonu) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/mevsim [set\|reload\|menu\|info]` | `/season`, `/mevsimler` | Mevsim menüsünü, bilgisini gösterir veya mevsimi yönetir | `zepmevsimler.command` / `zepmevsimler.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zepmevsimler.command` | Temel mevsim komutunu kullanma | Herkes |
| `zepmevsimler.menu` | Mevsim ve fiyat menüsünü açma | Herkes |
| `zepmevsimler.admin` | Mevsim değiştirme ve yenileme (`set`, `reload`) | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
