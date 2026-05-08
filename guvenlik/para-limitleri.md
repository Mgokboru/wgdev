# Para Limitleri

`qb-core/config.lua` içinde limitler:

| Tür | Limit |
|---|---|
| Cash (nakit) | **25.000.000** |
| Bank | **30.000.000** |
| Black Money | **45.000.000** |

## Davranış
Limit aşımı denemelerinde:
- İşlem reddedilir
- `qb-log` anticheat kanalına flag düşer
- Tekrarlanan denemelerde otomatik ban

## Sebep
Para enjeksiyon exploitlerini ekonomi-zorunlu sınırla durdurmak. Üstüne çıkma ihtiyacı varsa SQL üzerinden manuel admin müdahale.
